Patrick Wendell recently [tweeted](https://twitter.com/pwendell/status/580242656082546688) about a [post](http://metabroadcast.com/blog/stop-your-spark-streaming-application-gracefully) outlining how to *gracefully stop a Spark Streaming application* in Scala. I wanted to point to a Java example included here: 
```
        // for graceful shutdown of the application ...
        Runtime.getRuntime().addShutdownHook(new Thread() {
            @Override
            public void run() {
                System.out.println("Shutting down streaming app...");
                context.stop(true, true);
                System.out.println("Shutdown of streaming app complete.");
            }
        });
```
source: [Consumer.java](https://github.com/lenards/spark-cstar-canaries/blob/master/src/main/java/net/lenards/Consumer.java#L99-L107)

Thanks to [Max Tomassi](https://twitter.com/Max_Tomassi) for the post. 
