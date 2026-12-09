Data modeling is the process of defining how your application’s data is structured, stored, and related. In practice, this means deciding what entities exist, how they’re identified, and how they connect to one another.

# Database Model Options

Before you can design a schema, you need to pick what type of database you're working with. Different database models shape how you structure your data, so this choice affects everything that follows.

In interviews, the temptation is to show off by choosing exotic database types. Resist this. **==Most of the time, the right answer is a relational database.==**

## Relational Databases (SQL)

Relational databases organize data into tables with fixed schemas, where rows represent entities and columns represent attributes. They enforce relationships through [foreign keys](https://www.hellointerview.com/learn/courses/system-design/lesson/foundations/data-modeling#entities-keys-relationships) and provide [ACID](https://en.wikipedia.org/wiki/ACID) guarantees for transactions.

**Example technologies include** [PostgreSQL](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-reads/postgres), [MySQL](https://www.mysql.com/), and [SQLite](https://www.sqlite.org/index.html).

## Document Databases

Document databases store data as JSON-like documents with flexible schemas, making them good for rapidly evolving applications where you don't know all your data fields upfront. Your data modeling becomes more about nesting and embedding related information within documents rather than normalizing across tables.

> System design interviews intentionally scope functional requirements to a clear, concise set. This means you're unlikely to have "evolving schemas" in the first place, which removes the main reason to choose document databases. Only consider them if your interviewer explicitly mentions rapidly changing data structures.



Consider a document database when ==**schemas change frequently**==, records have different structures, or deeply nested data would require many SQL joins. For example, some user profiles may have extensive work histories while others contain only basic details.

==**Embed related data in the same document**== to reduce cross-collection lookups and speed up reads. The trade-off is potentially higher storage use and more complex updates.

**Examples** include MongoDB and CouchDB.

## Key-Value Stores


Key-value stores provide fast ==**exact-key lookups**== with limited query flexibility. They work well for caching, session storage, feature flags, and write-heavy workloads with simple access patterns.

A common setup uses ==**SQL as the source of truth**== for durable storage and complex queries, with Redis caching frequently accessed data.

Keep the key structure flat and ==**duplicate data across keys**== to support different access patterns. This speeds up reads, but updates must keep the copies in sync. [Denormalization](https://www.hellointerview.com/learn/courses/system-design/lesson/foundations/data-modeling#normalization-vs-denormalization)

## Wide-Column Databases

**When to consider over SQL:** When you have enormous write volumes, time-series data, or analytics workloads where you primarily append data and run aggregations. Think telemetry, event logging, or IoT sensor data.

**Data modeling impact:** You'll design around query patterns even more than with SQL, often duplicating data across different column families to support various access patterns. Time becomes a first-class citizen in your modeling.

## Graph Databases

Graph databases store data as nodes and edges, optimizing for traversing relationships between entities.

**When to consider over SQL:** **==Honestly? Almost never in interviews.==** The classic examples are social networks and recommendation engines, but even Facebook models their social graph with MySQL.

> Graph databases are a common mistake in interviews. They sound sophisticated but add unnecessary complexity. Even "graph-heavy" companies like LinkedIn and Twitter use SQL for their core relationship data. Other databases can handle the primary query patterns without the operational complexity that comes with specialized graph systems.


# Schema Design Fundamentals

## Start with Requirements



==**Data volume**== determines where data can live. If users and posts need separate stores at scale, each needs its own schema and a way to reference related records across stores.

==**Access patterns**== drive most schema decisions. Ask what queries each API endpoint needs to support. A news feed might need denormalized data or carefully designed indexes. An analytics dashboard might need tables optimized for aggregations over time.

==**Consistency requirements**== determine which data should stay together. Financial transactions often keep related records in one database so ACID transactions can prevent partial updates. An activity feed can tolerate a like appearing a few seconds late, so **eventual consistency** gives you more flexibility to split data across stores.

> In interviews, explicitly tie your schema choices back to these factors. For example, _"Since we need to load feeds quickly and likes can be eventually consistent, I'll denormalize like counts into the posts table."_ That shows you're reasoning instead of memorizing patterns.

## Entities, Keys & Relationships

Once you’ve identified your [core entities](https://www.hellointerview.com/learn/courses/system-design/lesson/orientation/delivery#core-entities-2-minutes), the next step is to map them into tables (or collections) with clear identifiers and relationships.

> In interviews, just pick an obvious primary key and explain why.

**Relationships and Constraints**

- **One-to-many (1:N)** — A user can have many posts, and a post can have many comments.
- **Many-to-many (N:M)** — A user can like many posts, and many users can like the same post.
- **One-to-one (1:1)** — Uncommon and may indicate that the two tables can be merged.

SQL uses ==**foreign keys**== to enforce **referential integrity**. For example, `posts.user_id → users.id` prevents a post from referencing a user who doesn’t exist. These checks add work to writes. Some large-scale SQL systems move them into application code, which is also common in NoSQL.

==**Database constraints**== such as `NOT NULL`, `UNIQUE`, and `CHECK` validate data on writes. For example, `UNIQUE` can prevent duplicate emails, and `CHECK` can require positive prices.


## Indexing for Access Patterns

Indexes are data structures that help the database find records quickly without scanning every row. Think of them like the index in a book - instead of reading every page to find "normalization," you look it up in the index and jump directly to page 149. While data modeling in an interview, you'll typically want to callout which columns are indexed and why.

## Normalization vs Denormalization

Normalization means storing each piece of information in exactly one place. User data lives only in the users table, not duplicated across other tables. This prevents data anomalies where updates happen in one place but not another, leaving your system with inconsistent state.

That said, even **==if you need denormalized quick access for performance, you can just put a cache in front that has a denormalized representation of the data. Your source of truth stays clean and normalized, but your cache can have pre-computed joins, aggregations, or whatever structure makes reads fast.==**

## Scaling and Sharding

**Shard by the primary access pattern.** If you mostly query "posts by user," shard by user_id. This keeps a user's posts on the same database, avoiding expensive cross-shard queries.

>Be careful with time-range sharding. While it sounds appealing for "recent posts" queries, all current writes hit the same shard (the latest time range), creating a hot shard. This is usually an anti-pattern for write-heavy systems. Time-range partitioning works better for archival or analytics workloads where recent data is read-heavy but writes are spread out.

**Avoid cross-shard queries** whenever possible. If your timeline feature needs to show posts from multiple users a user follows, and you've sharded by user_id, you'll have to query multiple shards and merge results. This is expensive and complex.

Your choice of shard key is often permanent and affects every query. Think carefully about your primary access patterns before choosing how to shard your data.

