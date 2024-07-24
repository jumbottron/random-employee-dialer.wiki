# Handling Button Presses

This page describes how to handle button presses during outbound calls using Amazon Connect and AWS Lambda.

## 1. Configure Amazon Connect Contact Flow

- **Navigate to Amazon Connect Console:**
  - Log in to the AWS Management Console.
  - Go to the Amazon Connect service.

- **Edit Contact Flow:**
  - Select the Amazon Connect instance you're using.
  - Go to the "Contact flows" section and select the contact flow you want to modify.

- **Add a "Get customer input" Block:**
  - Drag and drop the "Get customer input" block into your contact flow.
  - Configure the block to listen for specific button presses (e.g., 1 for "Task 1", 2 for "Task 2").
  - Define the timeout period for receiving input.

- **Add a "Check contact attributes" Block:**
  - Use this block to route the call based on the button press input.
  - Set conditions based on the values received from the "Get customer input" block.

- **Add End Blocks:**
  - Ensure that the contact flow ends properly after processing the input.

## 2. Set Up Lambda Function for Handling Input

- **Navigate to AWS Lambda Console:**
  - Log in to the AWS Management Console.
  - Go to the AWS Lambda service.

- **Update Lambda Function:**
  - Select the Lambda function that processes call inputs (e.g., `handle_button_press`).
  - Update the function code to handle different button inputs.

  Example Lambda function code:

  ```python
  import json

  def lambda_handler(event, context):
      button_press = event['Details']['ContactData']['Attributes']['button_press']
      
      if button_press == '1':
          # Handle option 1
          response_message = 'You selected Task 1.'
      elif button_press == '2':
          # Handle option 2
          response_message = 'You selected Task 2.'
      else:
          # Handle invalid input
          response_message = 'Invalid selection.'

      return {
          'statusCode': 200,
          'body': json.dumps({'message': response_message})
      }
## 3. Test the Button Press Handling
Simulate Calls:

Use Amazon Connect to place test calls and simulate button presses.
Verify that the Lambda function processes the inputs correctly and provides the expected responses.
Monitor Logs:

Go to the CloudWatch Logs associated with the Lambda function.
Check the logs to ensure that the button press events are processed and logged correctly.
## 4. Troubleshooting
Check Amazon Connect Logs:

Ensure that the contact flow is configured correctly.
Verify that the "Get customer input" block is properly set up to capture input.
Check Lambda Function Logs:

Review CloudWatch Logs for any errors or issues with the Lambda function.
Further Details:

[Amazon Connect Contact Flows Documentation](https://docs.aws.amazon.com/connect/latest/adminguide/contact-flows.html)
[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)