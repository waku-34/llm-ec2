# AI-Driven Development Demo Environment

A self-hosted LLM environment running Ollama + Qwen2.5-Coder on AWS EC2 (g5.2xlarge).  
The entire AWS environment is provisioned by simply running CloudFormation — no manual setup required.  
The network is intentionally kept minimal:  
- Placed in a public subnet to avoid NAT Gateway (NAT instance) costs
- No inbound rules on the security group (EC2 is accessed via Session Manager, so no open ports are needed)

---

## Architecture Overview

```
Local PC                            AWS Cloud (us-east-1)
┌─────────────────────┐            ┌─────────────────────────────────────┐
│ VS Code + Continue  │            │  VPC  10.0.0.0/16                   │
│  (via :11434)       │──────────▶│  ┌─────────────────────────────┐    │
│                     │ Port Fwd   │  │ EC2  g5.2xlarge              │    │
│ Browser             │            │  │  Ollama          :11434      │    │
│  (via :8080)        │──────────▶│  │  Open WebUI      :8080       │    │
│                     │ Port Fwd   │  │  Qwen2.5-Coder 32B (Q4)     │    │
│ AWS CLI             │            │  │  NVIDIA A10G  24GB VRAM      │    │
│  SSM Plugin         │──────────▶│  │  SSM Agent                   │    │
└─────────────────────┘ SSM Session│  └─────────────────────────────┘    │
                                   └─────────────────────────────────────┘
```

---

## Placeholders in This Document

Replace the following values throughout all commands with your own.

| Placeholder | Description | Example |
|---|---|---|
| `{profile-name}` | AWS CLI profile name set via `aws configure --profile`. Choose any name you like. | `ABCpj`, `DEFpj` |
| `{instance-id}` | EC2 instance ID. Retrieved after deployment. | `i-0abc1234def56789a` |
| `{your-name}` | Your name, used as the value of the Owner tag on resources. | `Smith` |

---

## Prerequisites

The following must be installed and configured on your local PC.

- AWS CLI v2
- AWS SSM Session Manager Plugin
- VS Code + Continue extension (v1.2 or later)
- vCPU quota for `Running On-Demand G and VT instances` set to **8 or more** in the target AWS account

### Installing the Session Manager Plugin

**Mac:**
```bash
brew install --cask session-manager-plugin
```

**Windows (Command Prompt):**
```cmd
msiexec /i https://s3.amazonaws.com/session-manager-downloads/plugin/latest/windows/SessionManagerPluginSetup.exe
```

After installation, restart Command Prompt and verify:

```cmd
session-manager-plugin --version
```

---

## Setup

### 1. Install AWS CLI v2

AWS CLI is a tool for operating AWS from the command line.

**Windows:**

1. Download and run the installer from:  
   https://awscli.amazonaws.com/AWSCLIV2.msi

2. After installation, restart Command Prompt and verify the version:

```cmd
aws --version
```

You should see something like `aws-cli/2.x.x`.

**Mac:**

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

---

### 2. Configure AWS CLI Authentication

Configure credentials so AWS CLI can access your AWS account.

#### Get an Access Key

1. Log in to the AWS Management Console at https://console.aws.amazon.com
2. Click your account name in the top right → select **"Security credentials"**
3. Scroll to the **"Access keys"** section → click **"Create access key"**
4. Select **"Command Line Interface (CLI)"** as the use case and proceed
5. Your **Access Key ID** and **Secret Access Key** are displayed.  
   **The Secret Access Key cannot be viewed again after you close this page.** Save it somewhere safe.

#### Configure a Profile

A profile is a named set of credentials that lets you manage multiple AWS accounts separately.  
Use `--profile {profile-name}` to specify which account to use in each command.

```cmd
aws configure --profile {profile-name}
```

Example (using `ABCpj` as the profile name):

```cmd
aws configure --profile ABCpj
```

You will be prompted to enter the following:

```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE         ← Enter your Access Key ID
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG    ← Enter your Secret Access Key
Default region name [None]: us-east-1                   ← Enter the region
Default output format [None]: json                      ← Press Enter to keep default
```

After configuration, verify the credentials work:

```cmd
aws sts get-caller-identity --profile {profile-name}
```

If your account information is returned, setup is complete:

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-name"
}
```

---

### 3. Request a vCPU Quota Increase

By default, new AWS accounts have a quota of **0** for GPU instances (g5 family).  
Request an increase before deploying.  
**Approval can take several hours to one business day. Request at least one day before you plan to deploy.**

#### How to Request

1. Open **"Service Quotas"** in the AWS Management Console.  
   (Type "Service Quotas" in the top search bar)

2. Click **"AWS services"** in the left menu.

3. Search for **"Amazon EC2"** and select it.

4. In the quota list, search for **"Running On-Demand G and VT instances"**.

5. Click the matching quota.

6. Click **"Request quota increase"** in the top right.

7. Enter **`8`** in the "Change quota value" field (g5.2xlarge uses 8 vCPUs) and click **"Request"**.

8. Check the approval status with:

```cmd
aws service-quotas list-requested-quota-increases-by-service ^
  --service-code ec2 ^
  --region us-east-1 ^
  --output table ^
  --profile {profile-name}
```

Once `Status` shows `APPROVED`, you are ready to deploy.

---

## Deployment

### 1. Create the Stack

Open Command Prompt in the folder where `llm-demo_cfn.yaml` is located and run:

```cmd
aws cloudformation deploy ^
  --template-file llm-demo_cfn.yaml ^
  --stack-name llm-demo ^
  --parameter-overrides ^
    PjName=llm-demo ^
    Owner={your-name} ^
    InstanceType=g5.2xlarge ^
    AvailabilityZone=us-east-1a ^
  --capabilities CAPABILITY_NAMED_IAM ^
  --region us-east-1 ^
  --profile {profile-name}
```

> **Note:** g5 instance availability varies by AZ (Availability Zone — a physically separate data center within a region).  
> If you get an `InsufficientInstanceCapacity` error for `us-east-1a`, try `us-east-1b` or `us-east-1c`.  
> You must delete the failed stack before redeploying (see "Delete the Stack" below).

### 2. Get the Instance ID

After deployment completes, retrieve the instance ID needed for subsequent steps:

```cmd
aws cloudformation describe-stacks ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --query "Stacks[0].Outputs[?OutputKey=='EC2InstanceId'].OutputValue" ^
  --output text ^
  --profile {profile-name}
```

A value like `i-0abc1234def56789a` will be returned. Use this as `{instance-id}` in all following commands.

### 3. Verify UserData Completion

After the stack is created, the EC2 instance automatically downloads the models (Qwen2.5-Coder 32B, ~20GB).  
This takes **20–40 minutes**. Monitor progress as follows:

```cmd
rem Connect to the instance via Session Manager
aws ssm start-session ^
  --target {instance-id} ^
  --region us-east-1 ^
  --profile {profile-name}
```

Once connected, run inside the instance:

```bash
sudo tail -f /var/log/userdata.log
```

Setup is complete when you see:

```
===== UserData completed: ... =====
Ollama API : http://localhost:11434
Open WebUI : http://localhost:8080
Models     : qwen2.5-coder:32b, qwen2.5-coder:14b
```

Press `Ctrl + C` to stop watching the log, then type `exit` to disconnect.

---

## Usage

### Start Port Forwarding

Ollama and Open WebUI on EC2 are not exposed to the internet.  
Use **Session Manager port forwarding** to tunnel them to `localhost` on your local PC.

**Open 2 separate terminal windows and run one command in each.**  
Each terminal will show `Waiting for connections...` and must stay open while in use.

**For Open WebUI (browser access):**
```cmd
aws ssm start-session ^
  --target {instance-id} ^
  --document-name AWS-StartPortForwardingSession ^
  --parameters "{\"portNumber\":[\"8080\"],\"localPortNumber\":[\"8080\"]}" ^
  --region us-east-1 ^
  --profile {profile-name}
```

**For Ollama API (VS Code + Continue):**
```cmd
aws ssm start-session ^
  --target {instance-id} ^
  --document-name AWS-StartPortForwardingSession ^
  --parameters "{\"portNumber\":[\"11434\"],\"localPortNumber\":[\"11434\"]}" ^
  --region us-east-1 ^
  --profile {profile-name}
```

### Chat with Open WebUI

Open `http://localhost:8080` in your browser.  
You will need to create an account on first use (local authentication only, no external services).

Select `qwen2.5-coder:32b` from the model selector.  
**The first response takes 4–5 minutes** while the model loads into GPU memory. Subsequent responses are much faster.

### Use with VS Code + Continue

#### ① Place the Continue config file

Create or update `%USERPROFILE%\.continue\config.yaml` with the following content.  
(`%USERPROFILE%` is equivalent to `C:\Users\your-username`)

```yaml
name: Local Assistant
version: 1.0.0
schema: v1

models:
  - name: Qwen2.5-Coder 32B
    provider: ollama
    model: qwen2.5-coder:32b
    apiBase: http://localhost:11434/
    contextLength: 16384
    roles:
      - chat
      - edit

  - name: Qwen2.5-Coder 14B
    provider: ollama
    model: qwen2.5-coder:14b
    apiBase: http://localhost:11434/
    roles:
      - autocomplete
```

> **Note:** If Ollama is installed locally, it will conflict on port 11434.  
> Stop the local Ollama process before connecting:
>
> ```cmd
> taskkill /IM ollama.exe /F
> ```

#### ② Reload VS Code

```
Ctrl + Shift + P → Developer: Reload Window
```

If models appear in the Continue sidebar, the connection is successful.

#### ③ Configure project rules (optional)

Place a `.continue/rules.md` file in your project folder to automatically apply rules to every conversation in that project.  
This saves you from explaining the project context every time.

```
your-project/
├── .continue/
│   ├── config.yaml   ← project-specific model config (optional)
│   └── rules.md      ← project rules and context
├── src/
└── ...
```

Example `rules.md`:

```markdown
# Project Overview
A web application built with Java 21, Spring Boot 3, and PostgreSQL.

# Coding Conventions
- All public methods must have Javadoc
- Comments written in Japanese
- No commits without tests

# Response Language
Always respond in Japanese.
```

#### ④ Open the chat

Press `Ctrl + Shift + L` to open the Continue chat panel.  
If `Qwen2.5-Coder 32B` appears as a model option, you are connected.

---

## Stop and Start the Instance

**Always stop the instance when not in use (~$1.40/hour).**  
Storage costs (~$0.01/hour) still apply when stopped, but compute charges stop.

```cmd
rem Stop
aws ec2 stop-instances ^
  --instance-ids {instance-id} ^
  --region us-east-1 ^
  --profile {profile-name}
```

```cmd
rem Start again when needed
aws ec2 start-instances ^
  --instance-ids {instance-id} ^
  --region us-east-1 ^
  --profile {profile-name}
```

> Model data is stored on EBS (gp3 100GB) and is preserved when the instance is stopped.  
> **Terminating** the instance will delete all data. Stop and terminate are different operations.

---

## Delete the Stack

To remove all resources created by this template (EC2, VPC, IAM roles, etc.):

```cmd
aws cloudformation delete-stack ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {profile-name}

aws cloudformation wait stack-delete-complete ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {profile-name}
```

---

## Troubleshooting

### Model does not respond

The model is still loading. Wait about 5 minutes for the first response from Open WebUI.  
Check Ollama logs inside EC2:

```bash
sudo journalctl -u ollama -n 30
```

### `InsufficientInstanceCapacity` error

The AZ you specified has no available g5 capacity.  
Delete the stack, change `AvailabilityZone` to a different AZ, and redeploy.  
If no AZ in `ap-northeast-1` (Tokyo) has capacity, try `us-east-1` (N. Virginia).

**Delete the stack:**

```cmd
aws cloudformation delete-stack ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {profile-name}

aws cloudformation wait stack-delete-complete ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {profile-name}
```

### `vCPU limit of 0` error

The GPU instance quota is set to 0.  
Follow the steps in **"Setup > 3. Request a vCPU Quota Increase"**.  
Approval takes several hours to one business day.

### Port 11434 conflict with local Ollama

If Ollama is installed locally, it will respond on port 11434 before the port forward reaches EC2.

```cmd
rem Find the process using port 11434
netstat -ano | findstr :11434

rem Kill it by PID (e.g. PID 12345)
taskkill /PID 12345 /F
```

### `No models configured` in Continue

`name` and `version` fields are required in `config.yaml` (Continue v1.2+).  
Refer to the config example in the "Use with VS Code + Continue" section.  
Also, if both `config.json` and `config.yaml` exist, `config.json` takes priority. Delete whichever you are not using.

---

## CloudFormation Parameters

| Parameter | Default | Description |
|---|---|---|
| `PjName` | `llm-demo` | Prefix for all resource names |
| `Owner` | `your-name` | Value for the Owner tag on each resource |
| `InstanceType` | `g5.2xlarge` | EC2 instance type |
| `AmiId` | Auto-resolved via SSM | Deep Learning AMI (Ubuntu 22.04). No change needed. |
| `VpcCidr` | `10.0.0.0/16` | CIDR block for the VPC |
| `PublicSubnetCidr` | `10.0.1.0/24` | CIDR block for the public subnet |
| `AvailabilityZone` | `ap-northeast-1a` | AZ to launch the EC2 instance. Change if capacity is unavailable. |
| `VolumeSize` | `100` | EBS volume size in GB. 100GB is sufficient including model data. |

---

## Installed Components

| Component | Version | Purpose |
|---|---|---|
| Ollama | Latest | LLM server (model management and inference) |
| Qwen2.5-Coder 32B | Q4_K_M (~19GB) | Primary model for coding assistance |
| Qwen2.5-Coder 14B | Q4_K_M (~9GB) | Sub-model for fast tab autocomplete |
| Open WebUI | Latest | Browser-based chat UI |
| NVIDIA Container Toolkit | Latest | Enables GPU access from Docker containers |
| Docker | Latest | Container runtime for Open WebUI |