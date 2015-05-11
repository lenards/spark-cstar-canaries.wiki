
## Before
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