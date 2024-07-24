# Amazon Connect Configuration

This page describes how to configure Amazon Connect for the Random Employee Dialer project.

## 1. Set Up Amazon Connect Instance

- Log in to the AWS Management Console.
- Navigate to Amazon Connect.
- Click on "Create an instance."
- Follow the prompts to set up your instance, including configuring the telephony options and choosing a region.

## 2. Create a Contact Flow

- In the Amazon Connect console, go to the "Contact flows" section.
- Click "Create contact flow."
- Use the visual editor to design the flow. You can include prompts and actions based on how you want the call to be handled.
- Save the contact flow and note its Contact Flow ID.

## 3. Claim a Phone Number

- In the Amazon Connect console, go to the "Phone numbers" section.
- Click "Claim a number."
- Choose a phone number from the available options and claim it.
- Assign the phone number to the contact flow you created.

## 4. Update Lambda Function

Ensure that the `initiate_call.py` Lambda function includes the correct Contact Flow ID and phone number:

```python
response = connect_client.start_outbound_voice_contact(
    DestinationPhoneNumber=employee_number,
    ContactFlowId='YOUR_CONTACT_FLOW_ID',  # Update with your Contact Flow ID
    InstanceId='YOUR_INSTANCE_ID',
    SourcePhoneNumber='YOUR_SOURCE_PHONE_NUMBER'  # Update with your phone number
)
```

For further details, refer to the [Amazon Connect Documentation](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-connect.html).

