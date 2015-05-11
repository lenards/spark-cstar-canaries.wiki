Unfortunately, the Amazon Kinesis Client has a dependency on newer versions of the Apache Common jar files "httpclient" and "httpcore". This means that Spark Streaming jobs submitted to the DataStax Enterprise integrate of Spark may exhibit issues with resolving these dependencies. 

The current workaround for this (as of DSE 4.6.5, 2015-05-11) is to remove those dependencies from the ``resources`` directory. 

## Before

The resources found in DataStax Enterprise 4.6.5 are shown below:
```
<DSE-INSTALL>:resources$ find . -name '*http*' 
./cassandra/lib/httpclient-4.2.5.jar
./cassandra/lib/httpcore-4.2.4.jar
./hadoop/lib/commons-httpclient-3.0.1.jar
./hive/lib/commons-httpclient-3.1.jar
./hive/lib/httpclient-4.2.5.jar
./hive/lib/httpcore-4.2.4.jar
./mahout/lib/commons-httpclient-3.0.1.jar
./pig/lib/commons-httpclient-3.1.jar
./shark/lib/commons-httpclient-3.1.jar
./shark/lib/httpclient-4.3.1.jar
./shark/lib/httpcore-4.3.1.jar
./spark/lib/commons-httpclient-3.1.jar
./spark/lib/httpclient-4.1.2.jar
./spark/lib/httpcore-4.1.3.jar
./spark/lib/jetty-http-8.1.14.v20131031.jar
```

##Action
You only need to remove 2 jar files: 
```
rm ./spark/lib/httpclient-4.1.2.jar
rm ./spark/lib/httpcore-4.1.3.jar
```

##After
```
<DSE-INSTALL>:resources$ find . -name '*http*' 
./cassandra/lib/httpclient-4.2.5.jar
./cassandra/lib/httpcore-4.2.4.jar
./hadoop/lib/commons-httpclient-3.0.1.jar
./hive/lib/commons-httpclient-3.1.jar
./hive/lib/httpclient-4.2.5.jar
./hive/lib/httpcore-4.2.4.jar
./mahout/lib/commons-httpclient-3.0.1.jar
./pig/lib/commons-httpclient-3.1.jar
./shark/lib/commons-httpclient-3.1.jar
./shark/lib/httpclient-4.3.1.jar
./shark/lib/httpcore-4.3.1.jar
./spark/lib/commons-httpclient-3.1.jar
./spark/lib/jetty-http-8.1.14.v20131031.jar
```

The other dependencies can be left alone. 