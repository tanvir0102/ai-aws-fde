# Amazon EC2 Instance Sizing and Management

## Overview

This AWS SimuLearn practice lab demonstrates how to identify, inspect, and resize an Amazon Elastic Compute Cloud (Amazon EC2) instance. The goal is to scale the application by changing the instance type from a smaller general-purpose instance to **m4.large**.

The lab also introduces:

- Filtering EC2 instance types using workload attributes.
- Connecting to an EC2 instance with AWS Systems Manager Session Manager.
- Viewing EC2 instance metadata.
- Starting and stopping instances through the EC2 console.
- Changing an instance type to improve application performance.

## Architecture

The following diagram summarizes the lab architecture and workflow:

![Amazon EC2 Computing Solutions architecture](./ComputingSolutions.png)

The solution includes:

1. A user working through a terminal or web browser.
2. AWS Systems Manager as the secure connection path.
3. An existing EC2 instance initially configured as `t3.micro`.
4. EC2 instance metadata containing details about the running instance.
5. An instance type resize operation that changes the configuration to `m4.large`.

In this lab, the instance type is changed through the EC2 console. The lab environment may not allow starting the `m4.large` instance because of account or permission restrictions.

## Solution Request

Scale up the Amazon EC2 instance by selecting a larger instance type to enhance the application's performance.

The target configuration is:

| Setting | Value |
| --- | --- |
| Instance type | `m4.large` |
| Instance family | General purpose |
| Change scope | Instance type configuration only |
| Validation target | EC2 instance type must equal `m4.large` |

## Learning Objectives

By completing this lab, you will be able to:

- Filter and identify EC2 instance types based on workload requirements.
- Compare instance types by family and compute capacity.
- Connect to an EC2 instance using Session Manager.
- View instance metadata from the connected environment.
- Stop and start an EC2 instance using the AWS Management Console.
- Change the instance type to scale an application vertically.

## AWS Services Used

| Service | Purpose |
| --- | --- |
| Amazon EC2 | Provides the virtual server and instance configuration |
| AWS Systems Manager | Enables secure Session Manager connections |
| EC2 instance metadata | Supplies details about the instance |
| Amazon VPC | Provides the network context for the instance |
| EC2 console | Supports instance discovery and configuration changes |

## Practice Lab Workflow

### 1. Open the EC2 Console

1. Sign in to the AWS Management Console.
2. Open the **Amazon EC2** service.
3. Confirm that the correct AWS Region is selected.
4. In the navigation pane, choose **Instances**.

### 2. Identify the Current Instance

Select the instance provided for the lab.

Review the **Instance type**, **Instance state**, **Availability Zone**, and other relevant details in the instance summary.

The original instance type in the lab architecture is `t3.micro`.

### 3. Filter EC2 Instance Types

From the EC2 console, navigate to **Instance types** in the EC2 navigation pane.

Use filters to identify general-purpose instance types that match the workload attributes.

For this lab, the target instance type is:

```text
m4.large
```

The `m4.large` instance belongs to the general-purpose instance family and provides more compute capacity than `t3.micro`.

### 4. Connect to the Instance with Session Manager

AWS Systems Manager Session Manager provides a browser-based shell connection to the EC2 instance without using an inbound SSH port.

1. In the EC2 console, select the instance.
2. Choose **Connect**.
3. Open the **Session Manager** tab.
4. Choose **Connect**.

Wait for the browser-based terminal session to open.

### 5. View Instance Metadata

Inside the Session Manager terminal, use the EC2 metadata service to inspect the instance.

On Amazon Linux, request an IMDSv2 token:

```bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

Retrieve the instance ID:

```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

Retrieve the instance type:

```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-type
```

Retrieve the Availability Zone:

```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone
```

Exit the Session Manager terminal when inspection is complete.

### 6. Stop the EC2 Instance

Before changing the instance type, stop the EC2 instance.

1. Return to the EC2 **Instances** page.
2. Select the instance.
3. Choose **Instance state**.
4. Choose **Stop instance**.
5. Confirm the request.

Wait until the instance state changes to **Stopped**.

### 7. Change the Instance Type

1. Select the stopped instance.
2. Choose **Actions**.
3. Choose **Instance settings**.
4. Choose **Change instance type**.
5. Select `m4.large`.
6. Choose **Apply**.

The lab only requires configuring the instance type. It does not require starting the `m4.large` instance.

> The lab hint indicates that participants do not have permission to start the `m4.large` instance. Do not attempt to start it unless the lab instructions or AWS permissions allow it.

### 8. Verify the Configuration

After applying the change:

1. Confirm that the instance state remains stopped.
2. Review the instance summary.
3. Confirm that **Instance type** is `m4.large`.

The test server validates that the EC2 instance type is configured as `m4.large`.

## Practice Lab Goals

The guided practice demonstrates how to:

- Filter and identify EC2 instance types using workload attributes.
- Connect to an EC2 instance using Session Manager.
- View metadata from inside the EC2 instance.
- Start and stop an EC2 instance using the EC2 console.

## DIY Goal

Change the Amazon EC2 instance type to the larger general-purpose instance type:

```text
m4.large
```

Do not change to an instance type outside the lab requirement.

## Solution Validation

The solution is valid when:

- The target EC2 instance is in the correct AWS Region.
- The instance type is configured as `m4.large`.
- The instance state is left stopped if the lab does not provide permission to start it.
- No unrelated instance configuration is changed.

The test server verifies the instance type configuration only.

## Troubleshooting

### `m4.large` is unavailable

Some Regions may not support every instance type or may expose capacity or availability restrictions.

1. Confirm the target Region.
2. Check whether the instance type is supported in that Region.
3. Confirm that the lab account has permission to select `m4.large`.
4. Ensure the instance is stopped before changing the instance type.

### The instance cannot be stopped

- Confirm that the EC2 instance is running or stopped.
- Confirm that you have permission to stop instances.
- Review the instance state and wait for a pending state change to finish.
- If AWS is protected by a lab control, follow the lab policy and use the expected instance.

### Session Manager cannot connect

Session Manager requires:

- The instance to be running.
- The AWS Systems Manager Agent to be installed and working.
- Network access to Systems Manager endpoints.
- An appropriate IAM role and permissions attached to the instance.

Review the instance status, IAM role, VPC routing, and VPC endpoints if the connection fails.

### The instance type does not update

- Verify that the instance is stopped.
- Confirm that the instance can support the selected instance type.
- Verify that the selected value is exactly `m4.large`.
- Refresh the EC2 **Instances** page after applying the change.

## Cleanup

Restore or terminate the lab resources according to the AWS SimuLearn instructions.

If you created resources outside the provided lab environment, clean up only resources that you created:

1. Stop or terminate temporary EC2 instances.
2. Remove temporary key pairs if they were created for the lab.
3. Remove test IAM roles or security groups only after confirming that they are no longer in use.
