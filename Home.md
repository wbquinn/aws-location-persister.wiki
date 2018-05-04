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
  
