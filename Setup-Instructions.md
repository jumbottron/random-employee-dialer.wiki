== Setup Instructions ==

Follow these steps to set up the Random Employee Dialer project.

=== Prerequisites ===

* AWS Account
* GitHub Account

=== Steps ===

# ''Clone the repository'':

`git clone https://github.com/jumbottron/random-employee-dialer.git
cd random-employee-dialer`

# '''Create DynamoDB Table''':

  * **Table Name**: Employees
  * **Primary Key**: EmployeeID (String)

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






