# IAM Roles and Policies

This page describes how to set up IAM roles and policies for the Random Employee Dialer project to ensure that the necessary AWS services have the required permissions.

## 1. Create IAM Role for Lambda Functions

- Log in to the AWS Management Console.
- Navigate to the IAM (Identity and Access Management) service.
- Click on "Roles" in the left-hand menu.
- Click "Create role."
- Select "AWS service" as the type of trusted entity and choose "Lambda" as the service that will use this role.
- Click "Next: Permissions."

## 2. Attach Policies to the Role

- Attach the following policies to the role:
  - **AWSLambdaBasicExecutionRole**: Provides basic permissions for Lambda execution, including logging to CloudWatch.
  - **AmazonDynamoDBReadOnlyAccess**: Provides read-only access to DynamoDB tables.
  - **AmazonConnectFullAccess**: Provides full access to Amazon Connect (if you need additional permissions, create a custom policy).

- Click "Next: Tags" (optional) to add tags to the role, then click "Next: Review."
- Enter a role name (e.g., `LambdaExecutionRole`), and click "Create role."

## 3. Attach Role to Lambda Functions

- Navigate to the AWS Lambda console.
- Select the Lambda function (e.g., `get_random_employee` or `initiate_call`).
- In the "Configuration" tab, go to "Permissions."
- Click "Edit" under "Execution role."
- Choose "Use an existing role" and select the role you created (e.g., `LambdaExecutionRole`).
- Click "Save."

## 4. Create IAM Role for CloudWatch Events

- Repeat the steps to create an IAM role for CloudWatch Events:
  - Log in to IAM.
  - Create a new role with "CloudWatch Events" as the trusted entity.
  - Attach the policy `AWSLambdaRole` or a custom policy allowing CloudWatch Events to invoke Lambda functions.
  - Save the role.

## 5. Attach Role to CloudWatch Events

- When creating or editing a CloudWatch Events rule, choose the role you created under "Permissions."

For further details, refer to the [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html).
