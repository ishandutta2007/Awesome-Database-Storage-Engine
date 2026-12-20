<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Database Storage Engine Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Storage-Engine/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Database-Storage-Engine?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Storage-Engine/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Database Storage Engine

## 🚀 Top Database Storage Engine Ecosystem

**Curated List of Managed SaaS Platforms & Open-Source GitHub Storage Engines**  
*Focused on LSM-Tree Engines, B-Tree / B+Tree Internals, Embedded Key-Value Stores & High-Throughput Persistence*  
**Last updated: March 2026**

This repository tracks notable **SaaS/hosted database platforms** and **open-source storage engine projects** for **Database Storage Engines**. These foundational systems provide the low-level data structures and persistence layers that determine how databases read, write, compact, and recover data—covering everything from **LSM-tree engines** optimized for write throughput to **B-tree / B+tree engines** optimized for predictable read latency, and the **embedded key-value libraries** that power modern distributed databases.

**Examples** include RocksDB, LevelDB, WiredTiger, InnoDB, LMDB, BadgerDB, Pebble, bbolt, sled, FASTER, and redb.

**Open-source emphasis**: This guide highlights major active projects for self-hosted storage engines, open-source key-value libraries, and community-driven persistence—ideal for database developers, systems engineers, and infrastructure teams seeking to understand or embed the storage engine layer without commercial licensing.

🤝 Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The broader global **Database Management System (DBMS)** market is valued at **$132B–$161B** (growing at ~10.8%–13.3% CAGR), with cloud-managed database services scaling past **$350B+** as enterprises adopt AI/vector and high-throughput workloads. The sector is **moderately-to-highly fragmented**: a handful of hyperscalers (AWS, Google Cloud, Microsoft, Oracle) consolidate cloud-managed revenue, while the underlying open-source and embedded storage engine ecosystem remains highly fragmented across specialized LSM-tree, B-tree, and hybrid architectures due to polyglot persistence.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Annual Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB](https://aws.amazon.com/dynamodb/)** | Managed key-value and document database using partitioned B-tree internals for predictable single-digit millisecond latency at any scale. | Starts at **$0.25/GB-month** (Standard storage) + **$1.25/million** write request units and **$0.25/million** read request units (On-Demand). | **Always Free (Forever):** **25 GB** storage, **25 WCU**, **25 RCU** (Provisioned mode), **25 rWCUs** (Global Tables), and **2.5M** DynamoDB Streams read requests/month. | **~$716.92B** (Amazon, FY2025) |
| **[Google Cloud Bigtable](https://cloud.google.com/bigtable)** | Managed wide-column store built on Google's LSM-tree heritage (the first database based on LSM-trees) for high-throughput analytical and operational workloads. | Starts at **$0.65/node-hour** (Standard Enterprise Edition compute) + **$0.17/GB-month** (SSD storage). | **Free Trial Only:** **10 days** without a billing account (extendable to **90 days** with billing linked); limited to a **1-node SSD cluster** and up to **500 GB** storage. | **~$402.84B** (Alphabet/Google, FY2025) |
| **[MongoDB Atlas (WiredTiger)](https://www.mongodb.com/atlas)** | Managed MongoDB with WiredTiger (B-tree indexes, optional LSM-tree storage), optimistic concurrency control, checkpoints, and dynamic ticket scheduling. | **Flex Tier** starts at **$0.011/hour** (~$8–$30/month, 5 GB storage); **Dedicated (M10)** starts at **$0.08/hour** (~$56.94/month, 10 GB storage). | **Always Free (M0, Forever):** **512 MB** storage, shared vCPU/RAM, **500** concurrent connections, **100 ops/sec**, ~10 GB/week data transfer (pauses after 30 days of inactivity). | **~$2.46B** (MongoDB, Inc., FY2026) |

## 🛠️ Open-Source GitHub Projects

*(Sorted descending by GitHub_Stars_Count)*

- **[LevelDB](https://github.com/google/leveldb)** [![GitHub_Stars](https://img.shields.io/github/stars/google/leveldb?style=social&color=white)](https://github.com/google/leveldb/stargazers)  
  **Google's original LSM-tree embedded key-value library.** **BSD-3-Clause**, C++. **Leveled compaction**—simpler than RocksDB, less tunable, ideal for learning or simple embedded use. Used in Google Chrome and Riak KV.

- **[RocksDB](https://github.com/facebook/rocksdb)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers)  
  **The most widely deployed open-source LSM-tree storage engine.** **Apache 2.0 / GPLv2 dual licensed**, C++ library. Powers MySQL MyRocks, CockroachDB, TiKV, YugabyteDB, Dgraph, and ArangoDB. Highly configurable compaction, bloom filters, and block cache, with trade-offs around write amplification and compaction stalls.

- **[BadgerDB](https://github.com/dgraph-io/badger)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/badger?style=social&color=white)](https://github.com/dgraph-io/badger/stargazers)  
  **Fast, embeddable key-value database in pure Go with LSM-tree and value log separation.** **Apache-2.0**, pure Go. Stores large values separately from LSM-tree keys, reducing compaction cost for large-value workloads. Used in Dgraph.

- **[InnoDB (MySQL)](https://github.com/mysql/mysql-server)** [![GitHub_Stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers)  
  **MySQL's default ACID-compliant storage engine with a clustered B-tree index.** Primary key IS the B-tree, delivering predictable 3–5 page I/O lookups and stable p99 latency with mature operational tooling for OLTP workloads.

- **[bbolt](https://github.com/etcd-io/bbolt)** [![GitHub_Stars](https://img.shields.io/github/stars/etcd-io/bbolt?style=social&color=white)](https://github.com/etcd-io/bbolt/stargazers)  
  **Pure Go B+tree embedded key-value database** (maintained fork of BoltDB used by etcd). **MIT**, pure Go. Read-heavy, simple, zero background compaction—a reliable default for Go embedded KV.

- **[sled](https://github.com/spacejam/sled)** [![GitHub_Stars](https://img.shields.io/github/stars/spacejam/sled?style=social&color=white)](https://github.com/spacejam/sled/stargazers)  
  **Modern embedded database in Rust.** Combines a lock-free B+tree / pagecache architecture with high-throughput concurrent access and crash safety.

- **[FASTER](https://github.com/microsoft/FASTER)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/FASTER?style=social&color=white)](https://github.com/microsoft/FASTER/stargazers)  
  **Microsoft Research's concurrent key-value store & log-structured hybrid engine.** **MIT**, C# and C++. Designed for point lookups and heavy updates larger than memory using a hybrid log and latch-free hash index.

- **[goleveldb](https://github.com/syndtr/goleveldb)** [![GitHub_Stars](https://img.shields.io/github/stars/syndtr/goleveldb?style=social&color=white)](https://github.com/syndtr/goleveldb/stargazers)  
  **Pure Go implementation of LevelDB.** Lightweight LSM-tree key-value store for Go projects needing minimal dependencies.

- **[Pebble](https://github.com/cockroachdb/pebble)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/pebble?style=social&color=white)](https://github.com/cockroachdb/pebble/stargazers)  
  **CockroachDB's high-performance LSM-tree key-value store in Go.** **BSD-3-Clause**, pure Go. Delivers RocksDB-class LSM performance and strong range scan throughput without CGo dependencies.

- **[redb](https://github.com/cberner/redb)** [![GitHub_Stars](https://img.shields.io/github/stars/cberner/redb?style=social&color=white)](https://github.com/cberner/redb/stargazers)  
  **Simple, portable, high-performance, ACID, embedded key-value store in Rust.** **MIT / Apache-2.0**. Uses copy-on-write B-trees inspired by LMDB with a safe Rust API.

- **[NutsDB](https://github.com/nutsdb/nutsdb)** [![GitHub_Stars](https://img.shields.io/github/stars/nutsdb/nutsdb?style=social&color=white)](https://github.com/nutsdb/nutsdb/stargazers)  
  **Simple, fast, embeddable, persistent key-value store in pure Go.** **Apache-2.0**. Uses a Bitcask-style append-only model with support for list, set, and sorted-set data structures.

- **[LMDB](https://github.com/LMDB/lmdb)** [![GitHub_Stars](https://img.shields.io/github/stars/LMDB/lmdb?style=social&color=white)](https://github.com/LMDB/lmdb/stargazers)  
  **Ultra-fast embedded B-tree with copy-on-write and no WAL.** Memory-mapped, crash-safe by design with a single-writer / concurrent-reader model. Ideal for read-heavy embedded workloads.

- **[WiredTiger](https://github.com/wiredtiger/wiredtiger)** [![GitHub_Stars](https://img.shields.io/github/stars/wiredtiger/wiredtiger?style=social&color=white)](https://github.com/wiredtiger/wiredtiger/stargazers)  
  **MongoDB's default storage engine with B-tree indexes and optional LSM-tree storage.** Features optimistic concurrency control, checkpoints, and high-concurrency scalability.

**Choosing an Engine**: Choose **RocksDB** or **Pebble** for high-write LSM-tree workloads, **BadgerDB** for large-value Go workloads, **InnoDB** for OLTP with range scans, **LMDB** or **redb** for read-heavy crash-safe embedded storage without WAL, and **FASTER** for hybrid-log point-lookup workloads.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Storage-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Storage-Engine&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Database Storage Engine**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new storage engines or updates
- 📢 **Sharing** it with your team and the database systems community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Storage engines are embedded libraries that write directly to disk; **data corruption or loss from misconfiguration can be irreversible**. Test recovery and backup procedures thoroughly before production use.
- **Engine choice is a workload decision, not a database brand decision.** Validate whether your workload is write-heavy (RocksDB, Pebble, BadgerDB), read-heavy (InnoDB, LMDB, redb), or hybrid (WiredTiger, FASTER) before committing.

---

**Made for database developers, systems engineers, and organizations building persistence infrastructure.**
