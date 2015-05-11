# Prerequisites
1. Follow [`Step 1: Create a Stream`](http://docs.aws.amazon.com/kinesis/latest/dev/learning-kinesis-module-one-create-stream.html)
2. Follow [`Step 2: Create IAM Policy & User`](http://docs.aws.amazon.com/kinesis/latest/dev/learning-kinesis-module-one-iam.html)

# Resources
- arn:aws:kinesis:us-west-2:account-id:stream/StockTradeStream
- arn:aws:dynamodb:us-west-2:account-id:table/StockTradesProcessor

Replace `account-id` with your AWS Account ID. 

# Verify Build
```
$ mvn clean package
```

# Start Producer
```
$ mvn clean package org.codehaus.mojo:exec-maven-plugin:1.2.1:java -Dexec.mainClass="net.lenards.Producer" -Dexec.args="StockTradeStream us-west-2"
```

# Attempt to submit Consumer
```
$ dse spark-submit --class net.lenards.Consumer target/uber-spark-cstar-canaries-0.0.1-SNAPSHOT.jar StockTradesProcessor StockTradeStream kinesis.us-west-2.amazonaws.com us-west-2 
```

