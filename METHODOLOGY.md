*How popular programming languages perform with MySQL · Methodology*

# Methodology and test environment

**Every post in this series uses the same test setup. This page describes it once, so the posts can focus on the results.**

## Objectives

Which language is fastest? The question has no single answer without the context of an application. We did not run pure compute benchmarks with tight loops and complex simulations. Instead, we took a practical approach: most application code talks to a database. In that context the question becomes: how much does a language and its MySQL driver actually cost under real concurrency?

## Languages and drivers

Thirteen languages took part in the comparison. Each one uses its most common MySQL driver with default settings.

| Group | Language | Runtime / compiler | MySQL driver | Driver version |
|---|---|---|---|---|
| **Native code** | C | gcc 13.3.0 | libmysqlclient | 8.0.46 |
| **Native code** | C++ | g++ 13.3.0 | libmysqlclient | 8.0.46 |
| **Native code** | Rust | rustc 1.99.1 | mysql crate | 25.0.1 |
| **Native code** | Go | go 1.22.2 | go-sql-driver/mysql | 1.9.3 |
| **Native code** | Swift | swift 6.2 | libmysqlclient | 8.0.46 |
| **Managed runtime** | Java | OpenJDK 21.0.13 | Connector/J | 8.4.0 |
| **Managed runtime** | C# | .NET 8.0.34 | MySqlConnector | 2.4.0 |
| **Interpreted and just-in-time compiled** | Python | CPython 3.12.3 | mysqlclient | 2.3.0 (libmysqlclient 8.4.9) |
| **Interpreted and just-in-time compiled** | PHP | PHP 8.3.6 | mysqli | mysqlnd 8.3.6 |
| **Interpreted and just-in-time compiled** | Ruby | Ruby 3.2.3 | mysql2 | 0.5.7 |
| **Interpreted and just-in-time compiled** | Lua | LuaJIT 2.1 | libmysqlclient via LuaJIT FFI | 8.4.9 |
| **Interpreted and just-in-time compiled** | JavaScript | Node.js 18.19.1 | mysql2 | 3.24.6 |
| **Interpreted and just-in-time compiled** | TypeScript | Node.js 18.19.1, tsc 5.9.3 | mysql2 | 3.24.6 |

The mix of native, managed and interpreted languages is deliberate. Once a database driver and server enter the picture, the comparison is no longer about pure code performance.

Two implementations do not use server-side prepared statements. Python's mysqlclient driver formats query parameters on the client, and the Lua implementation calls the libmysqlclient text protocol directly.

Workers run as operating system threads in every language except three. PHP and Lua have no shared-memory threads, so each worker is a forked process. Go runs each worker as a goroutine with its own dedicated connection.

## Workloads

All languages run the same four workloads. Every worker opens its own connection and does a fixed amount of work, so the total work grows with the number of workers.

- **Workload 1, integer insert.** Each worker inserts 100,000 random integers using a prepared 10-row multi-row INSERT, executed 10,000 times. Autocommit is on, so each statement commits on its own. Throughput is in rows per second.
- **Workload 2, integer fetch and sum.** Each worker runs one prepared SELECT that returns 100,000 rows, fetches every row and sums the values in a 64-bit variable in application code. Throughput is in rows per second.
- **Workload 3, blob insert and MD5.** Each worker generates 20 pseudo-random 1 MiB blobs, computes each blob's MD5 in application code and inserts each blob with its own commit. Throughput is in blobs per second.
- **Workload 4, blob read and MD5.** Each worker reads back its own 20 blobs by primary key with a prepared SELECT and computes the MD5 of each 1 MiB payload in application code. Throughput is in blobs per second.

## How the tests run

| Database | Percona Server for MySQL 8.4.11 |
|---|---|
| **Concurrent workers** | 4, 8, 16, 32, 64, 128, 256, 512 |
| **Connection** | TCP over loopback to 127.0.0.1, TLS disabled, one connection per worker |

The tests are work-based, not time-based. Every language does identical work, and the elapsed time is the outcome. Workers connect and prepare their statements before a start barrier, so connection setup is outside the timed window.

Every implementation uses the same random number generator, seeded per worker, so the integer workloads insert identical values in every language.

To reduce noise, each test ran three times for every language. The results in the charts are the average of the three runs.

## How CPU cost is measured

Client CPU is the user plus system time of the whole benchmark process. Server CPU is the change in the mysqld process's CPU time during the same run. Measuring both shows whether a client is slow because it burns its own CPU or because it waits while the server sits idle.

## Host configuration

Each language ran on its own host against a Percona Server instance on the same machine. All hosts are identical. Where several languages share a host, they ran one after another, never at the same time.

| CPU | Intel Xeon Gold 6230, 2 × 20 cores, 80 logical CPUs with Hyper-Threading |
|---|---|
| **RAM** | 187 GiB DDR4 |
| **Storage** | Intel SSDPE2KE032T8 NVMe SSD, 2.9 TB |
| **OS** | Ubuntu 24.04, kernel 6.8.0-60-generic |

## Database server configuration

The server is configured for maximum raw throughput to keep it out of the way during testing. The buffer pool, at 64 GB, is much larger than the data, commits do not wait for a disk flush, the doublewrite buffer is disabled and binary logging is off. These settings are not crash-safe and are meant for testing only.

```ini
[mysqld]

# Data directory
datadir=/path/to/data

# Disable binary logging
skip-log-bin

# Connection settings (benchmark sweeps go up to 512 client threads)
max_connections = 1000

# Logging
log-error = /path/to/data/mysql-error.log
pid-file = /path/to/data/mysql.pid

# Socket
socket = /tmp/mysql-alloc-test.sock

# Disable SSL requirement
require_secure_transport = OFF

# Other settings
sql_mode = ""
wait_timeout = 288000        # 80 hours
interactive_timeout = 288000 # 80 hours

# Table settings
default-storage-engine = InnoDB

# InnoDB redo log configuration
innodb_redo_log_capacity = 32G

# Minimize flush overhead (not crash-safe, but optimal for testing)
innodb_flush_log_at_trx_commit = 0

# Memory configuration
innodb_buffer_pool_size = 64G
innodb_buffer_pool_instances = 16
innodb_io_capacity = 20000

# Performance optimizations
innodb_flush_method = O_DIRECT
innodb_log_buffer_size = 256M
innodb_doublewrite = OFF

# --- Maximum write throughput, no disk sync after each commit (v3) ---
# Redo flushed by a background thread ~once/sec, not at commit (set above):
#   innodb_flush_log_at_trx_commit = 0
sync_binlog = 0                       # binlog is off anyway (skip-log-bin)
innodb_flush_neighbors = 0            # SSD/NVMe: don't coalesce neighbor pages
innodb_io_capacity_max = 40000
innodb_adaptive_flushing = ON
innodb_max_dirty_pages_pct = 90       # let dirty pages accumulate in the pool
innodb_change_buffering = all
innodb_autoinc_lock_mode = 2          # interleaved auto-inc: concurrent inserts don't serialize
innodb_purge_threads = 4
innodb_log_writer_threads = ON
# Big packets for multi-row INSERTs and 1 MiB blobs
max_allowed_packet = 256M
innodb_buffer_pool_chunk_size = 1G
```

## Source code

The benchmark specification, all thirteen implementations and the test harness are in the [GitHub repository](https://github.com/Percona-Lab-results/mysql-lang-bench).

