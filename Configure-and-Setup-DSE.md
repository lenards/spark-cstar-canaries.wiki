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
