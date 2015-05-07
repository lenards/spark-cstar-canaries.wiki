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

## Where I am Stuck

Stacktrace...
```
[file:/Users/andrewlenards/devel/0/spark-cstar-canaries/target/uber-spark-cstar-canaries-0.0.1-SNAPSHOT.jar]
[StockTradesProcessor, StockTradeStream, kinesis.us-west-2.amazonaws.com, us-west-2]
15/04/18 10:31:03 ERROR ReceiverSupervisorImpl: Error stopping receiver 0net.lenards.kinesis.types.JKinesisReceiver.onStop(JKinesisReceiver.java:116)
org.apache.spark.streaming.receiver.ReceiverSupervisor.stopReceiver(ReceiverSupervisor.scala:136)
org.apache.spark.streaming.receiver.ReceiverSupervisor.stop(ReceiverSupervisor.scala:112)
org.apache.spark.streaming.receiver.ReceiverSupervisor.startReceiver(ReceiverSupervisor.scala:127)
org.apache.spark.streaming.receiver.ReceiverSupervisor.start(ReceiverSupervisor.scala:106)
org.apache.spark.streaming.scheduler.ReceiverTracker$ReceiverLauncher$$anonfun$9.apply(ReceiverTracker.scala:264)
org.apache.spark.streaming.scheduler.ReceiverTracker$ReceiverLauncher$$anonfun$9.apply(ReceiverTracker.scala:257)
org.apache.spark.SparkContext$$anonfun$runJob$4.apply(SparkContext.scala:1121)
org.apache.spark.SparkContext$$anonfun$runJob$4.apply(SparkContext.scala:1121)
org.apache.spark.scheduler.ResultTask.runTask(ResultTask.scala:62)
org.apache.spark.scheduler.Task.run(Task.scala:54)
org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:177)
java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
java.lang.Thread.run(Thread.java:745)

15/04/18 10:31:03 ERROR ReceiverSupervisorImpl: Stopped executor with error: java.lang.NoSuchMethodError: org.apache.http.params.HttpConnectionParams.setSoKeepalive(Lorg/apache/http/params/HttpParams;Z)V
15/04/18 10:31:03 ERROR Executor: Exception in task 0.0 in stage 0.0 (TID 0)
java.lang.NoSuchMethodError: org.apache.http.params.HttpConnectionParams.setSoKeepalive(Lorg/apache/http/params/HttpParams;Z)V
	at com.amazonaws.http.HttpClientFactory.createHttpClient(HttpClientFactory.java:95)
	at com.amazonaws.http.AmazonHttpClient.<init>(AmazonHttpClient.java:193)
	at com.amazonaws.AmazonWebServiceClient.<init>(AmazonWebServiceClient.java:120)
	at com.amazonaws.services.kinesis.AmazonKinesisClient.<init>(AmazonKinesisClient.java:198)
	at com.amazonaws.services.kinesis.AmazonKinesisClient.<init>(AmazonKinesisClient.java:175)
	at com.amazonaws.services.kinesis.clientlibrary.lib.worker.Worker.<init>(Worker.java:106)
	at com.amazonaws.services.kinesis.clientlibrary.lib.worker.Worker.<init>(Worker.java:92)
	at net.lenards.kinesis.types.JKinesisReceiver.onStart(JKinesisReceiver.java:104)
	at org.apache.spark.streaming.receiver.ReceiverSupervisor.startReceiver(ReceiverSupervisor.scala:121)
	at org.apache.spark.streaming.receiver.ReceiverSupervisor.start(ReceiverSupervisor.scala:106)
	at org.apache.spark.streaming.scheduler.ReceiverTracker$ReceiverLauncher$$anonfun$9.apply(ReceiverTracker.scala:264)
	at org.apache.spark.streaming.scheduler.ReceiverTracker$ReceiverLauncher$$anonfun$9.apply(ReceiverTracker.scala:257)
	at org.apache.spark.SparkContext$$anonfun$runJob$4.apply(SparkContext.scala:1121)
	at org.apache.spark.SparkContext$$anonfun$runJob$4.apply(SparkContext.scala:1121)
	at org.apache.spark.scheduler.ResultTask.runTask(ResultTask.scala:62)
	at org.apache.spark.scheduler.Task.run(Task.scala:54)
	at org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:177)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)
```
