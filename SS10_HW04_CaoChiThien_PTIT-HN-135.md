## 1. Prompt tối ưu cho Antigravity (NFR Generation)

```text id="nfr_prompt_01"
ROLE:
You are a Principal Software Architect and Performance Engineer specializing in high-traffic distributed systems, Spring Boot backend optimization, MySQL performance tuning, and JWT-based security architecture.

GOAL:
Generate a complete Non-Functional Requirements (NFR) specification for the Guai-api system (Shop AI backend), focusing on production-grade scalability, performance, and security under high traffic conditions.

CONTEXT:
The Guai-api system is an e-commerce backend that supports:
- Product browsing and product detail APIs (read-heavy workload)
- MySQL as primary relational database
- JWT-based authentication and authorization
- Expected traffic spikes during marketing campaigns and flash sale events

You must assume the system will operate under high concurrency and must remain stable under peak load conditions.

CONSTRAINTS:
You MUST provide measurable, engineering-grade NFRs with explicit thresholds (no vague statements).
You MUST include architectural-level recommendations where applicable.
You MUST focus on the following 3 critical domains:

1. RESPONSE TIME (Product APIs)
- Define maximum acceptable response time for:
  - Product list endpoint
  - Product detail endpoint
- Must specify p95 or p99 latency targets under load
- Must consider caching strategy implications (if needed)

2. MYSQL PERFORMANCE & INDEXING STRATEGY
- Propose indexing strategy for:
  - product table
  - category filtering queries
  - search and sorting operations
- Must define:
  - index type (composite / single / covering index)
  - justification based on query patterns
- Must consider read-heavy optimization

3. JWT PERFORMANCE & SECURITY LATENCY
- Define acceptable latency overhead for:
  - JWT generation
  - JWT validation per request
- Must ensure security does not degrade system performance
- Must include recommendations for signature algorithm choice and caching of claims if needed

OUTPUT FORMAT:
Return results in a Markdown table with the following columns:
- Category
- Requirement ID
- Description
- Target Metric (numeric, measurable)
- Rationale / Notes
```

---

## 2. NFR Output (AI-generated Markdown Table)

| Category                   | Requirement ID | Description                                                                                   | Target Metric                            | Rationale / Notes                                                                                    |
| -------------------------- | -------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Performance (API Response) | NFR-RT-01      | Product list API must return paginated product data within acceptable latency under peak load | p95 ≤ 300ms                              | Supports high-traffic browsing during flash sales; requires caching (Redis or CDN layer recommended) |
| Performance (API Response) | NFR-RT-02      | Product detail API must return full product information within latency threshold              | p95 ≤ 200ms                              | Read-heavy endpoint; can be optimized via read replicas and caching                                  |
| Performance (API Response) | NFR-RT-03      | System must maintain stable response time under 10,000 concurrent requests                    | Error rate ≤ 1%                          | Requires horizontal scaling and load balancing                                                       |
| Database Performance       | NFR-DB-01      | Product table must support indexed lookup by productId                                        | Query time ≤ 10ms                        | Primary key index enforced (clustered index in InnoDB)                                               |
| Database Performance       | NFR-DB-02      | Category filtering must be optimized using composite index                                    | Query time ≤ 50ms                        | Composite index (category_id, status, created_at) recommended                                        |
| Database Performance       | NFR-DB-03      | Sorting by price and popularity must use covering indexes where possible                      | Query time ≤ 80ms                        | Avoid full table scan during product listing                                                         |
| Database Performance       | NFR-DB-04      | Search queries must be optimized using full-text index                                        | Query time ≤ 120ms                       | MySQL FULLTEXT index or external search engine (Elasticsearch)                                       |
| Security (JWT)             | NFR-JWT-01     | JWT token generation must not block request processing pipeline                               | ≤ 50ms overhead                          | Use stateless signing with HS256 or RS256 depending on scale                                         |
| Security (JWT)             | NFR-JWT-02     | JWT validation must be executed on every request without degrading throughput                 | ≤ 20ms per request                       | Token verification must be lightweight and cached where possible                                     |
| Security (JWT)             | NFR-JWT-03     | Token signature verification must prevent tampering with zero tolerance failure               | 100% verification enforcement            | Use asymmetric encryption (RS256) for higher security in distributed systems                         |
| Security (JWT)             | NFR-JWT-04     | System must minimize authentication bottleneck under peak traffic                             | Support ≥ 5,000 validations/sec per node | Requires stateless validation and horizontal scaling of auth layer                                   |
