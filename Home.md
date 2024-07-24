# Random Employee Dialer

Welcome to the Random Employee Dialer project! This project uses AWS services to randomly call employees to check on their work. The system fetches a random employee from a DynamoDB table and initiates a call using Amazon Connect.

## Overview

- **DynamoDB**: Stores employee details.
- **Lambda**: Contains functions for selecting a random employee and initiating calls.
- **Amazon Connect**: Manages outbound calls and IVR interactions.
- **API Gateway**: Triggers Lambda functions.
- **CloudWatch Events**: Schedules the random calls.

## Table of Contents

1. [Setup Instructions](./Setup-Instructions)
2. [Amazon Connect Configuration](./Amazon-Connect-Configuration)
3. [Lambda Functions](./Lambda-Functions)
4. [API Gateway Setup](./API-Gateway-Setup)
5. [CloudWatch Events](./CloudWatch-Events)
6. [Handling Button Presses](./Handling-Button-Presses)
7. [Logging and Monitoring](./Logging-and-Monitoring)
