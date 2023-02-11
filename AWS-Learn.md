# Resources

Basic train video: [AWS Certified Cloud Practitioner Training 2020 - Full Course](https://www.youtube.com/watch?v=3hLmDS179YE)

AWS Python API: [Quickstart - Boto3 Docs 1.21.42 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html)

# Mini-Project: Teacher & Student CRUD Model

## AWS Service List

- DynamoDB
- Lambda
- SQS
- API Gateway

## Requirement

### Basic

1. Teacher & Student schema and CRUD
    
    Consider teacher and student key-value schema in DynamoDB, master key should be unique id
    
    Use Postman like http client to test API call by API Gateway
    
2. Pair Student with Teacher
    
    Add student id to teacher’s student list, use SQS to invoke teacher update API by student side API
    

### One more thing...

1. Try to use AWS CDK to define Lambda, SQS queue, API Gateway and DynamoDB
2. Use GitHub action to automatically deploy code change to AWS console

Note:

- [REST API](https://restfulapi.net/)
- Use your own AWS account: [AWS Free Tier](https://aws.amazon.com/free/) 
- If you meet any blocker during your implementation, post your question on `awslearn`

## Submission

> Paste your GitHub repo here

Wang: [https://github.com/jackwang1219/hello-cdk](https://github.com/jackwang1219/hello-cdk)

Yang: [https://github.com/BlackFeetMouse/tls-project-demo](https://github.com/BlackFeetMouse/tls-project-demo)