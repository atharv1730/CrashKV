# CrashKV — Project Specification

## 1. Overview

CrashKV is an embedded, persistent key-value storage engine written in
C++20. It is designed to provide reliable local data storage through
a lightweight C++ library and an interactive command-line interface.

The storage architecture is inspired by Bitcask and uses an append-only
log to persist records on disk, alongside an in-memory hash index that
maps keys to their latest record locations.

CrashKV focuses on the following engineering objectives:

- Data integrity and durability
- Crash recovery
- Efficient key-based retrieval
- Storage space reclamation through log compaction
- Thread-safe database operations
- Measurable and reproducible performance

The project emphasizes explicit correctness guarantees, predictable
failure behavior, and systematic verification through automated testing,
fault injection, and benchmarking.

## 2. Motivation

Applications that maintain persistent local state must handle failures
such as unexpected process termination, interrupted writes, storage
errors, and concurrent access to shared data.

A storage engine must define when a write is considered successful,
which updates are guaranteed to survive a failure, and how a consistent
database state can be reconstructed during recovery.

CrashKV explores these challenges through the implementation of a
log-structured storage engine with explicit durability policies,
integrity verification, and crash recovery mechanisms.

The project investigates several fundamental storage engineering
trade-offs:

- Write throughput versus durability
- Memory consumption versus lookup efficiency
- Storage utilization versus compaction overhead
- Concurrency versus synchronization overhead
- Recovery time versus persistent metadata complexity

These trade-offs will be evaluated using reproducible workloads,
automated correctness tests, controlled failure scenarios, and
performance benchmarks.


## 3. Design Goals

CrashKV prioritizes correctness, durability, and recoverability.
Performance optimizations must preserve the guarantees associated
with the selected durability policy.

### 3.1 Correctness

- Maintain well-defined semantics for all database operations.
- Ensure that reads return the latest visible value for a key.
- Prevent deleted keys from reappearing during recovery or compaction.
- Prevent incomplete operations from producing partially visible records.

### 3.2 Durability

- Provide explicit durability policies for write operations.
- Ensure acknowledged durable writes survive failures covered by the
  documented failure model.
- Communicate synchronization and storage failures to the caller.

### 3.3 Crash Recovery

- Reconstruct the in-memory index from persistent storage.
- Recover from interrupted writes according to a documented recovery
  policy.
- Maintain recoverability when compaction is interrupted.
- Preserve database consistency across repeated recovery attempts.

### 3.4 Data Integrity

- Validate persistent records using checksums and structural validation.
- Detect malformed records and invalid record lengths.
- Report detected corruption explicitly.
- Avoid silently discarding valid data during recovery.

### 3.5 Simplicity and Maintainability

- Maintain clear boundaries between database components.
- Define explicit ownership and lifetime rules for system resources.
- Prefer simple, verifiable designs over unnecessary complexity.
- Document significant architectural decisions and their trade-offs.

### 3.6 Performance

- Support expected constant-time in-memory index lookups with respect
  to the number of indexed keys.
- Avoid full database scans during normal key retrieval.
- Evaluate performance using reproducible benchmarks.
- Introduce optimizations based on measured bottlenecks.

### 3.7 Storage Efficiency

- Store record locations in memory without requiring all values to
  reside in RAM.
- Reclaim storage occupied by obsolete records through compaction.
- Preserve live records and deletion semantics during compaction.

### 3.8 Concurrency

- Support thread-safe database operations within a single process.
- Define visibility and ordering guarantees for concurrent operations.
- Prevent data races and unsafe access to shared resources.
- Coordinate concurrent access during database maintenance operations.

### 3.9 Verifiability

- Validate database behavior through automated unit and integration tests.
- Use randomized reference-model testing to verify operation semantics.
- Evaluate recovery guarantees through controlled fault injection.
- Use sanitizers and static analysis to identify implementation defects.
- Maintain reproducible testing and benchmarking procedures.

## 4. Non-Goals

CrashKV is designed as an embedded, single-node key-value storage
engine. The following capabilities are outside the scope of the
initial project:

- Distributed consensus protocols
- Distributed replication and sharding
- SQL parsing and relational query execution
- Multi-key ACID transactions
- Distributed transactions
- Simultaneous access to the same database by multiple processes
- Client-server networking and remote database access
- Authentication and user management
- Graphical user interfaces and administrative dashboards
- Cloud infrastructure and deployment orchestration
- Compatibility with existing database protocols or file formats
- Production-grade support for arbitrary operating systems and filesystems

The project focuses on the correctness, reliability, and performance
of the underlying storage engine within its documented operating
constraints.



## 5. Functional Requirements

CrashKV shall provide the following operations through its public
C++ library. An interactive command-line interface shall expose
corresponding functionality for manual database interaction.

### 5.1 Open

The database shall support opening a database at a specified
filesystem path.

- Support opening an existing database.
- Support creating a missing database through an explicit
  configuration option.
- Reject attempts to open a missing database when creation is disabled.
- Enforce exclusive ownership of a database directory by a single
  database instance, including within the same process.
- Reject attempts to open an already-owned database directory.
- Validate persistent storage and reconstruct the in-memory index
  before accepting operations.
- Report initialization, recovery, and storage failures to the caller.

### 5.2 Put

The database shall support inserting and updating key-value pairs
through upsert semantics.

- Insert a new record when the key does not exist.
- Replace the logical value of an existing key when the key exists.
- Preserve the original byte representation of keys and values.
- Reject invalid keys and values according to the data model.
- Ensure that partially written records are never exposed as
  successful updates.
- Apply the configured durability policy before acknowledging success.

The C++ library shall perform updates without requiring human
interaction.

### 5.3 Get

The database shall support retrieving the latest visible value
associated with a key.

- Return the stored value when the key exists.
- Return a distinct `NotFound` result when the key does not exist.
- Distinguish between missing keys and existing keys containing
  empty values.
- Retrieve records using the in-memory index without performing
  a sequential scan of the database.
- Report detected corruption and storage errors separately from
  missing-key results.

### 5.4 Delete

The database shall support logical deletion of existing keys.

- Remove the specified key from the visible database state.
- Return success when an existing key is successfully deleted.
- Return `NotFound` when the specified key does not exist.
- Preserve deletion semantics across recovery and compaction,
  subject to the selected durability policy.
- Apply the configured durability policy to deletion records before
  acknowledging a successful deletion.
- Avoid writing unnecessary deletion records for absent keys.
- Ensure repeated deletion attempts leave the key absent in the
  absence of intervening writes.

### 5.5 Sync

The database shall provide an explicit synchronization operation.

- Synchronize preceding successful writes to persistent storage
  according to the documented durability guarantees.
- Return success only after the required synchronization operations
  complete successfully.
- Report synchronization failures to the caller.
- Preserve the logical contents of the database.

### 5.6 Compact

The database shall support reclaiming storage occupied by obsolete
records.

- Retain the latest visible value of every live key.
- Preserve deletion semantics.
- Remove obsolete records when safe to do so.
- Maintain recoverability if compaction is interrupted.
- Publish replacement storage files using a crash-safe protocol.
- Report compaction failures without silently discarding valid data.

### 5.7 Stats

The database shall expose operational and storage statistics.

The initial statistics shall include:

- Number of live keys
- Number of log segments
- Total log storage size
- Live record bytes
- Obsolete record bytes

Retrieving statistics shall not modify the logical contents of
the database.

### 5.8 Close

The database shall support explicit closure and resource cleanup.

- Stop accepting new operations once closure begins.
- Coordinate completion of operations already in progress.
- Synchronize pending writes before reporting successful closure.
- Release file descriptors, database locks, and allocated resources.
- Report synchronization and closure failures to the caller.
- Prevent database operations after closure until the database
  is reopened.

### 5.9 Command-Line Interface

CrashKV shall provide an interactive command-line interface that
uses the public database library.

The CLI shall support:

- Opening and closing databases
- Inserting and updating records
- Retrieving records
- Deleting records
- Explicit synchronization
- Manual compaction
- Displaying database statistics
- Reporting operation results and errors

#### Overwrite Protection

The interactive CLI shall require explicit confirmation before
overwriting an existing key unless an explicit override is supplied.

- Inserting a new key shall not require confirmation.
- Declining confirmation shall leave the database unchanged by
  the requested operation.
- Empty confirmation input shall default to cancellation.
- End-of-input shall cancel a pending confirmation.
- Invalid confirmation input shall request another response.
- An explicit `--force` option shall permit overwriting without
  confirmation.
- Non-interactive CLI usage shall reject unconfirmed overwrites
  unless an explicit override is supplied.

When concurrent modifications are possible, the CLI shall use
optimistic concurrency control to prevent unintended overwrites.

- Detect changes to the target record between inspection and update.
- Atomically validate the expected record version and apply the
  requested update.
- Request renewed confirmation when a conflicting update is detected.
- Avoid holding database locks while waiting for user input.
- Ensure that an initially absent key cannot be overwritten without
  confirmation if another operation inserts it first.

Overwrite confirmation is a CLI responsibility. The underlying
storage engine shall remain independent of interactive user input.

### 5.10 Write Failure Semantics

CrashKV shall distinguish between rejected operations and operations
whose persistence outcome is uncertain.

- Operations rejected during input validation shall not modify the
  database.
- Storage and synchronization failures shall be reported explicitly.
- A failed write shall not automatically be assumed to have had no
  effect on persistent storage.
- When the persistence outcome of an operation cannot be determined,
  the database shall communicate that uncertainty to the caller.
- Recovery shall never expose partially written records as valid
  database entries.
- The database shall prevent further mutations when a storage failure
  leaves its internal consistency uncertain, until safe operation
  can be re-established.

Detailed failure handling and recovery behavior shall be defined in
the failure model and recovery guarantees.



## 6. Data Model

CrashKV shall represent keys and values as opaque sequences of bytes.
The storage engine shall preserve the exact byte representation
provided by the caller without interpreting application-level data
types or character encodings.

### 6.1 Keys

- Keys shall contain at least one byte.
- Keys shall not exceed 4 KiB (4,096 bytes).
- Keys may contain arbitrary byte sequences, including embedded
  null characters.
- Key equality shall be determined by exact byte-wise comparison.
- Key comparisons shall be case-sensitive.
- The database shall not perform character encoding validation,
  case conversion, or Unicode normalization.

### 6.2 Values

- Values may contain arbitrary byte sequences, including embedded
  null characters.
- Empty values shall be supported.
- Values shall not exceed 16 MiB (16,777,216 bytes).
- Empty values shall remain distinguishable from missing keys
  and deletion records.
- The database shall preserve stored values without application-level
  serialization or transformation.

### 6.3 Data Representation

All key lengths, value lengths, record lengths, and storage offsets
shall be expressed in bytes.

The storage engine shall:

- Use explicit lengths when processing binary data.
- Preserve embedded null characters during storage and retrieval.
- Avoid relying on null-terminated string semantics.
- Treat application-level serialization and deserialization as
  caller responsibilities.
- Define a consistent binary representation for persistent record
  metadata independently of application data.

### 6.4 Memory Ownership

- Input keys and values shall remain owned by the caller unless
  ownership is explicitly transferred.
- Callers shall keep input buffers valid for the duration required
  by the operation.
- The database shall own any data it retains beyond the guaranteed
  lifetime of caller-provided buffers.
- The in-memory index shall own its stored keys.
- Successfully retrieved values shall have independent ownership
  and remain valid after subsequent database operations or closure.
- Non-owning views shall not outlive their underlying storage.

### 6.5 Size Constraints

| Property | Minimum | Maximum |
|---|---:|---:|
| Key size | 1 byte | 4 KiB |
| Value size | 0 bytes | 16 MiB |

Size limits shall be inclusive and independent of the character
encoding or application-level data type.

### 6.6 Input Validation and Memory Safety

- Validate key and value lengths before processing database operations.
- Reject invalid input with an `InvalidArgument` result.
- Leave the database unchanged when input validation fails.
- Validate persistent record lengths before allocating memory
  based on those lengths.
- Use checked arithmetic when calculating record sizes, buffer
  boundaries, and file offsets.
- Prevent integer overflow, out-of-bounds access, and memory
  allocation based on unvalidated persistent metadata.
- Distinguish malformed persistent records from invalid caller input
  and apply the documented corruption handling policy.
