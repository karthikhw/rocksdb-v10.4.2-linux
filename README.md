# rocksdb-v10.4.2-linux

I couldn’t find any prebuilt RocksDB binaries available for immediate use. In our case, Ozone uses RocksDB as the primary metastore, so we can leverage it quickly if we need modifications to the core database metadata. However, Ozone only provides a wrapper for reading RocksDB metadata, not for editing it. This is just a complete build of RocksDB, with no code changes.
