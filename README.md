# Capstone IaC (CloudFormation)

`capstone.yaml` builds the RDS MySQL `countries` database, its Secrets Manager secret, the security groups, an internet-facing ALB across 2 AZs, a launch template based on Example-LT, and an Auto Scaling group with CPU target tracking in the private subnets. The lab's VPC, subnets, DB subnet group and IAM role are passed in as parameters.

## Before deploy

1. Look up the inputs (region `us-east-1`):
   ```bash
   aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock,Tags[?Key==`Name`].Value|[0]]' --output table
   aws ec2 describe-subnets --query 'Subnets[].[SubnetId,AvailabilityZone,CidrBlock,Tags[?Key==`Name`].Value|[0]]' --output table
   aws rds describe-db-subnet-groups --query 'DBSubnetGroups[].DBSubnetGroupName'
   aws ec2 describe-launch-template-versions --launch-template-name Example-LT --versions '$Latest'
   aws iam list-instance-profiles --query 'InstanceProfiles[].InstanceProfileName'
   ```

## Deploy
```bash
aws cloudformation deploy \
  --stack-name capstone \
  --template-file capstone.yaml \
  --parameter-overrides \
    VpcId=vpc-xxxx \
    PublicSubnetIds=subnet-aaaa,subnet-bbbb \
    AppSubnetIds=subnet-cccc,subnet-dddd \
    DbSubnetGroupName=<lab db subnet group> \
    AmiId=ami-xxxx \
    InstanceProfileName=<lab instance profile>
aws cloudformation describe-stacks --stack-name capstone --query 'Stacks[0].Outputs'
```
RDS takes about 10 minutes to create.

## Manual step: import the SQL dump
Not done in code (it is data, not infrastructure). Connect to one of the web servers with Session Manager (no SSH or key pair; they already have the dump file and are allowed through the DB security group):
```bash
aws ssm start-session --target <instance id from the capstone-web-asg group>
# or: EC2 console > instance > Connect > Session Manager
SECRET_ARN=$(aws cloudformation describe-stacks --stack-name capstone --query "Stacks[0].Outputs[?OutputKey=='DbSecretArn'].OutputValue" --output text)
SECRET=$(aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" --query SecretString --output text)
HOST=$(aws cloudformation describe-stacks --stack-name capstone --query "Stacks[0].Outputs[?OutputKey=='DbEndpoint'].OutputValue" --output text)
USER=$(echo "$SECRET" | jq -r .username); export MYSQL_PWD=$(echo "$SECRET" | jq -r .password)
mysql -h "$HOST" -u "$USER" countries < <path to>/Countrydatadump.sql   # creates table countrydata_final
```
Then open `WebsiteUrl` from the stack outputs and run a query.

Lab limitation: Session Manager needs the instance role to have `AmazonSSMManagedInstanceCore`. If the lab role lacks it, instances won't show in Fleet Manager and this step has to be done another way.

## Tear down
```bash
aws cloudformation delete-stack --stack-name capstone
aws cloudformation wait stack-delete-complete --stack-name capstone
```
The DB secret is managed by RDS (`rds!db-...`) and is removed along with the database.
