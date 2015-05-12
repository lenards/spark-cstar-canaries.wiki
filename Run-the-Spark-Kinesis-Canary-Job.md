*A "canary" is just a simple job that help test, exercise, or verify the configuration of a system (it's a sort of integration test).*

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

Expect output like this:
```
...
Command Line Arguments: [StockTradesProcessor, StockTradeStream, kinesis.us-west-2.amazonaws.com, us-west-2]
Start Spark Stream Processing...
15/05/12 10:34:01 WARN Worker: Received configuration for both region name as us-west-2, and Amazon Kinesis endpoint as kinesis.us-west-2.amazonaws.com. Amazon Kinesis endpoint will overwrite region name.
-------------------------------------------
Time: 1431452050000 ms
-------------------------------------------

-------------------------------------------
Time: 1431452060000 ms
-------------------------------------------

-------------------------------------------
Time: 1431452070000 ms
-------------------------------------------

-------------------------------------------
Time: 1431452080000 ms
-------------------------------------------
EventRecord(test, 650, 1431450583000, bar, 0)
EventRecord(test, 650, 1431450584000, bar, 7)
EventRecord(test, 650, 1431450586000, foo, 5)
EventRecord(test, 650, 1431451222000, qux, 9)
EventRecord(test, 650, 1431451223000, qux, 2)
EventRecord(test, 650, 1431451225000, baz, 7)
EventRecord(test, 650, 1431451226000, bar, 0)
EventRecord(test, 650, 1431451229000, bar, 4)
EventRecord(test, 650, 1431451230000, baz, 1)
EventRecord(test, 650, 1431451992000, qux, 6)
...
```

# 3. Verify Consumption 

Each of these `EventRecord` instances will be written into Cassandra. 

We can verify that it was written using ``cqlsh``:
```
cqlsh:canary> select * from eventrecord where key = 'test' and cmpkey = '650';

 key  | cmpkey | ts                       | event | num
------+--------+--------------------------+-------+-----
 test |    650 | 2015-05-12 10:34:55-0700 |   baz |   5
 test |    650 | 2015-05-12 10:34:53-0700 |   qux |   7
 test |    650 | 2015-05-12 10:34:52-0700 |   foo |   5
 test |    650 | 2015-05-12 10:34:50-0700 |   qux |   4
 test |    650 | 2015-05-12 10:34:49-0700 |   baz |   1
 test |    650 | 2015-05-12 10:34:48-0700 |   foo |   6
 test |    650 | 2015-05-12 10:34:46-0700 |   qux |   8
 test |    650 | 2015-05-12 10:34:45-0700 |   foo |   3
 test |    650 | 2015-05-12 10:34:43-0700 |   bar |   5
 test |    650 | 2015-05-12 10:34:42-0700 |   bar |   1
 test |    650 | 2015-05-12 10:34:41-0700 |   foo |   2
 test |    650 | 2015-05-12 10:34:40-0700 |   bar |   3
 test |    650 | 2015-05-12 10:34:38-0700 |   foo |   0
...
```
