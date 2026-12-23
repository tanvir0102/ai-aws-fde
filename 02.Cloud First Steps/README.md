# Launch an Amazon EC2 Instance with a Web Page

## Overview

This practice lab launches an Amazon Elastic Compute Cloud (Amazon EC2) instance and uses a user data script to:

- Update the operating system packages.
- Install the Apache HTTP server.
- Install Git.
- Retrieve instance details from the EC2 instance metadata service.
- Create a web page that displays the instance ID, instance type, and Availability Zone.
- Start the Apache web server.

The lab also demonstrates how EC2 user data runs commands automatically during the first startup of a Linux instance.

## Architecture

The following diagram shows the lab architecture across two Availability Zones.

![Cloud First Steps architecture diagram](./CloudFirstSteps.png)

The architecture uses a stabilization system to provide access to two EC2 instances deployed in separate Availability Zones within the same AWS Region. Each instance represents a computational module and uses an attached Amazon EBS volume for storage.

## Practice Lab Goals

By completing this lab, you will:

- Launch an Amazon EC2 instance.
- Configure EC2 instance user data.
- Allow browser access through a security group.
- Verify the instance metadata and web server output.
- Understand the purpose of EC2 user data and metadata.

## AWS Resources Used

| Resource | Purpose |
| --- | --- |
| Amazon EC2 | Runs the Linux web server instance |
| EC2 instance user data | Installs packages and creates the web page at first boot |
| EC2 metadata service | Provides the instance ID, instance type, and Availability Zone |
| Apache HTTP Server (`httpd`) | Serves the generated web page |
| Security group | Controls inbound network traffic |
| Amazon VPC | Provides the network for the EC2 instance |

## Prerequisites

Before starting, make sure you have:

- Access to the AWS Management Console.
- Permissions to create and manage EC2 instances and security groups.
- A default or custom VPC with internet connectivity.
- An EC2 key pair if you need to connect to the instance through SSH.

> The sample script is written for an Amazon Linux EC2 instance that uses the `yum` package manager.

## Lab Files

- [`user-data.txt`](./user-data.txt) contains the complete shell script copied into EC2 user data.

## Step 1: Open the EC2 Console

1. Sign in to the AWS Management Console.
2. Open the **EC2** service.
3. Confirm that the correct AWS Region is selected.
4. In the navigation pane, choose **Instances**.
5. Choose **Launch instances**.

## Step 2: Name the Instance

Enter a descriptive name, for example:

```text
cloud-first-steps-web-server
```

The name is stored as an EC2 instance tag.

## Step 3: Choose an Amazon Machine Image

Select an Amazon Linux AMI, such as **Amazon Linux 2023 AMI** or **Amazon Linux 2 AMI**, depending on what is available in the lab environment.

The user data script uses `yum` and `sudo service`, so it is designed for Amazon Linux distributions.

## Step 4: Choose an Instance Type

Choose a general-purpose instance type, such as `t3.micro` or `t2.micro`, if available and eligible for your AWS account.

Free Tier eligibility varies by region and account.

## Step 5: Configure a Key Pair

In **Key pair (login)**:

- Choose an existing EC2 key pair, or
- Select **Create new key pair** and save the private key securely.

A key pair is required only if you plan to connect to the instance over SSH.

## Step 6: Configure the Network

Under **Network settings**:

1. Select a VPC with internet access.
2. Enable **Auto-assign public IP** if the subnet does not already provide public IP addresses.
3. Choose or create a security group.
4. Allow inbound **HTTP** traffic on TCP port `80` from `0.0.0.0/0`.

If you plan to connect by SSH, also allow inbound **SSH** traffic on TCP port `22` only from your trusted IP address.

```text
HTTP:
  Protocol: TCP
  Port: 80
  Source: 0.0.0.0/0

SSH, optional:
  Protocol: TCP
  Port: 22
  Source: <your trusted public IP>/32
```

> For a permanent environment, restrict HTTP access to trusted sources instead of allowing traffic from all IPv4 addresses.

## Step 7: Add the User Data Script

1. Expand **Advanced details**.
2. Scroll to **User data**.
3. Open [`user-data.txt`](./user-data.txt).
4. Copy the complete script into the **User data** field.

The script performs the following actions:

```bash
#!/bin/bash
```

- Requests an IMDSv2 metadata token.
- Retrieves:
  - EC2 instance ID
  - EC2 instance type
  - EC2 Availability Zone
- Writes the metadata values into `/var/www/html/index.html`.
- Starts the Apache HTTP server.

Example metadata API calls used by the script:

```bash
export TOKEN=$(curl -X PUT \
  "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

The script then uses this token to retrieve metadata securely:

```text
Instance ID:
/latest/meta-data/instance-id

Instance type:
/latest/meta-data/instance-type

Availability Zone:
/latest/meta-data/placement/availability-zone
```

## Step 8: Review and Launch

1. Review the AMI, instance type, network, storage, security group, and user data.
2. Choose **Launch instance**.
3. Select **View all instances**.
4. Wait for the instance to enter the **Running** state.
5. Confirm that the **Status check** reports `2/2 checks passed`.

The user data script normally needs several minutes to finish installing packages and generating the web page.

## Step 9: Verify the Web Page

1. Select the running instance.
2. Copy its **Public IPv4 address** or public DNS name.
3. Open the following address in a browser:

```text
http://<PUBLIC_IPV4_ADDRESS>
```

The page should display:

- `Your EC2 Instance is running!`
- The EC2 instance ID
- The EC2 instance type
- The EC2 Availability Zone

## Step 10: Verify the Instance with SSH

If SSH access is configured, connect to the instance:

```bash
ssh -i /path/to/key.pem ec2-user@<PUBLIC_IPV4_ADDRESS>
```

For a Windows PowerShell environment, the key path may resemble:

```powershell
ssh -i C:\path\to\key.pem ec2-user@<PUBLIC_IPV4_ADDRESS>
```

Verify that Apache is running:

```bash
sudo systemctl status httpd
```

Review the web page file:

```bash
sudo cat /var/www/html/index.html
```

Review the user data bootstrap log:

```bash
sudo cat /var/log/cloud-init-output.log
```

## Troubleshooting

### The web page does not load

- Confirm the instance is in the `Running` state.
- Confirm `2/2` status checks have passed.
- Confirm the security group allows inbound TCP port `80`.
- Confirm the instance has a public IPv4 address.
- Confirm the subnet routes traffic through an internet gateway.
- Wait for the user data script to finish before testing.
- Open `http://` rather than `https://`.

### The Apache service is not running

Connect to the instance and run:

```bash
sudo systemctl status httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

On older Amazon Linux versions, Apache may use the `service` command instead:

```bash
sudo service httpd status
sudo service httpd start
```

### Metadata values are missing

- Confirm IMDSv1 or IMDSv2 access is enabled in the instance metadata settings.
- Confirm that token requests can reach `169.254.169.254`.
- Confirm that the metadata values were retrieved before `/var/www/html/index.html` was created.

## Cleanup

To avoid ongoing AWS charges:

1. Open the **EC2 Instances** page.
2. Select the instance created for this lab.
3. Choose **Instance state**.
4. Choose **Terminate instance**.
5. Confirm the termination.

The security group and key pair can also be deleted if they were created only for this lab.
