# rate-limiter

Redis-backed rate limiter as a Spring Boot service. HLD practice — build it, don't just
diagram it.

## ⚠️ The limiter itself isn't written yet

Present: `RateLimiterApplication`, `config/RedisConfig`, `service/RedisCacheService`,
and the generated context-load test. **Absent:** the rate-limiting algorithm, any
filter/interceptor that applies it, and any endpoint to exercise it. Don't describe this
repo as a working rate limiter.

## Facts

- **Stack:** Java 21, Spring Boot, Maven wrapper, Spring Web, Spring Data Redis,
  Actuator, Lombok.
- **Package:** `com.utsingh.rateLimiter`.
- **Requires Redis** on `localhost:6379` (`application.properties`). `docker run --rm -p
  6379:6379 redis` is enough.
- **Run:** `./mvnw spring-boot:run` · build `./mvnw clean package` · test `./mvnw test`.
- Actuator is on the classpath — `/actuator/health` shows whether Redis is reachable.

## State

Repo `github.com/uttams2309/rate-limiter`, branch `main`. Was the only clean repo in the
workspace at migration time. Paused since Sep 2025.

## If extending

Do the increment-and-expire atomically via a Lua script through
`RedisTemplate.execute` — a plain `INCR` then `EXPIRE` has a race that lets bursts through.
