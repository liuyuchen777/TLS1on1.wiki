<aside>
💡 Full AWS Serverless Web Application:
Only use serverless service

</aside>

# Summary

我们曾经探讨过云原生部署前后端，并且全部用serverless PaaS来构建，后来由于member对于serverless太陌生了，还是采取传统的web开发模型。

# Reference

## Feasibility

A web application need authentication, data persistent, frontend host, backend API call which can be built by all AWS serverless application.

## AWS Serverless Service

- [Serverless Computing - Amazon Web Services](https://aws.amazon.com/serverless/)

## Example & Workshop

### Amplify + Cognito + (API Gateway + Lambda + DynamoDB)

[Getting Started with AWS | Build a Serverless Web Application with AWS Lambda, Amazon API Gateway, AWS Amplify, Amazon DynamoDB, and Amazon Cognito](https://aws.amazon.com/getting-started/hands-on/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/)

Seems suitable for our needs, from FrontEnd, authentication to RESTful BackEnd is all serverless

### Serverless Web App for a Theme Park

[Build a Serverless Web App for a Theme Park: Episode 1 - AWS Virtual Workshop](https://www.youtube.com/watch?v=GhZpSYQ6F9M)

Use AWS SAM as backend application model

### AWS SAM

serverless application model

[AWS Serverless Application Model - Amazon Web Services](https://aws.amazon.com/serverless/sam/)