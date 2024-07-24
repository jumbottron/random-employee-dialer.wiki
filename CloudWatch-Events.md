# CloudWatch Events

This page describes how to set up CloudWatch Events to trigger the Lambda functions for the Random Employee Dialer project.

## 1. Create a New Rule

- Log in to the AWS Management Console.
- Navigate to the CloudWatch service.
- Click on "Rules" under the "Events" section.
- Click "Create rule."

## 2. Configure the Event Source

- **For Scheduled Events:**
  - Choose "Event Source" as "Schedule."
  - Enter a cron expression or rate expression to define how often the rule should trigger (e.g., `rate(1 hour)` for triggering every hour).

- **For Custom Events:**
  - Choose "Event Source" as "Event Pattern."
  - Configure the pattern based on the events you want to match (e.g., CloudWatch metrics, logs, or other AWS service events).

## 3. Add Targets

- Click "Add target."
- Select "Lambda function" from the list of target types.
- Choose the Lambda function you want to trigger (e.g., `get_random_employee`).

## 4. Configure Permissions

- Ensure that your Lambda function has the necessary permissions to be invoked by CloudWatch Events:
  - Go to the AWS Lambda console.
  - Select the Lambda function.
  - In the "Configuration" tab, go to "Permissions."
  - Add a policy that allows CloudWatch Events to invoke the Lambda function.

## 5. Review and Create

- Review the rule configuration.
- Click "Create rule" to finalize and activate the rule.

For further details, refer to the [AWS CloudWatch Events Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/WhatIsCloudWatchEvents.html).
