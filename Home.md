Welcome to the Random Employee Dialer project! This project uses AWS services to randomly call employees to check on their work. The system fetches a random employee from a DynamoDB table and initiates a call using Amazon Connect.

== Overview ==

* '''DynamoDB''': Stores employee details.
* '''Lambda''': Contains functions for selecting a random employee and initiating calls.
* '''Amazon Connect''': Manages outbound calls and IVR interactions.
* '''API Gateway''': Triggers Lambda functions.
* '''CloudWatch Events''': Schedules the random calls.

== Table of Contents ==

# [[Setup Instructions]]
# [[Amazon Connect Configuration]]
# [[Configuring Amazon Connect Contact Flow for Different Scenarios]]
# [[Lambda Functions]]
# [[API Gateway Setup]]
# [[CloudWatch Events]]
# [[IAM Roles and Policies]]
# [[Handling Button Presses]]
# [[Logging and Monitoring]]
# [[Costs]]
