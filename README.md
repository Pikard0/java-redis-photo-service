# Java Redis Photo Service

Minimal Java example of using Redis as a cache for a photo service.

## Stack

- Java 17
- Maven
- Redis
- Jedis 4

## Run

Start a local Redis instance, then build the project:

```bash
mvn clean package
```

The source code is under `src`. Configure the Redis connection in the application code before running the example.
