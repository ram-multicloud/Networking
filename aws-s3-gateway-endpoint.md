# AWS Gateway Endpoint for S3: Step by Step with EC2 Validation

## 1. What is it?

A **Gateway VPC Endpoint** lets resources in your VPC reach Amazon S3 over the AWS network, without an Internet Gateway, NAT Gateway or public IP.

It works through **routing**. You attach the endpoint to a route table, and AWS adds a route whose destination is the S3 **prefix list** (`pl-xxxx`) and whose target is the endpoint (`vpce-xxxx`).

| Feature | Gateway endpoint | Interface endpoint (PrivateLink) |
|---|---|---|
| Services | S3 and DynamoDB | Most AWS services, including S3 |
| How it works | Route table entry | Network interface with a private IP |
| Cost | No charge | Hourly plus per GB |
| Use from on-premises or peered VPC | No | Yes |
| Security group | Not attached to the endpoint | Attached to the endpoint |

## 2. Lab architecture

```
Region: ap-south-1
+------------------- VPC 10.0.0.0/16 --------------------+
|  Private subnet 10.0.1.0/24                            |
|                                                        |
|  EC2 Instance        --->  EC2 (no public IP)          |      +-----------+
|  Connect Endpoint    SSH        |                      |      |           |
|                                 v                      |      | S3 bucket |
|                       Private route table              |      |           |
|                       10.0.0.0/16 -> local             |      +-----------+
|                       pl-xxxx     -> vpce-xxxx --------|----------^
+--------------------------------------------------------+
        No Internet Gateway. No NAT Gateway.
```

**Prerequisites:** an AWS account with permission for EC2, VPC, IAM and S3. Run the commands in **AWS CloudShell** (region Mumbai, `ap-south-1`), in one session so the variables stay set.

**Cost:** the EC2 instance and S3 storage may be billed. Do the cleanup in Step 11.

## 3. Step 1: Set variables

```bash
export AWS_DEFAULT_REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=vpce-lab-$ACCOUNT_ID-aps1
ROLE=vpce-lab-ec2-role
```

## 4. Step 2: Create the VPC, subnet and route table

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

SUBNET_ID=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 --availability-zone ap-south-1a \
  --query Subnet.SubnetId --output text)

RT_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $SUBNET_ID
```

Console: **VPC > Create VPC**, then **Subnets** and **Route tables**.

## 5. Step 3: Create security groups and the connect endpoint

The instance has no public IP, so we log in through an **EC2 Instance Connect Endpoint**. This is only for SSH and is separate from the S3 endpoint.

```bash
EICE_SG=$(aws ec2 create-security-group --group-name vpce-lab-eice \
  --description "Instance Connect Endpoint" --vpc-id $VPC_ID \
  --query GroupId --output text)

EC2_SG=$(aws ec2 create-security-group --group-name vpce-lab-ec2 \
  --description "Lab EC2" --vpc-id $VPC_ID \
  --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $EC2_SG \
  --protocol tcp --port 22 --source-group $EICE_SG

EICE_ID=$(aws ec2 create-instance-connect-endpoint \
  --subnet-id $SUBNET_ID --security-group-ids $EICE_SG \
  --query InstanceConnectEndpoint.InstanceConnectEndpointId --output text)
```

The default outbound rule (allow all) stays in place on both groups.

## 6. Step 4: Create the S3 bucket and IAM role

The endpoint gives the **network path**. IAM gives the **permission**. You need both.

```bash
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=ap-south-1

cat > trust.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
 "Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF

cat > s3-access.json <<EOF
{"Version":"2012-10-17","Statement":[
 {"Effect":"Allow","Action":"s3:ListAllMyBuckets","Resource":"*"},
 {"Effect":"Allow","Action":"s3:ListBucket","Resource":"arn:aws:s3:::$BUCKET"},
 {"Effect":"Allow","Action":["s3:GetObject","s3:PutObject","s3:DeleteObject"],
  "Resource":"arn:aws:s3:::$BUCKET/*"}
]}
EOF

aws iam create-role --role-name $ROLE \
  --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name $ROLE \
  --policy-name s3-lab --policy-document file://s3-access.json
aws iam create-instance-profile --instance-profile-name $ROLE
aws iam add-role-to-instance-profile \
  --instance-profile-name $ROLE --role-name $ROLE
sleep 15   # let IAM changes propagate
```

## 7. Step 5: Launch the EC2 instance

```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID \
  --instance-type t3.micro --subnet-id $SUBNET_ID \
  --security-group-ids $EC2_SG --no-associate-public-ip-address \
  --iam-instance-profile Name=$ROLE \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID

# Repeat until this prints create-complete
aws ec2 describe-instance-connect-endpoints \
  --instance-connect-endpoint-ids $EICE_ID \
  --query 'InstanceConnectEndpoints[0].State' --output text

echo "Bucket name: $BUCKET"
```

## 8. Step 6: Test BEFORE creating the gateway endpoint (should fail)

Connect to the instance:

```bash
aws ec2-instance-connect ssh --instance-id $INSTANCE_ID --connection-type eice
```

Console alternative: **EC2 > Instances > Connect > EC2 Instance Connect**, and choose the private IP option with your endpoint.

On the **EC2 instance**:

```bash
export AWS_DEFAULT_REGION=ap-south-1
AWS_MAX_ATTEMPTS=1 aws s3 ls --cli-connect-timeout 10
```

**Expected:** a connection timeout. There is no route to S3.

Type `exit` to return to CloudShell.

## 9. Step 7: Create the S3 gateway endpoint

```bash
VPCE_ID=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 \
  --route-table-ids $RT_ID \
  --query VpcEndpoint.VpcEndpointId --output text)
echo $VPCE_ID
```

Console:

1. Open **VPC > Endpoints > Create endpoint**.
2. Choose **AWS services**.
3. Search for `s3` and select `com.amazonaws.ap-south-1.s3` with **Type = Gateway**.
4. Select the lab VPC and the **private route table**.
5. Keep **Full access** as the policy and create the endpoint.

Check the route that was added:

```bash
aws ec2 describe-route-tables --route-table-ids $RT_ID \
  --query 'RouteTables[0].Routes' --output table
```

**Expected:** two routes, `10.0.0.0/16 -> local` and `pl-xxxx -> vpce-xxxx`.

## 10. Step 8: Validate from EC2 (should succeed)

Connect again with the command in Step 6, then run on the instance:

```bash
export AWS_DEFAULT_REGION=ap-south-1
BUCKET=<paste-your-bucket-name>

aws s3 ls
echo "hello through the gateway endpoint" > test.txt
aws s3 cp test.txt s3://$BUCKET/
aws s3 ls s3://$BUCKET/
aws s3 cp s3://$BUCKET/test.txt downloaded.txt
cat downloaded.txt
```

Confirm there is still no general internet access:

```bash
curl -I --connect-timeout 10 https://example.com
```

**Expected:** S3 commands work, and `curl` times out.

> `nslookup s3.ap-south-1.amazonaws.com` still returns public IP addresses. This is normal. The route table, not DNS, sends the traffic to the endpoint.

## 11. Step 9: Prove the traffic uses the endpoint

Add a bucket policy that denies upload and download unless the request comes through your endpoint. In **CloudShell**:

```bash
cat > bucket-policy.json <<EOF
{"Version":"2012-10-17","Statement":[{
 "Sid":"OnlyThroughVpce","Effect":"Deny","Principal":"*",
 "Action":["s3:GetObject","s3:PutObject"],
 "Resource":"arn:aws:s3:::$BUCKET/*",
 "Condition":{"StringNotEquals":{"aws:sourceVpce":"$VPCE_ID"}}
}]}
EOF

aws s3api put-bucket-policy --bucket $BUCKET --policy file://bucket-policy.json
aws s3 cp s3://$BUCKET/test.txt from-cloudshell.txt
```

| Where you run the download | Expected result |
|---|---|
| CloudShell (outside the VPC) | Fails with 403 Forbidden |
| EC2 (through the endpoint) | Succeeds |

## 12. Step 10 (optional): Restrict with an endpoint policy

An endpoint policy limits what can be reached **through the endpoint**.

```bash
cat > endpoint-policy.json <<EOF
{"Version":"2012-10-17","Statement":[{
 "Effect":"Allow","Principal":"*","Action":"s3:*",
 "Resource":["arn:aws:s3:::$BUCKET","arn:aws:s3:::$BUCKET/*"]
}]}
EOF

aws ec2 modify-vpc-endpoint --vpc-endpoint-id $VPCE_ID \
  --policy-document file://endpoint-policy.json
```

Wait a minute, then on EC2:

- `aws s3 ls s3://$BUCKET/` succeeds.
- `aws s3 ls` fails with AccessDenied, because listing all buckets is no longer allowed by the endpoint.

> This policy also blocks Amazon Linux package repositories, which are hosted in S3, so `dnf` will fail. Add them to the policy in real environments.

Restore full access:

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $VPCE_ID --reset-policy
```

## 13. Troubleshooting

| Problem | Check |
|---|---|
| S3 command times out | Endpoint is on the route table of **this** subnet; security group and network ACL allow HTTPS out and return traffic |
| Access Denied / 403 | IAM role, bucket policy and endpoint policy |
| Unable to locate credentials | Instance profile is attached to the EC2 instance |
| Works for one bucket, times out for another | The other bucket is in a different region; gateway endpoints cover the same region only |
| `aws sts get-caller-identity` times out on EC2 | Expected. STS is not S3 and has no route in this lab |
| Cannot SSH | Connect endpoint is `create-complete`; EC2 group allows port 22 from its group |

## 14. Step 11: Cleanup

Run in **CloudShell**. These commands permanently delete the lab resources.

```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

aws ec2 delete-instance-connect-endpoint --instance-connect-endpoint-id $EICE_ID
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_ID

aws s3api delete-bucket-policy --bucket $BUCKET
aws s3 rb s3://$BUCKET --force

aws iam remove-role-from-instance-profile \
  --instance-profile-name $ROLE --role-name $ROLE
aws iam delete-instance-profile --instance-profile-name $ROLE
aws iam delete-role-policy --role-name $ROLE --policy-name s3-lab
aws iam delete-role --role-name $ROLE
```

Wait a few minutes until the connect endpoint is fully deleted, then:

```bash
aws ec2 delete-security-group --group-id $EC2_SG
aws ec2 delete-security-group --group-id $EICE_SG
aws ec2 delete-subnet --subnet-id $SUBNET_ID
aws ec2 delete-route-table --route-table-id $RT_ID
aws ec2 delete-vpc --vpc-id $VPC_ID
```

## 15. Summary

| Test | Result |
|---|---|
| S3 access before the endpoint | Timeout |
| S3 access after the endpoint | Success |
| Internet access from EC2 | Still blocked |
| Download from outside the VPC with the bucket policy | Denied |
