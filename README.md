

How to Create an EC2 Server Using the AWS Console


📌 Prerequisites

Before you begin, ensure you have:

An active AWS Account

Basic understanding of cloud computing concepts

A billing method configured in AWS

🚀 Step 1: Log In to AWS Console

Visit the AWS Management Console.

Sign in with your AWS credentials.

From the search bar, type EC2 and click EC2 to open the EC2 Dashboard.

🖥️ Step 2: Launch an EC2 Instance

In the EC2 Dashboard, click Launch Instance.
<img width="1890" height="772" alt="image" src="https://github.com/user-attachments/assets/3e9f0893-032c-490f-b883-3551a8af7391" />

Provide a Name for your instance (e.g., My-EC2-Server).

🧩 Step 3: Choose an AMI (Amazon Machine Image)

Select an OS image for your server. Common choices:

Amazon Linux 2 (Free-tier eligible)

Ubuntu Server 22.04

Windows Server

Select your preferred AMI.

⚙️ Step 4: Choose an Instance Type

Choose a hardware configuration. For free-tier:

Select t2.micro or t3.micro.

Click Next or continue scrolling.

🔐 Step 5: Configure Key Pair (SSH Login)

Under “Key Pair,” click Create new key pair.

Enter a name (e.g., my-ec2-key).

Select RSA (default) and .pem format.

Download the key — keep it safe.
You’ll need it to SSH into your server.

🌍 Step 6: Configure Network Settings

Under Network Settings:
<img width="1908" height="836" alt="image" src="https://github.com/user-attachments/assets/81f749c2-80bc-4a89-8042-1879bf2c6b05" />

Ensure Create security group is selected.

Add rules depending on use case:

Common Rules:
Type	Port	Purpose
SSH	22	Connect to Linux server
HTTP	80	Host website
HTTPS	443	Secure site
<img width="1903" height="772" alt="image" src="https://github.com/user-attachments/assets/edee327a-add5-4038-afe7-b93dbdfe2a9a" />
<img width="1903" height="772" alt="image" src="https://github.com/user-attachments/assets/0eeb5dcd-93d1-4f6d-a421-93b89db49ab9" />
<img width="1948" height="836" alt="image" src="https://github.com/user-attachments/assets/18fede68-68df-4d5c-bc55-129ad8a0a615" />

For security, avoid allowing SSH from “Anywhere”. Use “My IP” instead.

💾 Step 7: Configure Storage

Default storage (8GB) is usually enough.

Increase if needed.

▶️ Step 8: Launch Your Instance

Review your settings.

Click Launch Instance.
<img width="1902" height="777" alt="image" src="https://github.com/user-attachments/assets/3ff83cb6-3a11-4da9-b2a4-090c4f1fdb45" />

Wait for AWS to spin it up.

Go to Instances to see your running server.
<img width="1902" height="777" alt="image" src="https://github.com/user-attachments/assets/fc9cfa69-98aa-4b14-b363-d8b818b7c2a2" />

🔌 Step 9: Connect to Your EC2 Server
For Linux/Ubuntu Instances:

Select your instance.

Click Connect.

Choose SSH Client.
<img width="1924" height="898" alt="image" src="https://github.com/user-attachments/assets/24cc99fa-3dce-44d2-b9be-3b3b02201654" />

In your terminal:

chmod 400 my-ec2-key.pem

ssh -i "my-ec2-key.pem" ec2-user@<Public-IP>       # Amazon Linux
# OR
ssh -i "my-ec2-key.pem" ubuntu@<Public-IP>         # Ubuntu


Replace <Public-IP> with the instance’s public IPv4 address.

For Windows Instances:

Select the instance.

Click Connect → RDP Client.


🛑 Step 10: Stop or Terminate Your Instance

To avoid charges:

Stop = server pauses (EBS storage charges still apply)

Terminate = server is deleted completely

Go to Instances → Actions → Instance State:

Stop

Start

Terminate
