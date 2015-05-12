For this example to work, you'll need a `credentials` in the right format. 

The permissions on my local version look like this: 
```
$ pwd 
/Users/lenards/.aws
$ ls -lh
total 8
-rw-------@ 1 lenards  staff   117B Apr 10 22:51 credentials
```

So, we have a our file located ``~/.aws/credentials``. 

There are several ways to set up your credentials. I opt for the first one stated [here](http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-setup.html) under the "Set Up your AWS Credentials for Use with the SDK for Java" *(note the format of the downloaded file from `Step 2` is not is in this format)*.

```
[default]
aws_access_key_id = <your_access_key_id>
aws_secret_access_key = <your_secret_access_key>
```
Substitute your own AWS credentials values for the values `<your_access_key_id>` and `<your_secret_access_key>`.

