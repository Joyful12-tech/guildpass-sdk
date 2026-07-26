# Cache Adapters

The SDK uses a pluggable `CacheAdapter` interface to cache read responses. Any object that satisfies the interface works — in-memory, Redis, Cloudflare KV, or your own custom backend.

## Interface

```typescript
interface CacheAdapter {
  get<T>(key: string): Promise<T | null>;
  set<T>(key: string, value: T, ttl?: number): Promise<void>;
  delete(key: string): Promise<void>;
  clear(): Promise<void>;
  deleteByPrefix?(prefix: string): Promise<void>;
}
```

### `get<T>(key)`
- Returns the deserialized value or **`null`** when the key is missing or expired.
- **Never throw.** Return `null` for any error (malformed data, connection failure) so the SDK falls through to the network.

### `set<T>(key, value, ttl?)`
- **TTL is in milliseconds.** `undefined` or omitted means the entry should never expire (store until explicitly deleted).
- The SDK always passes JSON-roundtrippable values. Adapters may store the raw JSON string or apply their own encoding.

### `delete(key)`
- Remove a single entry. **Must never throw.**

### `clear()`
- Remove **all** entries. **Must never throw.**

### `deleteByPrefix(prefix)` (optional)
- Remove all entries whose key starts with `prefix`.
- **Implement this for efficient invalidation.** Without it:
  - `invalidateGuildCache()` falls back to deleting known exact keys (may miss entries with dynamic suffixes).
  - `invalidateWalletCache()` falls back to clearing the **entire** cache.
- **Must never throw.**

## Key Composition

Every cache key is built from a **domain prefix** followed by the method name and the public identifiers that uniquely distinguish the result. Keys never contain secrets (API keys, tokens, signatures).

| Method | Key format |
| :----- | :--------- |
| `access.checkAccess` | `access:checkAccess:{guildId}:{resourceId}:{walletAddress}` |
| `access.checkRoleAccess` | `access:checkRoleAccess:{guildId}:{roleId}:{walletAddress}` |
| `membership.getMembership` | `membership:getMembership:{guildId}:{walletAddress}` |
| `membership.isMember` | `membership:getMembership:{guildId}:{walletAddress}` (delegates to `getMembership`) |
| `roles.getRoles` | `roles:getRoles:{guildId}` |
| `roles.getUserRoles` | `roles:getUserRoles:{guildId}:{walletAddress}` |
| `guilds.getGuild` | `guilds:getGuild:{guildId}` |
| `guilds.getGuildConfig` | `guilds:getGuildConfig:{guildId}` |

**Notes:**

- `{walletAddress}` is always normalised to **lowercase** before being inserted into the key (via `normaliseAddress`). Mixed-case and checksum addresses produce the same key.
- `{guildId}` and `{resourceId}` / `{roleId}` are used as-is (they are validated but not transformed).
- `invalidateWalletCache` uses the prefix `wallet:{walletAddress}:` (with the address lowercased). The `wallet:` domain is reserved for this purpose; no SDK service method writes keys under this prefix.
- Segment order within a key always follows: **domain → method → guildId → secondary identifier → walletAddress**.

### Example keys

```
access:checkAccess:prime-guild:premium-docs:0xd8da6bf26964af9d7eed9e03e53415d37aa96045
access:checkRoleAccess:prime-guild:admin:0xd8da6bf26964af9d7eed9e03e53415d37aa96045
membership:getMembership:prime-guild:0xd8da6bf26964af9d7eed9e03e53415d37aa96045
roles:getRoles:prime-guild
roles:getUserRoles:prime-guild:0xd8da6bf26964af9d7eed9e03e53415d37aa96045
guilds:getGuild:prime-guild
guilds:getGuildConfig:prime-guild
```

## TTL Precedence

The SDK applies a **single, global TTL** to all cached entries. There is no per-call TTL override — every `cache.set()` call receives `cacheTtl` from the client configuration unchanged.

### Precedence rules (highest to lowest)

| Priority | Source | Effect |
| :------: | :----- | :----- |
| 1 | `cacheTtl` not set (omitted or `undefined`) | Entries never expire (`ttl` passed to adapter is `undefined`). |
| 2 | `cacheTtl: N` (positive integer, ms) | All entries expire after `N` milliseconds. |

There is no per-call override mechanism. The `withCache` helper always passes `this.cacheTtl` as the TTL argument, regardless of which service method or which request options are used.

### TTL semantics per `ttl` value received by the adapter

| `ttl` value        | `InMemoryCacheAdapter` behaviour | Custom adapter expectation |
| :----------------- | :------------------------------- | :------------------------- |
| `undefined`        | `expiresAt` set to `null` — entry lives forever. | Store without expiry. |
| `> 0` (ms)         | `expiresAt = Date.now() + ttl` — entry expires after `ttl` ms. | Store with expiry of `ttl` ms. |
| `0`                | `expiresAt = Date.now() + 0 = Date.now()` — entry is considered expired on the very next `get` call. | Treat as an immediate expiry (effectively a pass-through with no caching). |

> ⚠️ **Note on `ttl: 0`:** The existing `TTL Semantics` table in an earlier version of this document stated that `0` was equivalent to `undefined` (never expire). This is incorrect. The actual `InMemoryCacheAdapter` implementation sets `expiresAt = Date.now() + 0`, meaning the entry expires immediately. Do not rely on `cacheTtl: 0` to disable expiry — omit `cacheTtl` entirely (or do not pass it) to achieve never-expire behaviour.

### Worked example

```typescript
// Client initialised with a 60-second global TTL.
const client = new GuildPassClient({
  apiUrl: 'https://api.guildpass.xyz',
  cache: new InMemoryCacheAdapter(),
  cacheTtl: 60_000, // 60 000 ms = 60 s
});

// First call — cache miss; network request is made.
// cache.set('guilds:getGuild:prime-guild', result, 60_000) is called.
const guild = await client.guilds.getGuild({ guildId: 'prime-guild' });

// Second call within 60 s — cache hit; no network request.
const guildAgain = await client.guilds.getGuild({ guildId: 'prime-guild' });

// After 60 s the entry expires; the next call triggers a fresh network request.
```

All service methods — `checkAccess`, `getMembership`, `getRoles`, `getGuild`, etc. — receive the same `60_000` ms TTL. There is no way to assign a different TTL to individual methods without implementing a custom `CacheAdapter` that inspects the key prefix and applies its own per-domain expiry logic.

### Per-domain TTL via a custom adapter

If you need different TTLs per domain (e.g., guild metadata cached for 5 minutes, access checks for 30 seconds), implement this in a custom adapter:

```typescript
const DOMAIN_TTL: Record<string, number> = {
  'guilds:': 5 * 60_000,    // 5 minutes
  'access:': 30_000,        // 30 seconds
  'membership:': 60_000,    // 1 minute
  'roles:': 2 * 60_000,     // 2 minutes
};

const customAdapter: CacheAdapter = {
  async set<T>(key: string, value: T, ttl?: number): Promise<void> {
    const domainKey = Object.keys(DOMAIN_TTL).find((prefix) => key.startsWith(prefix));
    const effectiveTtl = domainKey !== undefined ? DOMAIN_TTL[domainKey] : ttl;
    // ... store with effectiveTtl
  },
  // ... other methods
};
```

See the [SDK Guide](./sdk-guide.md#caching-and-request-deduplication) for full caching patterns.

## Error Isolation

Cache adapter errors **never** propagate to the caller. The SDK catches every error and routes it to the optional `onCacheError` hook:

```typescript
const client = new GuildPassClient({
  apiUrl: 'https://api.guildpass.xyz',
  cache: myAdapter,
  hooks: {
    onCacheError: ({ operation, key, error }) => {
      console.error(`Cache ${operation} failed for key ${key}`, error);
    },
  },
});
```

If a hook throws or the hook itself is absent, the error is swallowed silently. The SDK continues to make network requests as if no cache was configured.

## Serialisation

- Values passed to `set()` are always JSON-roundtrippable (no `undefined`, `BigInt`, or circular references).
- The SDK does **not** serialize/deserialize automatically — each adapter is responsible for its own encoding.
- For Redis-style stores, `JSON.stringify()` / `JSON.parse()` is the standard approach.
- For binary stores, `Buffer` or `MessagePack` can be used as long as `get()` returns the original shape.

## Distributed Cache Considerations

- **Key namespaces**: Cache keys are prefixed (`access:`, `membership:`, `roles:`, `guilds:`, `wallet:`) and contain only public identifiers. No secrets are stored.
- **TTL accuracy**: Rely on the adapter's native TTL mechanism (e.g. Redis `PX`). Do not implement application-level expiry.
- **Consistency**: The SDK does not require strong consistency. Stale data is acceptable — it will be overwritten on the next successful API call.
- **Connection errors**: Handle reconnection internally or let the adapter throw (the SDK catches it). Consider using a client with built-in retry and failover.
- **Prefix deletion**: For Redis, use `SCAN` + `DEL` or the built-in `UNLINK`. For DynamoDB, query by GSIK. Do not use `KEYS *` in production.

## Examples

### Redis (production-ready)

```typescript
import { CacheAdapter } from '@guildpass/sdk';
import { createClient, type RedisClientType } from 'redis';

export class RedisCacheAdapter implements CacheAdapter {
  private readonly client: RedisClientType;
  private readonly prefix: string;

  constructor(url: string, prefix = 'guildpass:') {
    this.client = createClient({ url });
    this.prefix = prefix;
  }

  async connect(): Promise<void> {
    await this.client.connect();
  }

  async disconnect(): Promise<void> {
    await this.client.quit();
  }

  private prefixed(key: string): string {
    return this.prefix + key;
  }

  async get<T>(key: string): Promise<T | null> {
    try {
      const raw = await this.client.get(this.prefixed(key));
      if (raw === null) return null;
      return JSON.parse(raw) as T;
    } catch {
      return null;
    }
  }

  async set<T>(key: string, value: T, ttl?: number): Promise<void> {
    try {
      const k = this.prefixed(key);
      const serialised = JSON.stringify(value);
      if (ttl !== undefined) {
        await this.client.set(k, serialised, { PX: ttl });
      } else {
        await this.client.set(k, serialised);
      }
    } catch {
      // swallowed by SDK
    }
  }

  async delete(key: string): Promise<void> {
    try {
      await this.client.del(this.prefixed(key));
    } catch {
      // swallowed by SDK
    }
  }

  async clear(): Promise<void> {
    try {
      await this.client.flushDb();
    } catch {
      // swallowed by SDK
    }
  }

  async deleteByPrefix(prefix: string): Promise<void> {
    try {
      const pattern = this.prefixed(prefix) + '*';
      let cursor = 0;
      do {
        const result = await this.client.scan(cursor, { MATCH: pattern, COUNT: 100 });
        cursor = result.cursor;
        if (result.keys.length > 0) {
          await this.client.del(result.keys);
        }
      } while (cursor !== 0);
    } catch {
      // swallowed by SDK
    }
  }
}
```

### In-memory (built-in reference)

```typescript
import { CacheAdapter } from '@guildpass/sdk';

interface CacheEntry<T> {
  value: T;
  expiresAt: number | null;
}

export class MyMemoryAdapter implements CacheAdapter {
  private readonly store = new Map<string, CacheEntry<unknown>>();

  async get<T>(key: string): Promise<T | null> {
    const entry = this.store.get(key) as CacheEntry<T> | undefined;
    if (!entry) return null;
    if (entry.expiresAt !== null && Date.now() >= entry.expiresAt) {
      this.store.delete(key);
      return null;
    }
    return entry.value;
  }

  async set<T>(key: string, value: T, ttl?: number): Promise<void> {
    this.store.set(key, {
      value,
      expiresAt: ttl !== undefined ? Date.now() + ttl : null,
    });
  }

  async delete(key: string): Promise<void> {
    this.store.delete(key);
  }

  async clear(): Promise<void> {
    this.store.clear();
  }

  async deleteByPrefix(prefix: string): Promise<void> {
    for (const key of this.store.keys()) {
      if (key.startsWith(prefix)) {
        this.store.delete(key);
      }
    }
  }
}
```

## Using a custom adapter

```typescript
import { GuildPassClient } from '@guildpass/sdk';
import { RedisCacheAdapter } from './adapters/RedisCacheAdapter';

const cache = new RedisCacheAdapter('redis://localhost:6379');
await cache.connect();

const client = new GuildPassClient({
  apiUrl: 'https://api.guildpass.xyz',
  cache,
  cacheTtl: 30_000, // 30 second default TTL
});
```

## Invalidation

Call the following methods on the client instance:

```typescript
// Evict entries scoped to a guild (uses deleteByPrefix when available)
await client.invalidateGuildCache('prime-guild');

// Evict entries scoped to a wallet address (uses deleteByPrefix when available)
await client.invalidateWalletCache('0x1234...5678');

// Wipe the entire cache
await client.clearCache();
```

See the [SDK Guide](./sdk-guide.md#caching-and-request-deduplication) for more on the caching layer.
