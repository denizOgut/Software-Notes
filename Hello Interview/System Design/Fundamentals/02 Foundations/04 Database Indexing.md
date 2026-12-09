By maintaining separate data structures optimized for searching, indexes allow databases to quickly locate the exact records we need without examining every row.

# How Database Indexes Work

When we store data in a database, it's ultimately written to disk as a collection of files. The main table data is typically stored as a heap file - essentially a collection of rows in no particular order. Think of this like a notebook where you write entries as they come, one after another.

## Physical Storage and Access Patterns

While the data lives on disk (typically SSDs nowadays), we can only process it when it's in memory. This means every query requires loading data from disk into RAM.

When querying without an index, we need to scan through every page of data one by one, loading each into memory to check if it contains what we're looking for. With millions of pages, this means millions of (relatively) slow disk reads just to find a single record.

But with indexes, we transform our access patterns. Instead of reading through every page of data sequentially, indexes provide a structured path to follow directly to the data we need. They help us minimize the number of pages we need to read from storage by telling us exactly which pages contain our target data. It's the difference between checking every page in a book versus using the table of contents to jump straight to the relevant pages.

## Cost

But indexes aren't free - they come with their own set of trade-offs. Every index we create **==requires additional disk space, sometimes nearly as much as the original data.==**

Write performance takes a hit too. When we insert a new row or update an existing one, the database must update not just the main table, but every index on it. With multiple indexes, a single write operation can trigger several disk writes.

**==So when might indexes actually hurt more than help? The classic case is a table with frequent writes but infrequent reads.==** Think of a logging table where we're constantly inserting new records but rarely querying old ones.

# Types of indexes

## B-Tree Indexes

B-tree indexes are the most common type of database index of all , They achieve this by maintaining a balanced tree structure that minimizes the number of disk reads needed to find any piece of data.

### The Structure of B-trees

A B-tree is a self-balancing tree that maintains sorted data, Unlike binary trees where each node has at most two children, B-tree nodes can have multiple children - typically hundreds in practice. Each node contains an ordered array of keys and pointers, structured to minimize disk reads.

![[Pasted image 20261208231929.png]]

Every node in a B-tree follows strict rules:

- All leaf nodes must be at the same depth
- Each node can contain between m/2 and m keys (where m is the order of the tree)
- A node with k keys must have exactly k+1 children
- Keys within a node are kept in sorted order

### Real-World Examples


- **PostgreSQL** automatically creates ==**unique B-tree indexes**== for `PRIMARY KEY` and `UNIQUE` constraints. In this example, it creates one on `id` and one on `email`. The sorted keys support uniqueness checks and range queries.
- **DynamoDB** keeps items with the same partition key ordered by sort key, enabling ==**range queries within a partition**==.
- **MongoDB** uses **B+ trees**, which store index entries in leaf nodes. `db.users.createIndex({ email: 1 })` creates an index that maps email values to documents.

### Why B-trees are the default choice


- ==**Sorted keys**== make range scans efficient and can satisfy `ORDER BY` without a separate sort.
- ==**Self-balancing**== keeps performance predictable as data grows, even with random inserts and deletes.
- ==**Low disk I/O**== comes from organizing keys into pages so a lookup can visit only a few pages.
- ==**Flexible lookups**== support both exact matches like `email = 'x'` and range conditions like `age > 25`.

## LSM Trees (Log-Structured Merge Trees)


In a system that ingests millions of metrics, B-tree writes can touch leaf pages scattered across disk. At high write rates, that ==**random disk I/O**== can become a bottleneck.

An LSM tree ==**buffers writes in memory and flushes them to disk in sorted batches**==. Updates are written as new entries, so the engine can write many changes together. This makes LSM trees a good fit for sustained, high-volume writes.

The table data is sorted by **primary key**, which makes primary-key lookups efficient. Fast lookups on other fields require separate secondary indexes.

### How LSM Trees Work


1. **Write-Ahead Log (WAL)** — The engine appends each write to a disk log so it can ==**recover unflushed writes after a crash**==.
2. **Memtable** — The engine adds the write to a sorted structure in RAM, often a skip list or red-black tree.
3. **Flush to SSTable** — When the memtable reaches its size limit, the engine freezes it and writes it sequentially to disk as an ==**immutable SSTable**== (Sorted String Table).
4. **Compaction** — The engine merges SSTables in the background and discards older versions and deleted entries when safe. This keeps reads efficient by reducing the number of files they may need to check.

![[Pasted image 20261208233737.png]]

### Negative Impact on Reads


A lookup checks the **active memtable**, then any **immutable memtables** waiting to flush, then the relevant **SSTables** on disk, generally reading newer data first. In the worst case, ==**one key lookup can check many files**==.

**Read Optimizations**

- **Bloom filters** — If a key is ==**definitely absent**==, skip the SSTable. If it might be present, check the file.
- **Sparse indexes** — Use the SSTable’s key range to rule out entire files. Within a candidate file, use its sparse index to find the block that could contain the key.
- **Compaction** — ==**Size-tiered compaction**== generally rewrites less data and leaves more files to check. ==**Leveled compaction**== reduces the files a lookup needs to check at the cost of more rewrites.

### Real-World Examples

Cassandra handles Netflix's billions of viewing events.
RocksDB (built by Facebook) serves as the storage engine for many databases.
DynamoDB is generally understood to use an LSM-tree–style storage architecture optimized for high write throughput;

## Hash Indexes

hash indexes serve a specialized purpose: **==they excel at exact-match queries.==** They're simply a persistent hashmap implementation, trading flexibility for super-fast O(1) lookups.

### How Hash Indexes Work


At their core, hash indexes are just a hashmap that maps indexed values to row locations. The database maintains an array of buckets, where each bucket can store multiple key-location pairs. When indexing a value, the database hashes it to determine which bucket should store the pointer to the row data.

![[Pasted image 20261208234443.png]]

```
buckets[hash("alice@example.com")] -> [ptr to page 1]
buckets[hash("bob@example.com")]   -> [ptr to page 2]
```

Hash collisions are handled by allowing multiple entries per bucket, many systems use chaining with overflow storage when a bucket fills.

This structure makes hash indexes incredibly fast for exact-match queries - just compute the hash, go to the bucket, and follow the pointer. However, this same structure makes them useless for range queries or sorting since similar values are deliberately scattered across different buckets.

### When to Choose Hash Indexes

For system design interviews, you might consider hash indexes when:

- ==**You need the absolute fastest possible exact-match lookups**==
- ==**You'll never need range queries or sorting**==
- ==**You have plenty of memory (hash indexes tend to be larger than B-trees)==**

But in most cases, B-trees will be the better choice. They're nearly as fast for exact matches and give you the flexibility to handle range queries when you need them.

## Geospatial Indexes

while geospatial indexes are fairly specialized in practice - you might never touch them unless you're working with location data - they've become a common focus in interviews. Why? The rise of location-based services like Uber, Yelp, and Find My Friends has made [proximity search](https://www.hellointerview.com/learn/courses/system-design/lesson/proximity-services/proximity-search) a favorite interview topic.

### The Challenge with Location Data


Finding restaurants within five miles means searching inside a ==**circle**==. A B-tree index on latitude finds a wide strip. Adding longitude narrows it to a rectangle that still includes restaurants outside the circle.

A ==**spatial index**== uses both coordinates together, so the database has fewer restaurants to check for exact distance.

### Geohash

**==the core idea is beautifully simple: convert a 2D location into a 1D string in a way that preserves proximity.==**

![[Pasted image 20261208235009.png]]

Imagine dividing the world into four squares and labeling them 0-3. Then divide each of those squares into four smaller squares, and so on. Each division adds more precision to our location description. A geohash is essentially this process, but using a base32 encoding that creates strings like "dr5ru" for locations. The longer the string, the more precise the location:

**==What makes geohash clever is that locations that are close to each other usually share similar prefix strings==**. Two restaurants on the same block might have geohashes that start with "9q8yyk", while a restaurant in a different neighborhood might start with "9q8yym".

**==And here's the real elegance: once we've converted our 2D locations into these ordered strings, we can use a regular B-tree index to handle our spatial queries.==**

The main limitation of geohash is that locations near each other in reality might not share similar prefixes if they happen to fall on different sides of a major grid division - like two restaurants on opposite sides of a street that marks a geohash boundary. But for most applications, this edge case isn't significant enough to matter.

### Quadtree


A quadtree starts with one square covering the whole area. When a square holds too many points, it splits into ==**four equal quadrants**==. Each quadrant can split again until it meets the point limit or reaches the maximum depth.

This gives you ==**smaller squares in dense areas**== and larger squares in sparse areas.

Quadtrees require a specialized tree structure. Databases often use R-tree variants or geohashes, which can use existing B-tree indexes.

### R-Tree


Quadtrees split space into equal squares. R-trees group nearby objects into ==**bounding rectangles that fit the data**==, with larger rectangles containing smaller ones. The same tree can index restaurant locations, roads, and delivery zones.

For a nearby restaurant search, the database skips rectangles outside the search area and explores those that intersect it. The trade-off is that ==**overlapping rectangles can send a query down multiple branches**==.

## Inverted Indexes

While B-trees excel at finding exact matches and ranges, they fall short when we need to search through text content.

```sql
SELECT * FROM posts WHERE content LIKE '%database%';
```

B-tree indexes can only help with prefix matches (like 'database%') or suffix matches (if you index the reversed content). When the pattern could match anywhere within the text, the database has no choice but to check every character of every post, reading entire text fields into memory to look for matches.

**==An inverted index solves this by flipping the relationship between documents and their content. Instead of storing documents with their words, it stores words with their documents.==** Think of it like the index at the back of a textbook - rather than reading every page to find mentions of "ACID properties", you can look up "ACID" and find every page that discusses it.

```json
doc1: "B-trees are fast and reliable"
doc2: "Hash tables are fast but limited"
doc3: "B-trees handle range queries well"
```

```json
b-trees  -> [doc1, doc3]
fast     -> [doc1, doc2]
reliable -> [doc1]
hash     -> [doc2]
tables   -> [doc2]
limited  -> [doc2]
handle   -> [doc3]
range    -> [doc3]
queries  -> [doc3]
```

inverted indexes whenever advanced text search is needed. When developers search GitHub repositories, when users search Slack message history, or when you search through documentation - they're all using inverted indexes under the hood.

There are still trade-offs, of course. Inverted indexes require substantial storage overhead and careful updating. When a document changes, you need to update entries for every term it contains. But for making text searchable, these are trade-offs we're willing to make.

# Index Optimization Patterns

**==B-trees for general-purpose querying, hash indexes for exact matches, geospatial indexes for location data, and inverted indexes for text search.==**

## Composite Indexes

Composite indexes are the most common optimization pattern you'll encounter in practice. Instead of creating separate indexes for each column, we create a single index that combines multiple columns in a specific order.

When we create a composite index, we're really creating a B-tree where each node's key is a concatenation of our indexed columns The B-tree maintains these keys in sorted order based on ``user_id`` first, then ``created_at``. Conceptually, the keys might look like:

This structure is particularly efficient because we're using the B-tree's natural ordering to handle multiple conditions in a single index traversal. We've effectively turned our two-dimensional query (user and time) into a one-dimensional scan through ordered index entries.

### The Order Matters


A composite B-tree index works best when the query uses its ==**leftmost columns**==. For `(user_id, created_at)`, it works well for queries that filter by `user_id` alone or combine it with a `created_at` range. Filtering by `created_at` alone is usually less efficient.

Choose column order based on ==**the queries you need to support**==. A common starting point is equality filters first, followed by the column used for a range filter or sorting.

- **Order history** — `(customer_id, order_date)`
- **Event processing** — `(status, priority, created_at)`
- **Activity feeds** — `(user_id, type, timestamp)`



