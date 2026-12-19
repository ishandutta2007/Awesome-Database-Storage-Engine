# Awesome-Database-Storage-Engine
# Awesome-Database-Storage-Engine

## Top Database Storage Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LSM-Tree Engines, B-Tree Internals & Self-Hosted Key-Value Stores*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Storage Engines**. These tools provide the low-level data structures that determine how databases read, write, and persist data—covering everything from LSM-tree engines optimized for write throughput to B-tree engines optimized for read latency, and the embedded libraries that power them.

**Examples** include RocksDB, WiredTiger, InnoDB, LMDB, LevelDB, and BadgerDB (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted storage engines, open-source key-value libraries, and community-driven persistence—ideal for database developers, systems engineers, and teams seeking to understand or embed the engine layer without commercial licensing. The open-source landscape is genuinely mature: **RocksDB** powers YugabyteDB, CockroachDB, and TiKV , **WiredTiger** is MongoDB's default engine with B-tree indexes and LSM-tree storage , and **LMDB** delivers copy-on-write B-tree performance with 5–20x faster reads than BerkeleyDB .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Annual Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB](https://aws.amazon.com/dynamodb/)** | Managed key-value and document database using partitioned B-tree internals for predictable single-digit millisecond latency at any scale. | Starts at **$0.25/GB-month** (Standard storage) + **$1.25/million** write request units and **$0.25/million** read request units (On-Demand). | **Always Free (Forever):** **25 GB** storage, **25 WCU**, **25 RCU** (Provisioned mode), **25 rWCUs** (Global Tables), and **2.5M** DynamoDB Streams read requests/month. | **~$716.92B** (Amazon, FY2025) |
| **[Google Cloud Bigtable](https://cloud.google.com/bigtable)** | Managed wide-column store built on Google's LSM-tree heritage (the first database based on LSM-trees) for high-throughput analytical and operational workloads. | Starts at **$0.65/node-hour** (Standard Enterprise Edition compute) + **$0.17/GB-month** (SSD storage). | **Free Trial Only:** **10 days** without a billing account (extendable to **90 days** with billing linked); limited to a **1-node SSD cluster** and up to **500 GB** storage. | **~$402.84B** (Alphabet/Google, FY2025) |
| **[MongoDB Atlas (WiredTiger)](https://www.mongodb.com/atlas)** | Managed MongoDB with WiredTiger (B-tree indexes, optional LSM-tree storage), optimistic concurrency control, checkpoints, and dynamic ticket scheduling. | **Flex Tier** starts at **$0.011/hour** (~$8–$30/month, 5 GB storage); **Dedicated (M10)** starts at **$0.08/hour** (~$56.94/month, 10 GB storage). | **Always Free (M0, Forever):** **512 MB** storage, shared vCPU/RAM, **500** concurrent connections, **100 ops/sec**, ~10 GB/week data transfer (pauses after 30 days of inactivity). | **~$2.46B** (MongoDB, Inc., FY2026) |

## Open-Source GitHub Projects

- **[RocksDB](https://github.com/facebook/rocksdb)**  
  **The most widely deployed open-source LSM-tree storage engine.** **Apache 2.0 / GPLv2 dual licensed**, C++ library—not a standalone server . **Leveled compaction is the default**—a key may be rewritten ~10x as it moves through levels . **Used as the storage engine in other databases**: MySQL MyRocks, CockroachDB, TiKV, YugabyteDB, Dgraph, Nebula Graph, and ArangoDB [citation:1][citation:5]. **Highly configurable**—compaction strategy, bloom filters, block cache, and write buffer are all tunable . **Trade-offs**: **10–30x write amplification** under leveled compaction , **read amplification** for absent keys without bloom filters , and **compaction stalls** that cause severe tail latency spikes [citation:2][citation:9]. **Best for embedded key-value workloads needing high write throughput** and teams willing to tune compaction for their workload.

- **[WiredTiger](https://github.com/wiredtiger/wiredtiger)**  
  **MongoDB's default storage engine with B-tree indexes and LSM-tree storage.** **B-tree backbone**—leaf nodes store sorted key-value pairs with an in-memory index of fence pointers [citation:8]. **Uses B-trees for indexes and supports LSM-trees as the primary storage structure** [citation:1]. **Optimistic concurrency control**—intent locks at global, database, and collection levels; write conflicts trigger transparent retries [citation:4][citation:10]. **Checkpoints** provide recovery points; the previous checkpoint remains valid during a new checkpoint write [citation:4]. **Trade-off**: **highest IO amplification per operation** among tested engines—in-place page updates fail to fully absorb fine-grained updates in memory, causing frequent read-modify-write operations [citation:14]. **Best for MongoDB deployments** and teams wanting B-tree read predictability with LSM-tree write characteristics.

- **[InnoDB (MySQL)](https://github.com/mysql/mysql-server)**  
  **MySQL's default ACID-compliant storage engine with a clustered B-tree index.** **Clustered index**—the primary key IS the B-tree, so row data lives in leaf pages [citation:5]. **B-tree properties**: read-optimized with predictable 3–5 page I/O lookups , **5–10x write amplification** from whole-page rewrites plus WAL , and **stable p99 latency** with no background compaction stalls [citation:9]. **Operational tooling is mature**—VACUUM, pg_repack, buffer pool tuning, online index rebuilds [citation:9]. **Best for OLTP workloads with frequent range scans** and teams wanting decades of operational tooling and predictable read latency.

- **[LMDB](https://github.com/LMDB/lmdb)**  
  **Ultra-fast embedded B-tree with copy-on-write and no WAL.** **Copy-on-write B-tree**—crash-safe by design without a write-ahead log [citation:5]. **Single-writer model** with concurrent readers; **read transactions see a consistent snapshot** [citation:11]. **Performance**: **5–20x faster reads** and **2–5x faster writes** than BerkeleyDB; **1/4 the RAM** of BDB [citation:11]. **Tested exhaustively** on all major filesystems (btrfs, ext2/3/4, jfs, ntfs, reiserfs, xfs, zfs) and proven corruption-proof in real-world conditions [citation:11]. **Trade-off**: **long-lived read transactions** prevent page reclaiming—the DB file can grow rapidly into append-only behavior until those transactions close [citation:11]. **Best for read-heavy embedded workloads** (OpenLDAP uses it) and teams wanting crash safety without WAL overhead.

- **[LevelDB](https://github.com/google/leveldb)**  
  **Google's original LSM-tree embedded key-value library.** **BSD-3-Clause**, C++ . **Leveled compaction**—simpler than RocksDB, less tunable, good for learning or simple embedded use [citation:5]. **First LSM-tree database was Google BigTable; Google then released LevelDB under an open license** [citation:1]. **Used in Google Chrome and Riak KV** [citation:1]. **Trade-off**: less actively developed than RocksDB—fewer features and optimizations. **Best for simple embedded key-value needs** and teams wanting a minimal LSM-tree implementation to study or embed.

- **[Pebble](https://github.com/cockroachdb/pebble)**  
  **CockroachDB's high-performance LSM key-value store in Go.** **BSD-3-Clause**, pure Go . **Powers CockroachDB as its storage engine** [citation:6]. **RocksDB-class LSM performance** without CGo dependencies—pure Go means easier cross-compilation and deployment. **Write and range scan performance are strong** [citation:12]. **Trade-off**: API and operational surface are heavier than bbolt—not a drop-in for simple embedded needs [citation:12]. **Best for Go teams wanting RocksDB-level LSM performance** without C++ dependencies.

- **[BadgerDB](https://github.com/dgraph-io/badger)**  
  **Fast, embeddable key-value database in pure Go with LSM tree and value log separation.** **Apache-2.0**, pure Go . **Value log separation**—large values are stored separately from LSM-tree keys, reducing compaction cost **2.5–111x versus LevelDB** for large-value workloads [citation:9]. **Write-fast, SSD-friendly, TTL, versioning** [citation:12]. **Used in Dgraph** [citation:12]. **Trade-off**: multiple files and higher memory usage than simpler embedded stores [citation:12]. **Best for write-heavy, large-value workloads** in Go applications needing TTL and versioning.

### Additional Strong Open-Source Options

- **Tidehunter** — **LSM-tree variant eliminating value compaction by treating WAL as permanent storage.** **763K writes/sec on 1TB dataset with 1KB values**—**6.8x higher than RocksDB** and **2.2x higher than BlobDB** [citation:15]. **Production-ready and deployed in Sui blockchain** [citation:15]. **Best for large-value workloads** (content-addressable storage, deduplication, blockchain validators) where RocksDB's compaction overhead is prohibitive.
- **Bitcask** — **Log-structured hash-table model** used by Riak [citation:8]. **Append-only log with in-memory keydir**—reads are one disk seek, writes are sequential appends. **Best for workloads where the key set fits in memory** and values are large.
- **bbolt** — **Pure Go B+tree embedded database** (fork of BoltDB). **Read-heavy, simple, no background compaction**—good default for Go embedded KV when you don't need LSM write throughput [citation:12].
- **goleveldb** — **Pure Go port of LevelDB**—lightweight LSM for older projects or minimal dependencies [citation:12].
- **NutsDB** — **Bitcask/class-LSM hybrid in Go** with list/set/zset data structures—an "embedded mini-Redis" [citation:12].

**Frameworks for building custom systems**: Choose **RocksDB** for high-write embedded workloads needing the broadest ecosystem, **WiredTiger** if you're extending MongoDB, **InnoDB** for OLTP with range scans and mature tooling, and **LMDB** for read-heavy crash-safe embedded storage without WAL. For Go teams, **Pebble** (RocksDB-class LSM) or **BadgerDB** (large-value optimization) are the primary choices.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Storage engines are embedded libraries that write directly to disk; **data corruption or loss from misconfiguration can be irreversible**. Test recovery and backup procedures thoroughly before production use.
- **Engine choice is a workload decision, not a database brand decision.** **LSM-trees optimize writes**—RocksDB sustains **up to 10x higher write throughput** than B-tree engines on the same hardware [citation:9], but pays with **10–30x write amplification** under leveled compaction [citation:15] and **compaction stalls** that cause severe p99 latency spikes [citation:2]. **B-trees optimize reads**—InnoDB and PostgreSQL deliver **predictable 3–5 page I/O lookups** with stable p99 latency , but pay with **5–10x write amplification** from whole-page rewrites [citation:9]. **WiredTiger is a hybrid**—B-trees for indexes, LSM-trees for storage [citation:1], but exhibits the **highest IO amplification** among tested engines [citation:14]. **LMDB eliminates WAL** with copy-on-write B-tree [citation:5], but long-lived read transactions can cause unbounded file growth [citation:11]. **Validate whether your workload is write-heavy (RocksDB, Pebble, BadgerDB), read-heavy (InnoDB, LMDB), or hybrid (WiredTiger)** before committing.

---

**Made for database developers, systems engineers, and organizations building persistence infrastructure.**  
Let's make database storage engines more open, workload-matched, and operationally predictable.
