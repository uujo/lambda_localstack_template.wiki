## Lamda with dynamo, s3, sqs testing

**Lambda will be triggered when sqs event (contains the path to S3) is fired by `sam command`. It will get data from S3 and put the data in DynamoDB** 

* To start local test setup

  `./start_local_test_template.sh`   
  
  _-i_ option sets interactive mode on localstack instead of running it background, if you want to monitor localstack log use this option. Without this option, it automatically create the sample data in S3 bucket.


* To update the source code to sam without rebuilding - useful for development quick test

  `./start_local_test_template.sh -u`   

* To check dynamo table items
 `aws dynamodb scan --table-name TEST_TABLE --endpoint-url http://localhost:4566`


* To check the table, sqs and bucket are created (**Use this setting only if you use _-i_ option, without _-i_, these steps runs automatically**)
  
  `aws dynamodb list-tables --endpoint-url http://localhost:4566`
  
  `aws sqs list-queues --endpoint-url=http://localhost:4566`
  
  `aws s3api list-buckets --endpoint-url=http://localhost:4566`
  
## To test lambdas
  
  * put data in S3
  
    `aws s3api put-object --endpoint-url=http://localhost:4566  --bucket test-bucket --key test_path/data.json --body tests/data/s3_test_data.json`

  * To check S3 object is created

    `aws s3api list-objects --bucket=test-bucket --endpoint-url=http://localhost:4566` 

  * invoke SQS event
  
    `sam local invoke LambdaTemplateTest -t build/template.yaml --docker-network s3-sqs-dynamo-config_local_aws_network -e tests/data/sqs_test_event.json`

  * To check whether table has an entry inserted.

    `aws dynamodb scan --table-name TEST_TABLE --endpoint-url http://localhost:4566`
  
  * To check sqs messge is queued (This will be empty if the test is successful since lambda would receive the message and create the data in dynamo table)
  
    `aws sqs receive-message --queue-url http://localhost:4566/queue/TEST_QUEUE --endpoint-url=http://localhost:4576 --max-number-of-messages=10`
  
  
* To stop the local test and clean up docker

  `./stop_local_test_template.sh`
  
  Alternatively (This will delete all the docker container, not just for this test)
  
  `docker system prune`
