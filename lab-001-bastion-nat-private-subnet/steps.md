## Implementation Steps

This lab was implemented to allow EC2 instances in a private subnet to access
the internet securely while preventing inbound internet access.

### 1. VPC Creation
- Created a VPC with CIDR block `10.0.0.0/16`
- Enabled DNS resolution and DNS hostnames

### 2. Subnet Configuration
- Created a **public subnet** with CIDR `10.0.1.0/24`
  - Enabled auto-assign public IPv4 addresses
- Created a **private subnet** with CIDR `10.0.2.0/24`
  - No public IP assignment

### 3. Internet Gateway
- Created an Internet Gateway (IGW)
- Attached the IGW to the VPC to enable internet connectivity for public resources

### 4. Route Tables
- Created a public route table and associated it with the public subnet
  - Added route: `0.0.0.0/0 → Internet Gateway`
- Created a private route table and associated it with the private subnet
  - Initially had no internet route

### 5. Bastion Host Setup
- Launched an EC2 instance in the public subnet
- Assigned a public IP
- Configured security group to allow SSH (port 22) from my IP address
- Used this instance as a secure entry point to the private subnet

### 6. Private EC2 Instance
- Launched an EC2 instance in the private subnet
- No public IP assigned
- Security group allowed SSH only from the bastion host security group

### 7. NAT Gateway Configuration
- Allocated an Elastic IP
- Created a NAT Gateway in the **public subnet**
- Waited for NAT Gateway state to become **Available**

### 8. Private Subnet Internet Access
- Updated the private route table:
  - Added route: `0.0.0.0/0 → NAT Gateway`
- This enabled outbound internet access for private instances

### 9. Verification
- Connected to the bastion host via SSH
- SSH’ed into the private instance using its private IP
- Verified internet access using:
  - `ping google.com`