A "canary" is just a simple job that help test, exercise, or verify the configuration of a system (it's a sort of integration test). 

Here, assuming we've done all the prerequisites, configuration, and a successful than you can move forward. 

# 1. Start Producer
```
$ mvn org.codehaus.mojo:exec-maven-plugin:1.2.1:java \
-Dexec.mainClass="net.lenards.Producer" \
-Dexec.args="StockTradeStream us-west-2"
```

Expect output like this: 
```
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building spark-cstar-canaries 0.0.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] >>> exec-maven-plugin:1.2.1:java (default-cli) > validate @ spark-cstar-canaries >>>
[INFO] 
[INFO] <<< exec-maven-plugin:1.2.1:java (default-cli) < validate @ spark-cstar-canaries <<<
[INFO] 
[INFO] --- exec-maven-plugin:1.2.1:java (default-cli) @ spark-cstar-canaries ---
Stream StockTradeStream is ACTIVE!
Let's start putting records!
{ShardId: shardId-000000000000,SequenceNumber: 49550465832741512821141981757686563668417211911536377858}
{ShardId: shardId-000000000000,SequenceNumber: 49550465832741512821141981757687772594236826678150037506}
{ShardId: shardId-000000000000,SequenceNumber: 49550465832741512821141981757688981520056441444763697154}
{ShardId: shardId-000000000000,SequenceNumber: 49550465832741512821141981757690190445876056211377356802}
{ShardId: shardId-000000000000,SequenceNumber: 49550465832741512821141981757691399371695670977991016450}
...
```

# 2. Submit Consumer
```
$ dse spark-submit --class net.lenards.Consumer \
target/uber-spark-cstar-canaries-0.0.1-SNAPSHOT.jar \
StockTradesProcessor StockTradeStream \
kinesis.us-west-2.amazonaws.com us-west-2 
```

Expect output like this
