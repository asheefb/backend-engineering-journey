# Redis Fundamentals --- TalentFlow Learning Notes

> **Scope:** These notes capture the Redis concepts discussed so far for
> TalentFlow and backend interviews. They are intentionally limited to
> the topics covered; caching implementation and deeper Redis internals
> will be documented separately when we study them.

------------------------------------------------------------------------

## 1. What is Redis?

**Redis** (commonly expanded as *Remote Dictionary Server*) is an
in-memory data store. It stores and retrieves data primarily from RAM,
which makes it useful for low-latency data access.

Redis is not just a cache. It supports multiple use cases, including:

-   Caching
-   Session and refresh-token management
-   Temporary data storage
-   Counters and rate limiting
-   Real-time messaging and event processing

Redis can also persist data to disk. It should not be thought of as
necessarily non-persistent.

### Redis in a typical backend application

  -----------------------------------------------------------------------
  Component                           Main responsibility
  ----------------------------------- -----------------------------------
  Spring Boot                         Business logic and API processing

  MySQL                               Relational, durable application
                                      data

  Redis                               Fast access to temporary,
                                      frequently accessed, or short-lived
                                      data
  -----------------------------------------------------------------------

**TalentFlow examples**

  Data                                 Suitable storage
  ------------------------------------ --------------------------
  Employee records                     MySQL
  Job applications                     MySQL
  Login users                          MySQL
  Refresh-token sessions               Redis
  Temporary OTP data                   Could be stored in Redis
  Frequently accessed dashboard data   Could be cached in Redis

Redis does not replace MySQL. The two can be used together for different
responsibilities.

------------------------------------------------------------------------

## 2. Why use Redis?

Consider an HRMS dashboard that repeatedly needs employee details,
department information, attendance summaries, leave balances, and
pending approvals.

Without a cache, repeated requests may execute the same database queries
over and over.

Redis can reduce repeated database reads by keeping a copy of frequently
accessed data in memory.

### Cache-aside flow (conceptual)

``` text
        Client request
              |
              v
         Spring Boot
              |
              v
       Check Redis cache
          /       \
         /         \
     Cache HIT   Cache MISS
        |            |
        v            v
  Return cached   Query MySQL
      data            |
                      v
                Store in Redis
                      |
                      v
                 Return data
```

-   **Cache hit:** The requested data is already in Redis.
-   **Cache miss:** The application fetches the data from the primary
    database and may store it in Redis for later requests.

This is the basic idea of caching. We will study and implement Spring
caching separately.

### Why can Redis be fast?

-   Data is accessed from memory.
-   Redis uses efficient data structures and command execution.
-   It can avoid repeated database and disk operations for suitable
    workloads.

Actual performance depends on the workload, network, deployment, and
configuration.

------------------------------------------------------------------------

## 3. Common real-world use cases

### 3.1 Caching

Keep frequently requested data in Redis to reduce repeated database
reads.

Examples: - Product information in an e-commerce application. -
Frequently accessed application data in a streaming service. - Employee
dashboard data in an HRMS.

### 3.2 Session management

A user may be logged in from multiple devices. Each device can have its
own session.

Conceptual key examples:

``` text
session:user:101:device1
session:user:101:device2
session:user:101:device3
```

The application can revoke one device's session without necessarily
revoking the others.

**TalentFlow use:** Store and manage refresh-token sessions in Redis.
This is the session-management feature we plan to implement.

### 3.3 OTP / temporary data

An OTP-related record can have a limited lifetime.

Conceptual key:

``` text
otp:EMAIL_VERIFICATION:john@example.com
```

A Redis key can be given a TTL so it expires automatically after the
configured duration.

Our existing TalentFlow OTP implementation currently uses its existing
persistence approach. Moving OTP storage to Redis is a possible future
design decision, not something already implemented.

### 3.4 Rate limiting and counters

Redis can maintain counters that are incremented as requests or failed
attempts occur.

Conceptual key:

``` text
login:attempts:john@example.com
```

This can help enforce limits such as a maximum number of attempts in a
time window.

Our current login-attempt implementation is separate; Redis-based rate
limiting is a possible future improvement.

### 3.5 Real-time messaging

Redis supports Pub/Sub and Streams, which can be used in messaging and
event-processing designs.

Examples include notifications, chat-related messaging, and real-time
updates. These are separate Redis capabilities; we have not implemented
them in TalentFlow.

------------------------------------------------------------------------

## 4. Redis data structures --- introduction

Redis supports more than simple key-value strings.

  -----------------------------------------------------------------------
  Data structure          What it represents      Example use
  ----------------------- ----------------------- -----------------------
  String                  A string or simple      Token, counter, text
                          scalar value            

  Hash                    Field-value pairs under Session/user-like
                          one key                 attributes

  List                    Ordered sequence of     Queue-like workloads
                          elements                

  Set                     Collection of unique    Unique active user IDs
                          elements                

  Sorted Set              Unique members ordered  Leaderboards
                          by score                

  Stream                  Append-oriented ordered Event processing
                          records                 
  -----------------------------------------------------------------------

These are introductory descriptions. We will practise the commands and
understand the trade-offs when we study each structure.

### Example commands

**String**

``` redis
SET username "john"
GET username
```

**Hash**

``` redis
HSET employee:101 name "John" department "Engineering"
HGETALL employee:101
```

**List**

``` redis
LPUSH tasks "Task1" "Task2"
LRANGE tasks 0 -1
```

**Set**

``` redis
SADD active-users 101 102 103
SMEMBERS active-users
```

------------------------------------------------------------------------

## 5. TTL --- Time To Live

**TTL (Time To Live)** is the remaining lifetime of a Redis key. A key
can be configured to expire automatically after a specified duration.

Example: store an OTP-like value for 300 seconds.

``` redis
SET otp:john 123456 EX 300
```

Useful commands:

``` redis
TTL otp:john
EXISTS otp:john
DEL otp:john
```

-   `TTL` returns the remaining lifetime.
-   `EXISTS` checks whether the key exists.
-   `DEL` deletes the key.
-   `EX` sets an expiry in seconds in the `SET` command.

TTL is useful for short-lived data such as temporary verification
records and refresh-token expiry.

------------------------------------------------------------------------

## 6. Redis vs MySQL

  -----------------------------------------------------------------------
  Feature                 MySQL                   Redis
  ----------------------- ----------------------- -----------------------
  Main data model         Relational tables       Keys and data
                                                  structures

  Typical storage/access  Persistent database,    Primarily in-memory
  pattern                 commonly disk-backed    

  Query interface         SQL                     Redis commands

  Joins and relational    Supported               Not a relational
  constraints                                     database feature

  Key expiry / TTL        Usually implemented     Built-in key expiration
                          with                    
                          application/database    
                          logic                   

  Typical role            Durable business data   Cache, sessions,
                                                  counters, temporary
                                                  data
  -----------------------------------------------------------------------

**Interview point:** Redis and MySQL are not direct replacements for
each other. Choose storage based on the data's access pattern and
durability requirements.

------------------------------------------------------------------------

## 7. How Redis fits into TalentFlow

Planned architecture for authentication session management:

``` text
                  User logs in
                       |
                       v
               Spring Security
                       |
                 Validate user
                       |
                       v
              Generate access JWT
                       |
              Generate refresh token
                       |
                       v
                Store session
                   in Redis
                       |
                       v
              Return tokens to client
```

When the access token expires:

``` text
             Client sends refresh token
                       |
                       v
                Spring Boot API
                       |
                       v
              Validate against Redis
                       |
                 /           \
              Valid         Invalid
                |              |
                v              v
        Rotate refresh      Reject request
             token
                |
                v
       Generate new access JWT
                |
                v
          Return new tokens
```

This is the architecture we intend to build, not a completed
implementation yet.

### Planned token responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Access token                        JWT used to access protected APIs

  Refresh token                       Opaque token used to obtain a new
                                      access token

  Redis                               Store active refresh-token/session
                                      information and expiry

  Spring Security / JWT filter        Validate access JWTs for protected
                                      requests
  -----------------------------------------------------------------------

Redis session storage does not mean replacing JWT. TalentFlow will
retain JWT access tokens and add Redis-backed refresh-token/session
management.

------------------------------------------------------------------------

## 8. Redis learning roadmap

  -----------------------------------------------------------------------
  Order                   Topic                   Planned practical work
  ----------------------- ----------------------- -----------------------
  1                       Redis fundamentals      Understand what Redis
                                                  is and where it fits

  2                       Basic commands          `SET`, `GET`, `INCR`,
                                                  `DEL`, `EXISTS`

  3                       Data structures         String, Hash, List,
                                                  Set, Sorted Set

  4                       TTL and expiration      Store a key with an
                                                  expiry and inspect its
                                                  TTL

  5                       Spring Data Redis       Use
                                                  `StringRedisTemplate`

  6                       Serialization           Store and retrieve Java
                                                  objects safely

  7                       Caching                 Learn separately during
                                                  a relevant TalentFlow
                                                  feature

  8                       Session management      Store and rotate
                                                  refresh-token sessions

  9                       Atomic operations /     Understand counters and
                          rate limiting           request limits

  10                      Persistence and         Understand Redis data
                          eviction                durability and memory
                                                  policies
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Interview quick revision

**Q: What is Redis?**\
Redis is an in-memory data store that supports multiple data structures
and is commonly used for caching, session management, counters, and
other low-latency use cases.

**Q: Is Redis only a cache?**\
No. It is a data store with several use cases, including caching,
session storage, temporary data, messaging, and counters.

**Q: Why is Redis fast?**\
It primarily serves data from memory and uses efficient data structures
and command execution.

**Q: Does Redis replace MySQL?**\
No. MySQL is suited to relational, durable business data. Redis is
useful for fast access patterns such as caching, sessions, and temporary
data.

**Q: What is TTL?**\
Time To Live is the remaining lifetime configured for a Redis key. Redis
can automatically expire a key when its TTL elapses.

**Q: What is a cache hit?**\
The requested item is present in the cache.

**Q: What is a cache miss?**\
The requested item is not present in the cache, so the application must
retrieve it from another source, commonly the database.

**Q: How will TalentFlow use Redis?**\
The planned use is to store active refresh-token/session information,
support expiry and revocation, and later explore caching and rate
limiting.

------------------------------------------------------------------------

## 10. Current learning status

### Covered conceptually

-   What Redis is.
-   Why Redis is used.
-   Redis alongside Spring Boot and MySQL.
-   Common Redis use cases.
-   Introductory Redis data structures.
-   TTL and key expiration.
-   Redis vs MySQL.
-   Planned JWT + refresh-token + Redis architecture.

### Environment setup completed

-   Redis Cloud database created.
-   Spring Data Redis dependency added.
-   Connection properties and environment variables configured.
-   Spring Boot Redis connectivity test passed.

### Not yet covered in depth / implemented

-   Redis commands hands-on.
-   Data structures hands-on.
-   TTL practical exercise.
-   Java object serialization.
-   Spring Cache and cache invalidation.
-   Redis-backed refresh-token implementation.
-   Atomic operations and rate limiting.
-   Persistence and eviction policies.

> **Learning rule:** Understand one concept, try a small practical
> exercise, then apply it to TalentFlow. Do not treat a feature as
> completed merely because the application can connect to Redis.
