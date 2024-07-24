# API Gateway Setup

This page describes how to set up API Gateway for the Random Employee Dialer project.

## 1. Create a New API

- Log in to the AWS Management Console.
- Navigate to the API Gateway service.
- Click "Create API."
- Choose "HTTP API" for a simple and cost-effective solution or "REST API" for more control.

## 2. Create Resources and Methods

- In the API Gateway console, go to the "Resources" section.
- Click "Create Resource" to add a new resource path (e.g., `/call`).
- With the new resource selected, click "Create Method."
- Choose "POST" or another HTTP method as needed.
- Set the Integration type to "Lambda Function" and choose the Lambda function that you want to trigger (e.g., `initiate_call`).

## 3. Deploy the API

- In the API Gateway console, go to the "Stages" section.
- Click "Create Stage" and enter a stage name (e.g., `prod`).
- Click "Deploy" to publish your API.

## 4. Update Lambda Function Permissions

Ensure that your Lambda function has the necessary permissions to be invoked by API Gateway:

- Go to the AWS Lambda console.
- Select the Lambda function.
- In the "Configuration" tab, go to "Permissions."
- Add a policy that allows API Gateway to invoke the Lambda function.

For further details, refer to the [AWS API Gateway Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html).
