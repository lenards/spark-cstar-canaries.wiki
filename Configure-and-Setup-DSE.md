# Install

Follow the installation instructions for DataStax Enterprise. 

[Installing DSE 4.6.*](http://docs.datastax.com/en/datastax_enterprise/4.6/datastax_enterprise/install/installTARdse.html)

# Configure/Setup

This application has an expected schema for Spark Streaming / Kinesis canary (which is `canary.eventrecord`).
 
If you're added the binaries from DSE to your `$PATH`, you can simply create schema & load data like so:
```
$ cqlsh < scripts/schema/canary_schema.cql 
$ cqlsh < scripts/schema/canary_data.cql 
```

If you want to verify this action, use `cqlsh`: 
```
cqlsh:canary> DESC KEYSPACES; 

canary_ks      dse_security  dse_system   cfs   system_traces
HiveMetaStore  system        cfs_archive  test  canary       

cqlsh:canary> DESC KEYSPACE canary; 

CREATE KEYSPACE canary WITH replication = {
  'class': 'SimpleStrategy',
  'replication_factor': '1'
};

USE canary;

CREATE TABLE eventrecord (
  key text,
  cmpkey text,
  ts timestamp,
  event text,
  num int,
  PRIMARY KEY ((key, cmpkey), ts)
) WITH CLUSTERING ORDER BY (ts DESC) AND
  bloom_filter_fp_chance=0.010000 AND
  caching='KEYS_ONLY' AND
  comment='' AND
  dclocal_read_repair_chance=0.100000 AND
  gc_grace_seconds=864000 AND
  index_interval=128 AND
  read_repair_chance=0.000000 AND
  replicate_on_write='true' AND
  populate_io_cache_on_flush='false' AND
  default_time_to_live=0 AND
  speculative_retry='99.0PERCENTILE' AND
  memtable_flush_period_in_ms=0 AND
  compaction={'class': 'SizeTieredCompactionStrategy'} AND
  compression={'sstable_compression': 'LZ4Compressor'};
```