# Prerequisites
1. Follow [`Step 1: Create a Stream`](http://docs.aws.amazon.com/kinesis/latest/dev/learning-kinesis-module-one-create-stream.html)
2. Follow [`Step 2: Create IAM Policy & User`](http://docs.aws.amazon.com/kinesis/latest/dev/learning-kinesis-module-one-iam.html)
3. Ensure you've created [`credentials`](AWS Credentials) correctly.

You'll need the **Resources** listed below. The AWS reference will help determine your `account-id`.

# Resources
- arn:aws:kinesis:us-west-2:account-id:stream/StockTradeStream
- arn:aws:dynamodb:us-west-2:account-id:table/StockTradesProcessor

Replace `account-id` with your AWS Account ID. 

Replace `us-west-2` with your AWS Region (if that gives you better latency).