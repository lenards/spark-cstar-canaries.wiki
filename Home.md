[[Prerequisites and Resources]]

# Verify Build
```
$ mvn clean package
```

# Start Producer
```
$ mvn clean package org.codehaus.mojo:exec-maven-plugin:1.2.1:java \
-Dexec.mainClass="net.lenards.Producer" \
-Dexec.args="StockTradeStream us-west-2"
```

# Attempt to submit Consumer
```
$ dse spark-submit --class net.lenards.Consumer \
target/uber-spark-cstar-canaries-0.0.1-SNAPSHOT.jar \
StockTradesProcessor StockTradeStream \
kinesis.us-west-2.amazonaws.com us-west-2 
```

