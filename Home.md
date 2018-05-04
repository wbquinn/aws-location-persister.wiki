Welcome to the aws-location-persister wiki!

## Simple functions and AWS Dynamo table(s) to store location data.

Basic setup is:

### AWS Dynamo DB:
- table created with name "DeviceLocation2"
  - can be overridden by env variable
- single primary key (no sort key, yet)
  - named deviceId (this is important)
- capacity changed to 1/1 read/write
  - to reduce charges
  - if in real use, would need to be sized appropriately
- all else default


### AWS IAM (AWS Identity and Access Management)
- create role
  - locPersistor
- attach policy
  - arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
  - probably should have multiple roles with appropriate restricted policies


### AWS Lambda
- create function
  - named "persistDeviceLocation"
- upload generated zip file from code
- specify Handler class
  - eu.quinns.qlocation.aws.LocationPersisterFunction
  - as the class implements the RequestHandler<?,?> interface, the method name (::handleRequest) need not be specified
- (optionally) specify the table name - DeviceLocation2 - as an environment variable
  - tableName : DeviceLocation2
- specify the execution role
  - Choose an existing role
  - "service-role/locPersistor" as defined in IAM above
  

### AWS API Gateway
- create a new API
  - API name "LocationPersistor"
  - endpoint type "Regional"
- Actions - Create Resource
  - Resource Name: "locationPersistor"
  - resource path defaults to the name, lowercase with spaces changed to -
  - Enable CORS checked for simpler integration, short-term
  - This creates an Options method to handle the CORS requests
- Actions - Create Method
  - Choose POST from the dropdown under options under "/locationpersistor" in the resources tree
    - and click ✔︎
  - Choose Integration Type = Lambda Function, choose your region
  - Enter the name of the Lambda function - "persistDeviceLocation"
  - confirm the permission grant
- Now test...
  - Select POST 
    - Method Execution diagram is shown
  - Click Test ⚡️
    - paste test data into Request body
      - can reuse that from the Lambda testing
      - e.g. 
`
{
  "deviceId": "deviceId4",
  "latitude": "52.5",
  "longitude": "5.5",
  "timestamp": "1525355199000"
}
`
- Actions - Deploy API
  - Deployment Stage - New Stage
  - Enter a stage name, and optionally description(s)
  - Click Deploy
  - An Invoke URL is shown

### External Test
- Using Postman or similar
  - create new POST request
    - URL is the Invoke URL from above, with "/locationpersistor" concatenated to the end
    - Request Body is some test data, as in the API & Lambda tests
  - Invoke...

  
