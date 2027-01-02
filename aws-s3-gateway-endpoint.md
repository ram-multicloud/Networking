# S3 Gateway Endpoint: AWS Console Steps (us-east-1)

**Goal:** a private EC2 instance reaches S3 without an Internet Gateway or NAT Gateway.

Before you start, select **N. Virginia (us-east-1)** at the top right of the console. Console labels can differ slightly as AWS updates its screens.

The EC2 instance and S3 storage may be billed, so finish with the cleanup.

## Step 1: Create the VPC

1. Open **VPC > Your VPCs > Create VPC**.
2. Choose **VPC only**.
3. Name: `lab-vpc`. IPv4 CIDR: `10.0.0.0/16`.
4. Click **Create VPC**.
5. Select **Actions > Edit VPC settings**, enable **DNS hostnames** and save.

## Step 2: Create the private subnet

1. **VPC > Subnets > Create subnet**.
2. VPC: `lab-vpc`. Name: `lab-private-subnet`.
3. Availability Zone: `us-east-1a`. CIDR: `10.0.1.0/24`.
4. Click **Create subnet**.

## Step 3: Create the route table

1. **VPC > Route tables > Create route table**.
2. Name: `lab-private-rt`. VPC: `lab-vpc`.
3. Open **Subnet associations > Edit subnet associations**.
4. Select `lab-private-subnet` and save.

Do not add any route. Only the `local` route should be there.

## Step 4: Create two security groups

**VPC > Security groups > Create security group**, with VPC `lab-vpc` for both.

| Name | Inbound rule | Outbound rule |
|---|---|---|
| `lab-eice-sg` | None | Keep default (all traffic) |
| `lab-ec2-sg` | SSH, port 22, source = `lab-eice-sg` | Keep default (all traffic) |

## Step 5: Create the EC2 Instance Connect Endpoint (for login)

1. **VPC > Endpoints > Create endpoint**.
2. Name: `lab-eice`. Type: **EC2 Instance Connect Endpoint**.
3. VPC: `lab-vpc`. Security group: `lab-eice-sg`. Subnet: `lab-private-subnet`.
4. Create it and wait until the status is **Available**.

## Step 6: Create the S3 bucket

1. **S3 > Create bucket**.
2. Region: `us-east-1`.
3. Name: `vpce-lab-<your-account-id>-use1` (must be globally unique).
4. Keep **Block all public access** on and create the bucket.

## Step 7: Create the IAM role

1. **IAM > Roles > Create role**.
2. Trusted entity: **AWS service**. Use case: **EC2**.
3. Skip the permission policies. Name: `lab-ec2-s3-role`. Create the role.
4. Open the role, then **Add permissions > Create inline policy > JSON**.
5. Paste this, replacing `YOUR-BUCKET` in both places:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListAllMyBuckets", "Resource": "*" },
    { "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET" },
    { "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::YOUR-BUCKET/*" }
  ]
}
```

6. Policy name: `lab-s3-access`. Create the policy.

## Step 8: Launch the EC2 instance

1. **EC2 > Instances > Launch instances**.
2. Name: `lab-private-ec2`. AMI: **Amazon Linux 2023**. Type: `t3.micro`.
3. Key pair: **Proceed without a key pair**.
4. **Network settings > Edit:**
   - VPC: `lab-vpc`
   - Subnet: `lab-private-subnet`
   - Auto-assign public IP: **Disable**
   - Select existing security group: `lab-ec2-sg`
5. **Advanced details > IAM instance profile:** `lab-ec2-s3-role`.
6. Launch and wait for the status checks to pass.

## Step 9: Test BEFORE the gateway endpoint (should fail)

1. Select the instance and click **Connect**.
2. Open the **EC2 Instance Connect** tab.
3. Choose the private IP / Instance Connect Endpoint option, select `lab-eice`, user `ec2-user`, and connect.

Run:

```bash
export AWS_DEFAULT_REGION=us-east-1
AWS_MAX_ATTEMPTS=1 aws s3 ls --cli-connect-timeout 10
```

**Expected:** connection timeout.

## Step 10: Create the S3 gateway endpoint

1. **VPC > Endpoints > Create endpoint**.
2. Name: `lab-s3-gw`. Type: **AWS services**.
3. Search `s3` and select `com.amazonaws.us-east-1.s3` with **Type = Gateway**.
4. VPC: `lab-vpc`.
5. Route tables: select `lab-private-rt`.
6. Policy: **Full access**. Create the endpoint.
7. **Copy the endpoint ID** (`vpce-...`).

Verify under **Route tables > lab-private-rt > Routes**: a `pl-...` destination now targets `vpce-...`.

## Step 11: Validate from EC2 (should succeed)

Run on the instance, replacing `YOUR-BUCKET`:

```bash
export AWS_DEFAULT_REGION=us-east-1
aws s3 ls
echo "hello through the gateway endpoint" > test.txt
aws s3 cp test.txt s3://YOUR-BUCKET/
aws s3 ls s3://YOUR-BUCKET/
aws s3 cp s3://YOUR-BUCKET/test.txt downloaded.txt
cat downloaded.txt
curl -I --connect-timeout 10 https://example.com
```

**Expected:** the S3 commands work and `curl` times out, so there is still no internet access.

## Step 12: Prove the traffic uses the endpoint

1. **S3 > your bucket > Permissions > Bucket policy > Edit**.
2. Paste this, replacing `YOUR-BUCKET` and the endpoint ID:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "OnlyThroughVpce",
    "Effect": "Deny",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::YOUR-BUCKET/*",
    "Condition": {
      "StringNotEquals": { "aws:sourceVpce": "vpce-XXXXXXXX" }
    }
  }]
}
```

3. Save, then test:
   - **Console:** select `test.txt` and click **Download**. It should show Access Denied.
   - **EC2:** `aws s3 cp s3://YOUR-BUCKET/test.txt again.txt` should succeed.

## Troubleshooting

| Problem | Check |
|---|---|
| Timeout after Step 10 | `lab-private-rt` is associated with the subnet and selected on the endpoint |
| Access Denied on EC2 | IAM role is attached; bucket name and endpoint ID are correct |
| Unable to locate credentials | Instance profile `lab-ec2-s3-role` is attached |
| Cannot connect to EC2 | Endpoint is Available; `lab-ec2-sg` allows port 22 from `lab-eice-sg` |

## Cleanup (in this order)

1. **EC2:** terminate `lab-private-ec2`.
2. **VPC > Endpoints:** delete `lab-s3-gw` and `lab-eice`, and wait until they are gone.
3. **S3:** delete the bucket policy, then **Empty** and **Delete** the bucket.
4. **IAM:** delete `lab-ec2-s3-role`.
5. **VPC:** delete `lab-ec2-sg`, then `lab-eice-sg`, the subnet, the route table and `lab-vpc`.
