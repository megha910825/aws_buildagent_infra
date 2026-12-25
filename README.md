## Deploy from KodeKloud AWS Playground

Use the temporary AWS account and credentials provided by the active KodeKloud
playground. Do not substitute personal AWS keys or run `aws configure` unless
the playground specifically requires it. This Terraform configuration uses
`us-east-1`; use the same playground session and region throughout.

From the Terraform repository, review the plan before applying:

```bash
cd /home/megha/github/aws_buildagent_infra
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

If you already applied the stack in the current playground, do not apply it
again; continue with **Find the EC2 instance** below.

Terraform state is currently local; no S3 backend is configured. Keep
`terraform.tfstate` with the playground workspace. Do not run `terraform apply`
from a fresh workspace against resources already created by another state file.
No EC2 SSH key pair is needed: the instance has no public IP or inbound SSH
rule. Use Systems Manager Session Manager from the same playground credentials.

## Legacy setup reference (not required in KodeKloud)

The following AWS credential, SSH key, and S3 setup commands are not needed for
the KodeKloud deployment above. Creating the S3 bucket here does not configure
remote Terraform state.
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

export INSTANCE_ID=i-REPLACE_WITH_ID_FROM_OUTPUT

aws ec2 describe-instances --region us-east-1 \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].{State:State.Name,Subnet:SubnetId,PublicIP:PublicIpAddress,Profile:IamInstanceProfile.Arn}' \
  --output table
```
## Connect to the instance with Session Manager

```bash
aws ssm start-session \
  --region us-east-1 \
  --target "$INSTANCE_ID"
```

## Install and register the GitHub Actions runner

Terraform creates an Ubuntu 24.04 EC2 instance. Connect with Session Manager,
then run the framework bootstrap from the root of its cloned repository. The
bootstrap installs Docker, Ansible and its required collections, registers
the actual GitHub runner, and creates the `build-agent` service.

### 1. Install Git on the EC2 instance

In the Session Manager shell, verify the OS and install Git:

```bash
cat /etc/os-release
sudo apt-get update
sudo apt-get install -y git
```

Confirm the output identifies Ubuntu 24.04 before continuing.

### 2. Clone the bootstrap repository

Clone the framework repository. Its directory uses hyphens, not underscores:

```bash
sudo git clone https://github.com/megha910825/ci-agnostic-build-agent-framework.git \
  /opt/build-agent-bootstrap
```

For a private repository, use an approved authentication method. Do not put a
personal access token in the clone URL, shell history, this README, or Terraform
user data.

### 3. Check the repository contents

```bash
cd /opt/build-agent-bootstrap
ls -la
test -f scripts/bootstrap.sh
test -f ansible/playbook.yml
test -f ansible/inventory/hosts.yml
test -f scripts/health-check.py
```

The bootstrap script must be run from this repository root because it expects
these relative paths.

### 4. Run the bootstrap script

In GitHub, open the target repository or organization’s **Settings → Actions →
Runners → New self-hosted runner** page. Use its HTTPS runner scope URL and
generate a short-lived registration token immediately before running the
bootstrap. In the Session Manager shell:

```bash
cd /opt/build-agent-bootstrap
sudo bash scripts/bootstrap.sh
```

The script prompts for the runner scope URL and token without echoing the
token. Do not paste the token into a shell command or save it in Terraform,
user data, a repository, or a file. The default runner version is set in
`scripts/bootstrap.sh`; change it only to a currently supported GitHub runner
release.

### 5. Verify the result

```bash
sudo systemctl status docker --no-pager
sudo systemctl status build-agent --no-pager
sudo python3 scripts/health-check.py --ci github-actions
```

Also confirm the runner shows **Online** on the GitHub Runners settings page.
If a command fails, capture the first error and relevant Ansible task output.
Avoid repeatedly rerunning a partially completed registration process.
Only allow trusted workflows to run on this self-hosted runner; workflow code
can execute commands on the EC2 host.

### 6. Build the framework's Docker images (optional)

The framework's job examples refer to local images such as
`build-agent:python`. Build them on the instance before using those examples:

```bash
cd /opt/build-agent-bootstrap
sudo docker compose build
sudo docker images | grep build-agent
```

If jobs use an image hosted in a registry instead, publish the images there and
use the registry-qualified image name in the workflow.

## Runner registration and secrets

GitHub runner registration requires a short-lived token. Never place it in:
- Terraform code or `user_data`;
- Git repositories;
- command-line arguments or shell history;
- logs or unprotected files.

Use an approved secret-management approach with narrowly scoped access, or complete registration through a controlled manual process. Restrict which repositories and workflows can run on a self-hosted runner: a job can execute commands on the runner and may access resources available to it.

