
#### Amazon Connect Configuration
**Page Title: Amazon Connect Configuration**

```markdown
# Amazon Connect Configuration

Amazon Connect is used to handle outbound calls to employees. Follow these steps to configure Amazon Connect.

## Step 1: Create an Amazon Connect Instance

1. Log in to the AWS Management Console.
2. Navigate to Amazon Connect.
3. Create a new instance with the required details.

## Step 2: Set Up an IVR (Interactive Voice Response)

1. Access the Amazon Connect instance.
2. Create a contact flow with the following blocks:
   - **Play prompt**: A greeting message.
   - **Get customer input**: Ask the employee to press a number to confirm they are available.
   - **Branch based on input**: Direct the call based on the input received.
3. Save the contact flow and note the Contact Flow ID.

## Step 3: Set Up Phone Numbers

1. Claim a new phone number.
2. Assign the contact flow to this phone number.

For handling different responses, refer to the [Handling Button Presses](./Handling-Button-Presses) page.
