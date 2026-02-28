# Lecture 1 - Latency & Percentiles

## 1. What is Latency ?

Latency is the total time taken from when a user makes a request to when they receive a response.

Example:

- You open Instagram
- It loads in 2 seconds.
- That 2 seconds = latency.

Latency is not one thing. It is a sum of smaller delays.

## 2. Where Does Latency Come From ?

When you click a button:

- Your device sends request over internet.
- Request travels to server.
- Server processes it.
- Server may talk to database.
- Response travels back.

Each step takes time.

> **Architectural Thinking**: Latency Compounds as system grow.

## 3. Percentiles (p50, p95, p99)

If 100 users make requests:

- p50 -> 50 % users got response faster than this.
- p95 -> 95 % users got response faster than this.
- p99 -> 99 % users got response faster than this.

> **Important Lesson**: Architects care about slowest users (p99), not average.

## 4. Cold Start vs Warm Start

### Cold Start

System starts fresh.

- Cache empty
- Server just booted.
- No database connections yet.

### Warm start

System already running.

- Cache filled
- Connections open
- Code loaded.

Example:

Opening app first time after phone restart --> slow (cold start)

Opening again -> fast (warm start)

Cold starts increase latency.

## 5. N + 1 Problem

Example:

You fetch 10 posts.

Bad design:

-  1 query to get posts
-  10 query to get author per post

Total queries = 11.

If N = 1000 posts:

1001 queries.

This is inefficient.

Better:   Fetch all authors in one query using join or batch fetch.

Lesson: Avoid repetitive database calls inside loops.