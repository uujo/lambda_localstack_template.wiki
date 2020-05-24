### Install local DynamoDB: one time installation ([Other ways to install DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html))
 
 `docker pull amazon/dynamodb-local`

### Test lambda with local DynamoDB server

* start test

  `./start_local_dynamo_server_test.sh`

* Testing will be the same as [Lambda Dynamo Test](Lambda-Dynamo-Test#test-the-api-points) - except it uses a different port

  To check the table content
 
  `aws dynamodb scan --table-name TEST_TABLE --endpoint-url http://localhost:8000`

* stop test

  `./stop_local_dynamo_server_test.sh`
  