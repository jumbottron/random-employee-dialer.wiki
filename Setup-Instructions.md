##  == Setup Instructions ==

Follow these steps to set up the Random Employee Dialer project.

##  === Prerequisites ===

* AWS Account
* GitHub Account

##  === Steps ===

# Clone the repository:

`git clone https://github.com/jumbottron/random-employee-dialer.git
cd random-employee-dialer`

# Create DynamoDB Table

To set up your DynamoDB table, follow these steps:

1. **Navigate to the DynamoDB Console**:
   - Log in to the [AWS Management Console](https://aws.amazon.com/console/).
   - Go to the DynamoDB service.

2. **Create a New Table**:
   - Click on the "Create table" button.

3. **Configure Table Settings**:
   - **Table Name**: Enter `Employees` as the table name.
   - **Primary Key**: Set the primary key for the table.
     - **Partition Key (Hash Key)**: 
       - **Attribute Name**: `EmployeeID`
       - **Attribute Type**: `String`
   - Optionally, you can configure additional settings such as read/write capacity, encryption, and secondary indexes based on your requirements.

4. **Review and Create Table**:
   - Review the configuration settings to ensure they are correct.
   - Click on the "Create table" button to finalize and create the table.

5. **Verify Table Creation**:
   - After the table is created, you should see `Employees` listed in your DynamoDB tables.
   - You can now start adding items to the table or use it in your Lambda functions.

### Additional Notes

- **Provisioned Throughput**: By default, DynamoDB tables are created with provisioned throughput settings. You can adjust read and write capacity units as needed.
- **Indexes**: If your application requires querying the table on attributes other than the primary key, consider creating Global Secondary Indexes (GSIs).
- **Encryption**: DynamoDB supports encryption at rest using AWS Key Management Service (KMS). Ensure that the encryption settings meet your security requirements.


# Deploy Lambda Functions

To deploy your Lambda functions, follow these steps:

1. **Navigate to the AWS Lambda Console**:
   - Log in to the [AWS Management Console](https://aws.amazon.com/console/).
   - Go to the AWS Lambda service.

2. **Create or Update Lambda Functions**:
   - **For `get_random_employee.py`**:
     1. Click on "Create function" to create a new Lambda function, or select an existing function if updating.
     2. **Function Name**: Enter a name, such as `get_random_employee`.
     3. **Runtime**: Choose the appropriate runtime, e.g., Python 3.x.
     4. **Role**: Select an existing role with necessary permissions or create a new role with basic Lambda execution permissions.
     5. **Function Code**:
        - You can upload a .zip file or copy the code directly into the inline editor.
        - Ensure the code includes logic to fetch a random employee from DynamoDB.
     6. **Handler**: Set the handler to `get_random_employee.lambda_handler` if using inline code or appropriate for your deployment method.
     7. Click "Deploy" to save the function.

   - **For `initiate_call.py`**:
     1. Click on "Create function" to create a new Lambda function, or select an existing function if updating.
     2. **Function Name**: Enter a name, such as `initiate_call`.
     3. **Runtime**: Choose the appropriate runtime, e.g., Python 3.x.
     4. **Role**: Select an existing role with necessary permissions or create a new role with Lambda execution and Amazon Connect permissions.
     5. **Function Code**:
        - You can upload a .zip file or copy the code directly into the inline editor.
        - Ensure the code includes logic to initiate a call using Amazon Connect.
     6. **Handler**: Set the handler to `initiate_call.lambda_handler` if using inline code or appropriate for your deployment method.
     7. Click "Deploy" to save the function.

3. **Configure Triggers**:
   - Configure any triggers for your Lambda functions as required, such as API Gateway or CloudWatch Events.

4. **Test Lambda Functions**:
   - Use the Lambda console's "Test" feature to ensure that your functions are working correctly.
   - Create test events with sample input data to verify functionality.

5. **Monitor and Debug**:
   - Use CloudWatch Logs to monitor and debug your Lambda functions.
   - Ensure that logs are enabled and review logs to troubleshoot any issues.

### Additional Notes

- **IAM Role Permissions**: Ensure that the IAM role associated with each Lambda function has the necessary permissions for accessing DynamoDB, Amazon Connect, and any other required AWS services.
- **Environment Variables**: If your Lambda functions require environment variables (e.g., for configuration or credentials), configure them in the Lambda console under the "Configuration" tab.
`

#  Configure Amazon Connect

To set up Amazon Connect for your random employee dialer system, follow these steps:

1. **Set Up an Instance**:
   - **Navigate to Amazon Connect Console**:
     - Log in to the [AWS Management Console](https://aws.amazon.com/console/).
     - Go to the Amazon Connect service.
   - **Create a New Instance**:
     - Click on "Create an instance."
     - Follow the on-screen prompts to configure instance settings, such as instance alias, region, and basic settings.
     - Select "Create instance" to finalize the setup.

2. **Create a Contact Flow**:
   - **Access Contact Flows**:
     - Within the Amazon Connect console, go to your instance.
     - Navigate to the "Contact flows" section.
   - **Create a New Contact Flow**:
     - Click on "Create contact flow."
     - Use the drag-and-drop editor to build your IVR (Interactive Voice Response) system.
     - Add blocks for actions such as "Get customer input," "Play prompt," and "Check contact attributes."
     - Configure the blocks according to your needs, e.g., capturing button presses for task selection.
     - Save and publish the contact flow.

3. **Claim a Phone Number and Assign the Contact Flow**:
   - **Claim a Phone Number**:
     - Go to the "Phone numbers" section within your Amazon Connect instance.
     - Click on "Claim a number."
     - Choose a phone number from the available options or search for a specific number.
     - Claim the number and assign it to your instance.
   - **Assign Contact Flow to Phone Number**:
     - In the "Phone numbers" section, find the number you just claimed.
     - Click on "Edit" next to the phone number.
     - Under "Contact flow," select the contact flow you created earlier.
     - Save the changes.

### Additional Notes

- **Test Your Configuration**: Make test calls to ensure that the contact flow behaves as expected and that the phone number is correctly routing calls.
- **Contact Flow Customization**: Customize the contact flow to meet your specific requirements, such as adding more detailed options or integrating with other AWS services.
- **Permissions**: Ensure that your Amazon Connect instance has the appropriate permissions set up for making and receiving calls.

This setup will allow Amazon Connect to handle incoming calls and route them according to your configured IVR system.


# Set Up API Gateway

To configure Amazon API Gateway to trigger your Lambda functions, follow these steps:

1. **Create a New API**:
   - **Navigate to API Gateway Console**:
     - Log in to the [AWS Management Console](https://aws.amazon.com/console/).
     - Go to the Amazon API Gateway service.
   - **Create a New API**:
     - Click on "Create API."
     - Choose "REST API" and select "Build."
     - Enter a name for your API (e.g., `RandomEmployeeDialerAPI`).
     - Configure any additional settings as needed, such as description and endpoint type.
     - Click "Create API" to finalize.

2. **Create Resources and Methods**:
   - **Create a Resource**:
     - Within your API, click on "Actions" and select "Create Resource."
     - Enter a name for the resource (e.g., `/fetch-employee` for fetching a random employee).
     - Click "Create Resource."
   - **Create a Method**:
     - Select the newly created resource.
     - Click on "Actions" and select "Create Method."
     - Choose "POST" from the dropdown menu and click the checkmark.
     - **Integrate Lambda Function**:
       - Select "Lambda Function" as the integration type.
       - Check "Use Lambda Proxy Integration" if desired.
       - Enter the name of the Lambda function (e.g., `get_random_employee`) and click "Save."
       - You may need to grant API Gateway permissions to invoke your Lambda function. Click "OK" to allow this.
   - **Repeat for Other Methods**:
     - Create additional resources and methods as needed (e.g., `/initiate-call` for initiating calls).
     - Repeat the process to integrate the corresponding Lambda function (e.g., `initiate_call`).

3. **Deploy the API**:
   - **Create a Deployment Stage**:
     - Click on "Actions" and select "Deploy API."
     - Enter a stage name (e.g., `prod`) and click "Deploy."
   - **Get Endpoint URLs**:
     - After deployment, you will be provided with the URL for your API endpoint.
     - Note down the URL(s) for your API methods (e.g., `https://<api-id>.execute-api.<region>.amazonaws.com/prod/fetch-employee`).

### Additional Notes

- **Test API Endpoints**: Use tools like Postman or cURL to test your API endpoints and ensure they correctly trigger the Lambda functions.
- **API Gateway Logs**: Enable logging in API Gateway to monitor requests and responses. This helps in debugging any issues with the integration.
- **API Security**: Consider adding authentication and authorization to your API using AWS IAM roles, API keys, or other methods to secure access.

This setup will allow API Gateway to act as an interface for triggering your Lambda functions through HTTP requests.


# Create CloudWatch Event Rule

To schedule your Lambda function to run at specified intervals using Amazon CloudWatch Events, follow these steps:

1. **Navigate to CloudWatch Console**:
   - **Log in to the [AWS Management Console](https://aws.amazon.com/console/)**.
   - **Go to the CloudWatch Service**:
     - Click on "Services" in the top menu.
     - Select "CloudWatch" under the "Management & Governance" category.

2. **Create a New Rule**:
   - **Access the Rules Section**:
     - In the CloudWatch console, click on "Rules" in the left-hand menu.
   - **Create Rule**:
     - Click on the "Create rule" button.
     - **Define Event Source**:
       - Under "Event Source," select "Event Source" or "Event Pattern."
       - Choose "Schedule" and then "Fixed rate of" or "Cron expression" based on your needs.
         - **Fixed Rate**: Specify how frequently the rule should trigger (e.g., "rate(1 hour)" to run every hour).
         - **Cron Expression**: Use a cron expression for more complex schedules (e.g., `cron(0 12 * * ? *)` for running at noon UTC every day).
     - **Add Target**:
       - Click "Add target."
       - Choose "Lambda function" from the dropdown.
       - Select the Lambda function you want to schedule (e.g., `RandomCallScheduler`).
       - Optionally, configure input or set up additional settings.
     - **Configure Permissions**:
       - Ensure that CloudWatch Events has the necessary permissions to invoke your Lambda function. Click "Create a new role for this specific resource" if needed.
   
3. **Name and Create the Rule**:
   - **Enter Rule Details**:
     - Provide a name for your rule (e.g., `RandomCallSchedulerRule`).
     - Optionally, provide a description for the rule.
     - Set the state to "Enabled" to activate the rule immediately.
   - **Create Rule**:
     - Click "Create rule" to finalize the setup.

### Additional Notes

- **Monitor Rule Execution**: Use CloudWatch Logs to monitor the execution of your Lambda function triggered by the event rule. Check for any errors or issues.
- **Adjust Schedule**: If you need to change the schedule, you can edit the rule in the CloudWatch console and update the schedule expression.
- **Rule Naming**: Use descriptive names for your rules to easily identify their purpose and schedule.

This setup will ensure that your Lambda function is executed automatically at the specified intervals.


For detailed steps, refer to the [[Amazon Connect Configuration]] and [[Lambda Functions]] pages.






