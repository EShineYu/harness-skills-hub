---
name: apache-arrow-columnar-data-engineering
description: Use when designing, reviewing, or debugging Apache Arrow columnar data, schemas, IPC/streaming, Parquet interoperability, compute kernels, or cross-language data exchange.
---

# Apache Arrow Columnar Data Engineering

1. Define the schema, nullability, metadata, ordering, ownership, batch sizes, and producer/consumer languages before changing an Arrow interface.
2. Keep Arrow arrays, record batches, tables, IPC streams/files, and Parquet conversions explicit; verify logical types, timestamps, dictionaries, and nested data at boundaries.
3. Track buffer ownership, memory pools, zero-copy assumptions, slicing, lifetimes, and release behavior across language bindings and asynchronous pipelines.
4. Benchmark representative batches for throughput, peak memory, serialization, and conversion cost; test empty, null-heavy, large, nested, and incompatible inputs.
5. Version schemas and compatibility rules, inspect metadata and row counts after writes, and document recovery for partial or corrupt artifacts.

Do not assume equal schemas are interchangeable across languages, treat zero-copy as universal, or discard validation because a Parquet file opened successfully.
