# Redis --- Interview Revision Notes

> Concise, technology-focused notes covering Redis fundamentals, data
> structures, TTL, serialization, and common backend use cases. These
> notes intentionally avoid application-specific architecture and
> implementation decisions.

## 1. What is Redis?

Redis (Remote Dictionary Server) is an in-memory data store commonly
used as a database, cache, message broker, and streaming engine.

-   Primarily keeps data in memory, enabling very low-latency reads and
    writes.
-   Supports several data structures rather than only simple key-value
    pairs.
-   Can optionally persist data to disk.
-   Commonly used for caching, sessions, temporary data, counters, rate
    limiting, queues, and real-time features.

### Why is Redis fast?

-   Data is primarily served from memory rather than disk.
-   Its data structures are optimized for common operations.
-   It uses an efficient event-driven, largely single-threaded command
    execution model for many operations, reducing synchronization
    overhead.

Redis is not automatically a replacement for a relational database.
Choose storage based on the data's durability, query, consistency, and
relationship requirements.

## 2. Redis vs a Relational Database

  -----------------------------------------------------------------------
  Redis                               Relational database (e.g. MySQL)
  ----------------------------------- -----------------------------------
  Primarily memory-based              Primarily disk-based, with memory
                                      caching

  Key and data-structure access       Tables, rows, relationships and SQL

  Very low-latency access             Supports complex queries and joins

  Often used for temporary or rapidly Commonly used as durable
  accessed data                       system-of-record storage

  TTL is a built-in key feature       Expiration usually needs
                                      application logic or
                                      database-specific features
  -----------------------------------------------------------------------

A common architecture uses a relational database as the durable source
of truth and Redis for fast, temporary, or frequently accessed data.

## 3. Common Redis Use Cases

-   **Caching:** Keep frequently requested data in Redis to reduce
    database queries.
-   **Session storage:** Store server-side session information with an
    expiry.
-   **Temporary data:** Store OTPs, verification codes, and short-lived
    workflow state.
-   **Counters:** Maintain request counts, page views, and other numeric
    values.
-   **Rate limiting:** Track how many requests a client makes during a
    time window.
-   **Queues:** Coordinate simple producer-consumer workflows.
-   **Pub/Sub:** Publish messages to subscribers.
-   **Streams:** Maintain an append-only log of messages that consumers
    can process.
-   **Leaderboards:** Rank members by score using sorted sets.

## 4. Redis Data Structures

### 4.1 String

A Redis String stores a byte sequence. It can represent text, numbers,
serialized JSON, or binary data.

Common commands:

``` redis
SET user:name "Alex"
GET user:name
INCR page:views
DECR page:views
EXISTS user:name
DEL user:name
```

Important points: - `SET` creates or replaces a value. - `GET` retrieves
a value. - `INCR` and `DECR` perform atomic integer
increments/decrements. - A key can have an expiry set as part of `SET`.

Spring Data Redis examples:

``` java
ValueOperations<String, String> ops = redisTemplate.opsForValue();

ops.set("user:name", "Alex");
String name = ops.get("user:name");
ops.increment("page:views");
```

### 4.2 Hash

A Hash stores multiple field-value pairs under one Redis key. It is
useful for representing an object-like record.

Example:

``` redis
HSET employee:101 name "Alex" role "Developer" department "Engineering"
HGET employee:101 name
HGETALL employee:101
HDEL employee:101 role
```

Spring Data Redis:

``` java
HashOperations<String, Object, Object> hashOps =
        redisTemplate.opsForHash();

hashOps.put("employee:101", "name", "Alex");
Object name = hashOps.get("employee:101", "name");
Map<Object, Object> employee = hashOps.entries("employee:101");
```

A Hash is a Redis data structure, not the same thing as a cryptographic
hash function.

### 4.3 List

A List is an ordered collection of strings. It supports insertion and
removal from both ends.

Common commands:

``` redis
LPUSH tasks "task-1"
RPUSH tasks "task-2"
LRANGE tasks 0 -1
LPOP tasks
RPOP tasks
LLEN tasks
```

Queue/stack patterns: - `RPUSH` + `LPOP` gives FIFO behavior. -
`LPUSH` + `LPOP` gives LIFO behavior. - `RPUSH` + `RPOP` gives LIFO
behavior.

Spring Data Redis:

``` java
ListOperations<String, String> listOps =
        redisTemplate.opsForList();

listOps.rightPush("tasks", "task-1");
List<String> tasks = listOps.range("tasks", 0, -1);
String nextTask = listOps.leftPop("tasks");
```

A basic List can support simple queue patterns. For reliable processing
with acknowledgements, pending messages, and recovery, Redis Streams or
a dedicated message broker may be more appropriate.

### 4.4 Set

A Set is an unordered collection of unique members.

Common commands:

``` redis
SADD skills "Java" "SQL" "Redis"
SMEMBERS skills
SISMEMBER skills "Java"
SCARD skills
SREM skills "SQL"
```

Spring Data Redis:

``` java
SetOperations<String, String> setOps =
        redisTemplate.opsForSet();

setOps.add("skills", "Java", "SQL", "Redis");
Set<String> skills = setOps.members("skills");
Boolean hasJava = setOps.isMember("skills", "Java");
Long count = setOps.size("skills");
setOps.remove("skills", "SQL");
```

Important points: - Duplicate members are not stored. - Member ordering
is not guaranteed. - A Set returned to Java is a snapshot of the result
at the time of the read. It does not update automatically when Redis
changes.

### 4.5 Sorted Set (ZSet)

A Sorted Set stores unique members, each associated with a numeric
score. Members are ordered by score.

Common commands:

``` redis
ZADD leaderboard 85 "user-101"
ZADD leaderboard 92 "user-102"
ZRANGE leaderboard 0 -1 WITHSCORES
ZREVRANGE leaderboard 0 -1 WITHSCORES
ZSCORE leaderboard "user-101"
ZCARD leaderboard
ZREM leaderboard "user-101"
```

Spring Data Redis:

``` java
ZSetOperations<String, String> zSetOps =
        redisTemplate.opsForZSet();

zSetOps.add("leaderboard", "user-101", 85);
Set<String> ascending = zSetOps.range("leaderboard", 0, -1);
Set<String> descending = zSetOps.reverseRange("leaderboard", 0, -1);
Double score = zSetOps.score("leaderboard", "user-101");
Long count = zSetOps.size("leaderboard");
```

Common uses: - Leaderboards and rankings. - Priority queues. - Time- or
score-based ordering.

`range` returns members in ascending score order; `reverseRange` returns
descending score order.

## 5. TTL --- Time To Live

TTL defines how long a Redis key should remain available. When its
expiry is reached, Redis removes the key automatically.

Example:

``` redis
SET verification:code "482916"
EXPIRE verification:code 300
TTL verification:code
```

Useful commands:

  Command                      Meaning
  ---------------------------- --------------------------------------
  `EXPIRE key seconds`         Set expiry in seconds
  `PEXPIRE key milliseconds`   Set expiry in milliseconds
  `TTL key`                    Get remaining expiry in seconds
  `PTTL key`                   Get remaining expiry in milliseconds
  `PERSIST key`                Remove the key's expiry

TTL return values: - Positive number: remaining time in seconds. - `-1`:
key exists but has no expiry. - `-2`: key does not exist.

Spring Data Redis:

``` java
redisTemplate.opsForValue().set(
        "verification:code",
        "482916",
        Duration.ofMinutes(5)
);

Long remaining = redisTemplate.getExpire(
        "verification:code",
        TimeUnit.SECONDS
);

redisTemplate.persist("verification:code");
redisTemplate.delete("verification:code");
```

Common examples include short-lived verification codes, temporary state,
cache entries, and expiring sessions.

## 6. Serialization and Deserialization

Serialization converts an object into a format that can be stored or
transmitted. Deserialization reconstructs an object from that format.

Redis stores bytes. In a Spring application, serializers convert Java
keys and values to and from bytes.

### Common serialization choices

  -----------------------------------------------------------------------
  Serializer                          Characteristics
  ----------------------------------- -----------------------------------
  `StringRedisSerializer`             Stores strings as readable text;
                                      useful for keys and string values

  JDK serialization                   Java-specific binary format;
                                      objects generally need to implement
                                      `Serializable`

  JSON serializer                     Stores data as JSON; easier to
                                      inspect and interoperable

  Typed JSON serializer               Deserializes JSON into a known Java
                                      type
  -----------------------------------------------------------------------

### JDK serialization

-   Converts Java objects into Java-specific binary data.
-   Requires serializable classes.
-   Not human-readable.
-   Couples stored data to Java class details.
-   Deserializing untrusted native serialized data can be dangerous.

### JSON serialization

-   Produces human-readable JSON.
-   Easier to inspect while debugging.
-   More interoperable across languages.
-   Requires a strategy for knowing the target type during
    deserialization.

If JSON has no type information and is read as a generic object, it may
deserialize into generic structures such as maps and lists rather than
the original DTO class.

Prefer explicit, known target types where possible. Avoid unrestricted
polymorphic/default typing for untrusted data; configure permitted types
carefully.

### StringRedisTemplate vs RedisTemplate

-   `StringRedisTemplate` is a convenience template configured to use
    string serializers. It is suitable when keys and values are strings.
-   `RedisTemplate<K, V>` is more configurable and allows serializers to
    be selected for keys, values, hash keys, and hash values.
-   The Java generic type declaration does not itself define the
    serialized wire format; the configured serializers do.

Example configuration using string serialization:

``` java
@Bean
RedisTemplate<String, String> redisTemplate(
        RedisConnectionFactory connectionFactory) {

    RedisTemplate<String, String> template = new RedisTemplate<>();
    template.setConnectionFactory(connectionFactory);

    StringRedisSerializer serializer = new StringRedisSerializer();
    template.setKeySerializer(serializer);
    template.setValueSerializer(serializer);
    template.setHashKeySerializer(serializer);
    template.setHashValueSerializer(serializer);

    return template;
}
```

For JSON, an application can serialize an object to a JSON string with
its configured Jackson `ObjectMapper`, store that string, and
deserialize it into a known DTO type when reading it.

## 7. Atomic Operations

An atomic operation is executed as one indivisible operation from the
perspective of other Redis commands.

For example:

``` redis
INCR api:requests:user-101
```

`INCR` is atomic. Two concurrent clients incrementing the same key will
not simply overwrite each other's increments.

Atomic commands are useful for: - Counters. - Request limits. -
Inventory-like counters (with careful business validation). - Concurrent
coordination.

A sequence of multiple independent commands is not automatically atomic
as a group. For multi-command workflows, consider Redis transactions,
Lua scripts, or other appropriate coordination mechanisms.

## 8. Caching --- Cache-Aside Pattern

Cache-aside is a common caching strategy in which the application checks
the cache first.

``` text
          Application
               |
               v
        Check Redis Cache
          /         \
       HIT           MISS
        |              |
        v              v
   Return Data     Query Database
                       |
                       v
                  Store in Redis
                       |
                       v
                   Return Data
```

Typical flow: 1. Application requests data from Redis. 2. If the key
exists (cache hit), return the cached value. 3. If the key is absent
(cache miss), query the database. 4. Store the result in Redis, usually
with a TTL. 5. Return the result.

Benefits: - Reduces repeated database reads. - Can improve response
latency. - Reduces load on the primary database.

Challenges: - Cached data can become stale. - Cache invalidation must be
designed. - Cache misses and cache outages need sensible handling. -
TTLs should reflect how fresh the data must be.

## 9. Pub/Sub, Lists, and Streams

These Redis features solve different messaging problems:

-   **Lists:** Ordered collections that can be used for basic queue
    patterns.
-   **Pub/Sub:** A publisher sends a message to a channel; currently
    subscribed clients receive it. It is generally transient: messages
    are not retained for offline subscribers.
-   **Streams:** An append-only message log with IDs, consumer groups,
    and acknowledgement-related capabilities. Useful when consumers need
    to process messages from a retained stream.

Choose based on delivery, retention, replay, acknowledgement, and
recovery requirements.

## 10. Persistence and Eviction --- Concepts to Know

Redis is memory-first, but it supports persistence options.

-   **RDB snapshots:** Save point-in-time snapshots of the dataset.
-   **AOF (Append Only File):** Records write operations so Redis can
    reconstruct data after restart.
-   These mechanisms have different durability and performance
    trade-offs; configuration determines the actual guarantees.

When memory reaches the configured limit, Redis may apply an eviction
policy.

Common policy concepts include: - Evict keys with the shortest remaining
TTL (`volatile-ttl`). - Evict least recently used keys (`allkeys-lru` /
`volatile-lru`). - Evict least frequently used keys (`allkeys-lfu` /
`volatile-lfu`). - Evict random keys (`allkeys-random` /
`volatile-random`). - Return errors for writes when memory is exceeded
(`noeviction`).

The appropriate policy depends on whether the dataset is disposable
cache data or important application state.

## 11. Sessions and Refresh Tokens --- General Concepts

A session represents an authenticated login context, often associated
with a browser or device.

A common token-based authentication model uses: - **Access token:**
Short-lived credential sent with protected API requests. - **Refresh
token:** Longer-lived credential used to obtain a new access token. -
**Session store:** Server-side record used to validate, expire, or
revoke a refresh session.

Common security principles: - Generate refresh tokens using a
cryptographically secure random generator. - Store a hash of the refresh
token rather than the raw token where practical. - Set an expiry and
revoke sessions on logout. - Rotate refresh tokens after successful
use. - Reject previously rotated tokens. - Protect refresh tokens in
client storage and in transit. - Consider reuse detection and concurrent
refresh behavior. - Understand that revoking a refresh session does not
automatically invalidate an already-issued stateless access JWT.
Immediate access-token revocation needs an additional mechanism.

A sliding expiry means the expiry is extended after a qualifying refresh
operation. It does not necessarily extend merely because the user makes
an ordinary API request.

## 12. Interview Quick Revision

**Q: What is Redis?**\
Redis is an in-memory data store that supports multiple data structures
and is commonly used for caching, temporary data, sessions, counters,
and messaging.

**Q: Is Redis only a cache?**\
No. It can also be used as a database, session store, counter store,
message broker, and streaming engine.

**Q: Why is Redis fast?**\
It primarily serves data from memory and uses efficient data structures
and command execution.

**Q: What is TTL?**\
Time To Live is the remaining lifetime configured for a key. Redis
automatically expires the key when the TTL elapses.

**Q: What does TTL return when a key has no expiry?**\
`-1`. If the key does not exist, it returns `-2`.

**Q: What is the difference between a List and a Set?**\
A List is ordered and allows repeated values. A Set stores unique
members and does not guarantee order.

**Q: What is the difference between a Set and a Sorted Set?**\
A Set stores unique members without score-based ordering. A Sorted Set
stores unique members with scores and orders them by score.

**Q: What is serialization?**\
Converting an object into a storable or transmittable representation.
Deserialization reconstructs the object.

**Q: What is the difference between `StringRedisTemplate` and
`RedisTemplate`?**\
`StringRedisTemplate` is configured for string data. `RedisTemplate`
allows configurable key/value serializers and data types.

**Q: What is cache-aside?**\
The application checks the cache first, queries the database on a cache
miss, then stores the result in the cache.

**Q: Does Redis guarantee that data is always durable?**\
No. Durability depends on persistence configuration and the chosen
trade-offs.

**Q: What is an atomic operation?**\
An operation that executes indivisibly relative to other Redis commands,
such as `INCR`.

**Q: What is the difference between Pub/Sub and Streams?**\
Pub/Sub delivers transient messages to active subscribers. Streams
retain messages and support consumer-group processing.

**Q: Why hash refresh tokens before storing them?**\
A leaked Redis value does not directly reveal the original bearer token.

------------------------------------------------------------------------

## 13. Suggested Practical Revision Checklist

-   [ ] Explain Redis and why it is fast.
-   [ ] Explain Redis vs MySQL.
-   [ ] Describe String, Hash, List, Set, and Sorted Set.
-   [ ] Explain FIFO and LIFO using Redis Lists.
-   [ ] Explain TTL and the `-1` / `-2` return values.
-   [ ] Explain serialization and deserialization.
-   [ ] Compare string, JDK, and JSON serialization.
-   [ ] Explain `StringRedisTemplate` vs `RedisTemplate`.
-   [ ] Draw the cache-aside flow.
-   [ ] Explain atomic counters and rate-limiting concepts.
-   [ ] Compare Lists, Pub/Sub, and Streams.
-   [ ] Explain persistence and eviction at a high level.
-   [ ] Explain sessions, refresh-token rotation, and revocation.