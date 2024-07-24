# Lambda Functions

This page describes the Lambda functions used in the Random Employee Dialer project.

## 1. `get_random_employee.py`

This Lambda function retrieves a random employee from the DynamoDB table.

**File**: `get_random_employee.py`

```python
import boto3
import random

def lambda_handler(event, context):
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('Employees')

    # Scan the table and get all employees
    response = table.scan()
    employees = response['Items']

    # Choose a random employee
    if employees:
        employee = random.choice(employees)
        return {
            'statusCode': 200,
            'body': {
                'PhoneNumber': employee['PhoneNumber']
            }
        }
    else:
        return {
            'statusCode': 404,
            'body': 'No employees found'
        }
