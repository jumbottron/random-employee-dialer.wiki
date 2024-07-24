# == Setup Instructions ==

Follow these steps to set up the Random Employee Dialer project.

# === Prerequisites ===

* AWS Account
* GitHub Account

# === Steps ===

# Clone the repository:

`git clone https://github.com/jumbottron/random-employee-dialer.git
cd random-employee-dialer`

### Create DynamoDB Table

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


# '''Deploy Lambda Functions''':

  * `get_random_employee.py`
  * `initiate_call.py`

# '''Configure Amazon Connect''':

  * Set up an instance.
  * Create a contact flow.
  * Claim a phone number and assign the contact flow.

# '''Set Up API Gateway''':

  * Create resources and methods to trigger Lambda functions.

# '''Create CloudWatch Event Rule''':

  * Schedule the Lambda function to run at specified intervals.

For detailed steps, refer to the [[Amazon Connect Configuration]] and [[Lambda Functions]] pages.






