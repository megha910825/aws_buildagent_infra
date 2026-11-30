## Commands to run before building any infra
```bash
terraform version # to check if terraform is installed or not
aws --version # to check if we can work with aws cli or aws cli is installed or not
aws sts get-caller-identity # The get-caller-identity command displays information about the IAM identity used to authenticate the request. The caller is an IAM user.

```
if terraform is not installed, here is the process to install terraform
### command to install terraform
```bash
curl -fsSL https://releases.hashicorp.com/terraform/1.7.5/terraform_1.7.5_linux_amd64.zip -o terraform.zip
unzip terraform.zip
sudo mv terraform /usr/local/bin/
terraform version
```
### command to configure aws region
```bash
aws configure get region
aws configure set region us-east-1
aws configure get region
```

### command to Check existing VPCs
```bash
aws ec2 describe-vpcs --query 'Vpcs[*].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault}' --output table
```
### command to Check available EC2 key pairs & generate one if not exists
```bash
aws ec2 describe-key-pairs --query 'KeyPairs[*].KeyName' --output table
mkdir -p ~/.ssh
# Now create the key pair
aws ec2 create-key-pair     --key-name build-agent-key     --query 'KeyMaterial'     --output text > ~/.ssh/build-agent-key.pem
# Set correct permissions
chmod 400 ~/.ssh/build-agent-key.pem
# Verify
aws ec2 describe-key-pairs --query 'KeyPairs[*].KeyName' --output table
aws s3api create-bucket     --bucket terraform-state-build-agent-471112794818     --region us-east-1
```
### command to enable Enable versioning & encryption
```bash
aws s3api put-bucket-versioning     --bucket terraform-state-build-agent-471112794818     --versioning-configuration Status=Enabled
# Enable encryption
aws s3api put-bucket-encryption     --bucket terraform-state-build-agent-471112794818     --server-side-encryption-configuration '{
"Rules": [{
"ApplyServerSideEncryptionByDefault": {
    "SSEAlgorithm": "AES256"
}
}]
}'
aws s3 ls | grep terraform-state
aws s3api get-bucket-versioning --bucket terraform-state-build-agent-471112794818
aws s3api get-bucket-encryption --bucket terraform-state-build-agent-471112794818
```

## check ec2 instance is registered and online
```bash
aws sts get-caller-identity
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=tag:Name,Values=ba-build-agent" "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].{ID:InstanceId,AMI:ImageId,Profile:IamInstanceProfile.Arn}' \
  --output table

aws ec2 describe-instances --region us-east-1 \
  --instance-ids i-0744e5f3b6a997702 \
  --query 'Reservations[0].Instances[0].{State:State.Name,Subnet:SubnetId,PublicIP:PublicIpAddress,Profile:IamInstanceProfile.Arn}' \
  --output table
```
## Connect to the instance with Session Manager

```bash
aws ssm start-session \
  --region us-east-1 \
  --target "$INSTANCE_ID"
```

## Run the Project 1 bootstrap script

The bootstrap script uses relative paths such as `ansible/playbook.yml` and `scripts/health-check.py`. Therefore, run it from the root of the cloned bootstrap repository.

### 1. Install Git on the EC2 instance

In the Session Manager shell:

```bash
sudo apt-get update
sudo apt-get install -y git
```

### 2. Clone the bootstrap repository

Replace the URL with the repository’s HTTPS clone URL:

```bash
sudo git clone https://github.com/OWNER/BOOTSTRAP-REPOSITORY.git \
  /opt/build-agent-bootstrap
```

For a private repository, use an approved authentication method. Do not put a personal access token in the clone URL, shell history, this README, or Terraform user data.

### 3. Check the repository contents

```bash
cd /opt/build-agent-bootstrap
ls -la
```

Confirm it contains at least:

```text
bootstrap.sh
ansible/playbook.yml
ansible/roles/
scripts/health-check.py
```

The exact role and script paths should match the bootstrap script.

### 4. Run the bootstrap script

Run it from the repository root:

```bash
cd /opt/build-agent-bootstrap

sudo env \
  CI_SYSTEM=github-actions \
  AGENT_VERSION=2.311.0 \
  WORK_DIR=/opt/build-agent \
  bash ./bootstrap.sh
```

The script checks for Docker, Python, and Ansible, then runs the Ansible playbook. The playbook and all roles must support the EC2 operating system (Ubuntu in this configuration).

> The example version is the value currently set in the script. Verify it is still supported before using it. Do not assume the script successfully registers a GitHub runner: confirm that the `agent-setup` role implements registration.

### 5. Verify the result

Check the service if the role creates a systemd service named `build-agent`:

```bash
sudo systemctl status build-agent --no-pager
```

Run the project health check:

```bash
cd /opt/build-agent-bootstrap
sudo python3 scripts/health-check.py --ci github-actions
```

If a command fails, capture the first error and relevant Ansible task output. Avoid repeatedly rerunning a partially completed registration process.

## Runner registration and secrets

GitHub runner registration requires a short-lived token. Never place it in:
- Terraform code or `user_data`;
- Git repositories;
- command-line arguments or shell history;
- logs or unprotected files.

Use an approved secret-management approach with narrowly scoped access, or complete registration through a controlled manual process. Restrict which repositories and workflows can run on a self-hosted runner: a job can execute commands on the runner and may access resources available to it.

