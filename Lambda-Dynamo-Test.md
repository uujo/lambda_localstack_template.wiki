## Lamda with dynamo, API gateway testing

**Provide GET, POST, PUT, DELETE REST API, which interacts with DynamoDB**

* To start the local test setup. (There are 2 ways to start the server)
 
   1. Non-interactive mode: running the localstack in a background
     
      `./start_local_dynamo_test.sh`

   2. Or you can choose an interactive mode

      > _-i_ option sets interactive mode on the localstack instead of running it in a background, if you want to monitor the localstack log use this option. Without this option, it automatically creates the sample data in S3 bucket.

        `./start_local_dynamo_test.sh -i`

           Then you start sam api manually in different shell
 
        `sam local start-api -t build/template.yaml --docker-network nci-aws-lambda-localstack-template_local_aws_network`

* Now everything is set, you can run the test below using curl commands (or Postman or any other tools)

* To update the source without rebuilding the code: (Rebuilding lambda takes time - compy every dependency in the build directory. We don't want to change quickly and test code, so the script provides the update option without rebuilding - It is just copying the source code to build directory) 

  `./start_local_dynamo_test.sh -u`
  
* To stop the local test and clean up docker

  `./stop_local_dynamo_test.sh`

### Test the API Points

* POST
 
  `curl -X POST 'http://localhost:3000/api/v1/testapi' -d '{"id": "123A", "test_data": "This is test", "test_number": 1}'  -H 'Accept: application/json, Content-Type: application/json'`
 
* GET
 
  `curl -X GET 'http://localhost:3000/api/v1/testapi/123A' -H 'Accept: application/json'`

* PUT
 
  `curl -X PUT 'http://localhost:3000/api/v1/testapi/123A' -d '{"test_data": "This is test update"}' -H 'Accept: application/json, Content-Type: application/json'`

* DEDETE
 
  `curl -X DELETE 'http://localhost:3000/api/v1/testapi/123A' -H 'Accept: application/json'`

* To check dynamo table items
 
  `aws dynamodb scan --table-name TEST_TABLE --endpoint-url http://localhost:4566`
  
* To stop the local test and clean up docker

  `./stop_local_dynamo_test.sh`
  
  Alternatively (This will delete all the docker container, not just for this test)
  
  `docker system prune`
 