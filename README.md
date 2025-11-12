# Amazon Connect Outbound Call Control

This project contains AWS Lambda functions and an Amazon Connect contact flow for managing outbound calls with agent-level permissions.

## Overview

The solution provides the ability to block outbound calls for specific agents based on user tags in Amazon Connect. When an agent attempts to make an outbound call, the system checks their permissions and can automatically disconnect the call if they don't have outbound privileges.

## Components

### Lambda Functions

#### 1. getAgentOutboundPermission
Retrieves the outbound calling permission for an agent based on their user tags in Amazon Connect.

**Functionality:**
- Extracts the agent ID from the agent ARN
- Queries Amazon Connect using the `describe_user` API
- Returns the `blockOutbound` tag value

**Environment Variables:**
- `CONNECT_INSTANCE_ID` - Your Amazon Connect instance ID

#### 2. disconnectCall
Stops an active Amazon Connect contact programmatically.

**Functionality:**
- Receives a contact ID from the contact flow
- Uses the `stop_contact` API to disconnect the call
- Includes comprehensive error handling

**Environment Variables:**
- `CONNECT_INSTANCE_ID` - Your Amazon Connect instance ID

### Contact Flow

**Simple Outbound.json**

An outbound whisper contact flow that:
1. Enables flow logging
2. Invokes `getAgentOutboundPermission` to check if the agent has outbound permissions
3. Compares the `blockOutbound` tag value
4. If `blockOutbound` equals "yes", invokes `disconnectCall` to terminate the call
5. If allowed, plays a message to the agent: "This is a call from AnyGov"

## Setup

### Prerequisites
- AWS Account with Amazon Connect instance
- AWS Lambda execution role with permissions for Amazon Connect APIs
- Python 3.x runtime for Lambda functions

### Installation

1. **Deploy Lambda Functions:**
   - Create two Lambda functions using the provided Python code
   - Set the `CONNECT_INSTANCE_ID` environment variable for both functions
   - Ensure the Lambda execution role has the following permissions:
     - `connect:DescribeUser`
     - `connect:StopContact`

2. **Configure Agent Tags:**
   - In Amazon Connect, add a `blockOutbound` tag to user profiles
   - Set the value to "yes" for agents who should be blocked from making outbound calls
   - Leave empty or set to "no" for agents with outbound permissions

3. **Import Contact Flow:**
   - Import `Simple Outbound.json` into your Amazon Connect instance
   - Update the Lambda function ARNs in the contact flow to match your deployed functions
   - Associate the flow with your outbound calling configuration

## Usage

When an agent initiates an outbound call, the contact flow automatically:
- Checks their outbound permission status
- Blocks the call if they don't have permission
- Allows the call to proceed if they have permission

## Known Issues

- There's a typo in `disconnectCall` (line 3): `omport` should be `import`

## License

This project is provided as-is for use with Amazon Connect.
