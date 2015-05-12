Currently, the Spark integration with DataStax Enterprise create a jar version conflict when adding the [Amazon Kinesis](http://docs.aws.amazon.com/kinesis/latest/dev/learning-kinesis-module-one.html) client. This wiki is a step-by-step guide to a workaround for this. 

1. [[Prerequisites and Resources]]
2. [[Clone and Build]]
3. [[Configure and Setup DSE]]
4. [Perform Workaround](Amazon Kinesis DSE Spark Workaround)
5. [[Run the Spark Kinesis Canary Job]]

## Packaging... 

Beyond this verification, this also serves as an example for packaging the jar using the *shaded* Maven plugin. The Spark Project mentioned that one approach to ensure no missing dependencies, [you can create an "uber jar"](http://databricks.gitbooks.io/databricks-spark-knowledge-base/content/troubleshooting/missing_dependencies_in_jar_files.html) (a jar that contains all its' dependencies). 

The Maven plugin, ``maven-shade-plugin``, will create this artifact for submission. Spark Project offers [one example](http://databricks.gitbooks.io/databricks-spark-knowledge-base/content/troubleshooting/missing_dependencies_in_jar_files.html). This repository offers a second example in the [POM](https://github.com/lenards/spark-cstar-canaries/blob/master/pom.xml#L63-L105). 