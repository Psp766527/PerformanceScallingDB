## Bulk UPDATE with RETURNING: Single Index Scan and Updated Rows

This document explains how to perform a bulk update that **both updates rows and returns the updated rows** in PostgreSQL using `UPDATE ... RETURNING`, and how it compares to the traditional `SELECT → UPDATE` flow.

---

### 1. Overview

Most bulk-update flows look like this:

1. `SELECT` rows (typically to get IDs).
2. `UPDATE ... WHERE id IN (...)` using those IDs.

This results in:

- Two logical operations (`SELECT` and `UPDATE`).
- Two index/table scans (one per statement).
- The `UPDATE` returning only a **row count**, not the updated rows.

PostgreSQL supports a more efficient pattern:

- `UPDATE ... WHERE ... RETURNING ...`

With this, the **database performs a single physical scan** that:

- Locates rows using the index on the `WHERE` predicate.
- Updates the matching rows.
- Streams the **post-update row versions** back to the client in a single round-trip.

---

### 2. Two Approaches Side by Side

#### 2.1 Traditional Approach: SELECT → UPDATE

**SQL statements**

- `SELECT id FROM orders WHERE status = 'PENDING' AND created_at < ...;`
- `UPDATE orders SET status = 'PROCESSED', processed_at = NOW(), ... WHERE id IN (...);`

**ORM / persistence context**

- The `SELECT` may hydrate entities and attach them to the persistence context.
- A bulk `UPDATE` (especially as a native query) usually **bypasses automatic synchronization** of entity state.
- Entities may be stale in the persistence context until refreshed or the context is cleared.

**Physical I/O / index scans**

- 1 index/table scan for the `SELECT`.
- 1 index/table scan for the `UPDATE`.

**What is returned to the application**

- `SELECT`: rows (e.g., IDs or projections).
- `UPDATE`: **row count only** (no updated rows, unless followed by another `SELECT`).

#### 2.2 Single-Scan Approach: UPDATE ... RETURNING

**SQL statement**

- `UPDATE orders SET status = 'PROCESSED', processed_at = NOW() WHERE status = 'PENDING' RETURNING id, status, processed_at;`

**ORM / persistence context**

- Executed as a **bulk native update**.
- Returned rows are usually handled as DTOs or projections, not managed entities.
- Does not automatically update any previously managed entities in the persistence context.

**Physical I/O / index scans**

- **Single scan**:
  - Index is used to locate qualifying rows.
  - Table/heap is visited to update rows and generate the `RETURNING` tuples.

**What is returned to the application**

- The **updated rows** (selected columns) in a single ResultSet.
- The number of updated rows can be inferred from the ResultSet size.

---

### 3. Conceptual Flowchart (Mermaid)

You can paste this into any Mermaid-compatible renderer (or keep it as conceptual documentation in Word).

```mermaid
flowchart LR
    subgraph A["A. Traditional: SELECT ids → UPDATE by ids"]
      C1[Client / Service] -->|"SELECT ... WHERE cond"| O1[ORM / JDBC]
      O1 -->|"SQL -> DB"| P1[DB plan: SELECT]
      P1 --> IDX1[(Index on WHERE column)]
      IDX1 --> TBL1[(Table)]
      TBL1 -->|"rows (ids)"| P1
      P1 --> NET1[Network / ResultSet]
      NET1 --> C1

      C1 -->|"UPDATE ... WHERE id IN (...)"| O2[ORM / JDBC]
      O2 -->|"SQL -> DB"| P2[DB plan: UPDATE]
      P2 --> IDX2[(Index scan)]
      IDX2 --> TBL2[(Table)]
      TBL2 -->|"row update + counter"| P2
      P2 -->|"row count only"| NET2[Network]
      NET2 --> C1
    end

    subgraph B["B. Single-scan: UPDATE ... RETURNING"]
      C2[Client / Service] -->|"UPDATE ... WHERE cond\nRETURNING ..."| O3[ORM / JDBC]
      O3 -->|"SQL -> DB"| P3[DB plan: UPDATE + RETURNING]
      P3 --> IDX3[(Index on WHERE column)]
      IDX3 --> TBL3[(Table)]
      TBL3 -->|"row update + output tuples"| P3
      P3 --> NET3[Network / ResultSet]
      NET3 --> C2
    end
```

---

### 4. Sequence Diagram: UPDATE ... RETURNING

```mermaid
sequenceDiagram
    autonumber
    participant C as Client / Service
    participant O as ORM / JDBC
    participant D as DB Engine
    participant S as Index + Table
    participant N as Network / ResultSet

    C->>O: Execute UPDATE ... WHERE cond RETURNING ...
    O->>D: SQL text + params
    D->>S: Single index scan on WHERE column
    S-->>D: Matching rows
    D->>S: Write updated row versions (MVCC)
    S-->>D: Updated versions
    D-->>N: Stream updated rows (ResultSet)
    N-->>O: Rows over network
    O-->>C: Map to DTOs / result list
```

---

### 5. PostgreSQL SQL Examples

#### 5.1 Bulk-processing pending orders

```sql
-- Bulk-process pending orders and get updated rows back
UPDATE orders o
SET
    status       = 'PROCESSED',
    processed_at = NOW(),
    version      = o.version + 1
WHERE
    o.status = 'PENDING'
  AND o.created_at < NOW() - INTERVAL '1 day'
RETURNING
    o.id,
    o.status,
    o.processed_at,
    o.version;
```

#### 5.2 Cancel orders for a customer and return all columns

```sql
UPDATE orders
SET status = 'CANCELLED'
WHERE customer_id = $1
RETURNING *;
```

---

### 6. Spring Examples

#### 6.1 JdbcTemplate Example

```java
public record OrderUpdateResult(
    long id,
    String status,
    OffsetDateTime processedAt,
    int version
) {}

public List<OrderUpdateResult> bulkProcessPendingOrders(JdbcTemplate jdbcTemplate) {
    String sql = """
        UPDATE orders o
        SET
            status       = 'PROCESSED',
            processed_at = NOW(),
            version      = o.version + 1
        WHERE
            o.status = 'PENDING'
          AND o.created_at < NOW() - INTERVAL '1 day'
        RETURNING
            o.id,
            o.status,
            o.processed_at,
            o.version
        """;

    return jdbcTemplate.query(sql, (rs, rowNum) -> new OrderUpdateResult(
        rs.getLong("id"),
        rs.getString("status"),
        rs.getObject("processed_at", OffsetDateTime.class),
        rs.getInt("version")
    ));
}
```

#### 6.2 JPA EntityManager Native Query Example

```java
@Transactional
public List<OrderUpdateResult> bulkCancelByCustomer(EntityManager em, long customerId) {
    String sql = """
        UPDATE orders
        SET status = 'CANCELLED'
        WHERE customer_id = :customerId
        RETURNING id, status, cancelled_at
        """;

    @SuppressWarnings("unchecked")
    List<Object[]> rows = em
        .createNativeQuery(sql)
        .setParameter("customerId", customerId)
        .getResultList();

    return rows.stream()
        .map(r -> new OrderUpdateResult(
            ((Number) r[0]).longValue(),
            (String) r[1],
            (OffsetDateTime) r[2]
        ))
        .toList();
}
```

Notes:

- This pattern **does not automatically update** previously loaded `Order` entities in the persistence context.
- If you rely on entity state after the bulk update, clear or refresh the persistence context to avoid stale data.

---

### 7. Transactions, MVCC, and When to Use UPDATE ... RETURNING

**Transactional boundaries**

- `UPDATE ... RETURNING` is executed inside a single transaction (for example, with Spring `@Transactional`).
- The index scan, row updates, and row production are atomic from the client’s perspective.

**Concurrency and MVCC**

- PostgreSQL uses **MVCC (Multi-Version Concurrency Control)**.
- The index scan finds visible row versions for this transaction.
- Updating rows creates new versions; `RETURNING` outputs the **post-update versions**.
- Other transactions see a consistent snapshot based on their own isolation level and start time.

**When to choose UPDATE ... RETURNING**

- You need bulk updates and immediate access to the updated rows for:
  - Downstream processing.
  - Event publication.
  - Cache updates.
  - Audit or logging.
- You want:
  - One round-trip between client and database.
  - One physical index/table scan instead of separate `SELECT` and `UPDATE`.

**When SELECT → UPDATE is still appropriate**

- You must:
  - Load entities into the ORM’s persistence context.
  - Navigate complex relationships in application code.
  - Apply per-row business logic in the service layer.
  - Rely heavily on ORM-level callbacks, validations, and dirty checking.

---

### 8. Short Learning Summary

Using `UPDATE ... RETURNING` in PostgreSQL allows the database to **locate, update, and return all qualifying rows in a single logical operation and a single physical index/table scan**, returning the updated rows directly to the application without an extra `SELECT`. This pattern can significantly reduce round-trips and I/O for bulk operations that also need the updated data and is a useful tool for performance-focused database design.


