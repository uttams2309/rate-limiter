# rate-limiter

A Redis-backed rate limiter built as a Spring Boot service — the practical half of
high-level-design study, where the point is to actually build the thing rather than just
draw the box.

## Current state: Redis plumbing done, limiting algorithm not written yet

What exists today:

- `RateLimiterApplication` — Spring Boot entry point
- `config/RedisConfig` — Redis connection / template configuration
- `service/RedisCacheService` — the cache access layer the limiter will sit on top of
- `RateLimiterApplicationTests` — the generated context-load test

What does **not** exist yet: the rate-limiting algorithm itself (token bucket / sliding
window / fixed window), any filter or interceptor that applies it, and any HTTP endpoint
to exercise it. Treat this as a working foundation, not a finished limiter.

## Stack

Java 21 · Spring Boot · Maven wrapper · Spring Web · Spring Data Redis · Spring Boot
Actuator · Lombok · `spring-boot-starter-test`.

## Prerequisites

A Redis instance on `localhost:6379` — that is what `application.properties` points at:

```properties
spring.application.name=rateLimiter
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

Easiest way to get one:

```sh
docker run --rm -p 6379:6379 redis
```

## Build and run

```sh
./mvnw spring-boot:run
./mvnw clean package
./mvnw test
```

Actuator is on the classpath, so `/actuator/health` will report whether the Redis
connection is actually up — useful as a first check.

## Next steps if you pick this up

1. Pick an algorithm and write it against `RedisCacheService` (sliding-window log and
   token bucket both map cleanly onto Redis).
2. Do the counter increment + expiry atomically — a Lua script via `RedisTemplate.execute`
   avoids the check-then-set race that makes naive implementations leaky under load.
3. Apply it with a servlet `Filter` or `HandlerInterceptor` keyed on client IP or API key.
4. Add a test endpoint and hammer it to confirm the limit holds.
