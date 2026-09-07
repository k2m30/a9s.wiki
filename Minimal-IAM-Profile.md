# Minimal IAM Profile for a9s

a9s claims to be read-only. This page shows you how to make AWS *enforce* that claim — so the policy stops any write call regardless of what the app does.

## Why Bother?

The `ReadOnlyAccess` managed policy sounds like a natural fit but has two problems:

1. **It's too permissive.** It grants read access to every AWS service, including ones you may not want a terminal tool touching (e.g., reading from DynamoDB tables with sensitive data, accessing AWS Config history).

2. **It's not enough.** Several API actions a9s actually needs are excluded from `ReadOnlyAccess` because AWS considers them sensitive: `secretsmanager:GetSecretValue`, `ssm:GetParameter`, log retrieval actions, and a few others.

A custom allow-list policy solves both: it grants exactly what a9s uses, and nothing more.

## The Policy

The policy below covers every API action across all 66 a9s resource types, their child views, the per-item enrich passes that run after each list, and the Cost Explorer screen. `internal/aws/interfaces.go` lists the top-level fetchers, but the enrich passes call further APIs that do not appear there — bucket posture, resource policies, instance and volume status, mount targets, snapshot attributes and the like — so auditing that file alone leaves gaps. It also pre-includes read actions for the next release's types (MWAA environments, Transfer Family, EC2 launch templates, VPC peering), so roles built from this page won't need another update when those ship.

Save this as `a9s-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ComputeReadOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes",
        "ec2:DescribeSnapshots",
        "ec2:DescribeImages",
        "ec2:DescribeAddresses",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeVpcs",
        "ec2:DescribeSubnets",
        "ec2:DescribeRouteTables",
        "ec2:DescribeNatGateways",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeTransitGateways",
        "ec2:DescribeVpcEndpoints",
        "ec2:DescribeNetworkInterfaces",
        "ec2:DescribeLaunchTemplates",
        "ec2:DescribeLaunchTemplateVersions",
        "ec2:DescribeVpcPeeringConnections",
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeScalingActivities",
        "elasticbeanstalk:DescribeEnvironments",
        "ec2:DescribeInstanceAttribute",
        "ec2:DescribeInstanceStatus",
        "ec2:DescribeVolumeStatus"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ContainersReadOnly",
      "Effect": "Allow",
      "Action": [
        "ecs:ListClusters",
        "ecs:DescribeClusters",
        "ecs:ListServices",
        "ecs:DescribeServices",
        "ecs:ListTasks",
        "ecs:DescribeTasks",
        "ecs:DescribeTaskDefinition",
        "eks:ListClusters",
        "eks:DescribeCluster",
        "eks:ListNodegroups",
        "eks:DescribeNodegroup",
        "lambda:ListFunctions",
        "lambda:ListEventSourceMappings",
        "lambda:GetFunction",
        "ecr:DescribeRepositories",
        "ecr:DescribeImages"
      ],
      "Resource": "*"
    },
    {
      "Sid": "StorageDatabaseReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:GetBucketNotificationConfiguration",
        "rds:DescribeDBInstances",
        "rds:DescribeDBSnapshots",
        "rds:DescribeDBClusters",
        "rds:DescribeDBClusterSnapshots",
        "rds:DescribeEvents",
        "elasticache:DescribeCacheClusters",
        "dynamodb:ListTables",
        "dynamodb:DescribeTable",
        "redshift:DescribeClusters",
        "es:ListDomainNames",
        "es:DescribeDomains",
        "elasticfilesystem:DescribeFileSystems",
        "s3:GetBucketPublicAccessBlock",
        "dynamodb:GetResourcePolicy",
        "elasticache:DescribeReplicationGroups",
        "elasticfilesystem:DescribeBackupPolicy",
        "elasticfilesystem:DescribeFileSystemPolicy",
        "elasticfilesystem:DescribeMountTargets",
        "rds:DescribeDBSnapshotAttributes",
        "rds:DescribePendingMaintenanceActions"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SecretsConfigReadOnly",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:ListSecrets",
        "secretsmanager:GetSecretValue",
        "ssm:DescribeParameters",
        "ssm:GetParameter",
        "kms:ListKeys",
        "kms:DescribeKey",
        "kms:ListAliases",
        "secretsmanager:GetResourcePolicy"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NetworkingCDNReadOnly",
      "Effect": "Allow",
      "Action": [
        "elasticloadbalancing:DescribeLoadBalancers",
        "elasticloadbalancing:DescribeTargetGroups",
        "elasticloadbalancing:DescribeTargetHealth",
        "elasticloadbalancing:DescribeListeners",
        "elasticloadbalancing:DescribeRules",
        "route53:ListHostedZones",
        "route53:ListResourceRecordSets",
        "cloudfront:ListDistributions",
        "acm:ListCertificates",
        "elasticloadbalancing:DescribeLoadBalancerAttributes",
        "route53:GetHostedZone"
      ],
      "Resource": "*"
    },
    {
      "Sid": "APIGatewayReadOnly",
      "Effect": "Allow",
      "Action": [
        "apigateway:GET"
      ],
      "Resource": [
        "arn:aws:apigateway:*::/apis*",
        "arn:aws:apigateway:*::/restapis*"
      ]
    },
    {
      "Sid": "MonitoringReadOnly",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:DescribeAlarms",
        "cloudwatch:DescribeAlarmHistory",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:FilterLogEvents",
        "cloudtrail:DescribeTrails",
        "cloudtrail:LookupEvents"
      ],
      "Resource": "*"
    },
    {
      "Sid": "MessagingReadOnly",
      "Effect": "Allow",
      "Action": [
        "sqs:ListQueues",
        "sqs:GetQueueAttributes",
        "sns:ListTopics",
        "sns:ListSubscriptions",
        "sns:ListSubscriptionsByTopic",
        "events:ListRules",
        "events:ListTargetsByRule",
        "kinesis:ListStreams",
        "kafka:ListClustersV2",
        "states:ListStateMachines",
        "states:ListExecutions",
        "states:GetExecutionHistory"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SecurityIAMReadOnly",
      "Effect": "Allow",
      "Action": [
        "iam:ListRoles",
        "iam:ListPolicies",
        "iam:ListUsers",
        "iam:ListGroups",
        "iam:GetGroup",
        "iam:ListAttachedRolePolicies",
        "iam:ListRolePolicies",
        "iam:ListAccountAliases",
        "wafv2:ListWebACLs",
        "sts:GetCallerIdentity"
      ],
      "Resource": "*"
    },
    {
      "Sid": "CICDDataReadOnly",
      "Effect": "Allow",
      "Action": [
        "cloudformation:ListStacks",
        "cloudformation:DescribeStacks",
        "cloudformation:DescribeStackEvents",
        "cloudformation:ListStackResources",
        "codebuild:ListProjects",
        "codebuild:BatchGetProjects",
        "codebuild:ListBuildsForProject",
        "codebuild:BatchGetBuilds",
        "codepipeline:ListPipelines",
        "codepipeline:GetPipelineState",
        "codeartifact:ListRepositories",
        "glue:GetJobs",
        "glue:GetJobRuns",
        "athena:ListWorkGroups",
        "backup:ListBackupPlans",
        "ses:ListEmailIdentities",
        "backup:ListBackupJobs",
        "ses:GetAccount"
      ],
      "Resource": "*"
    },
    {
      "Sid": "CostExplorerReadOnly",
      "Effect": "Allow",
      "Action": [
        "ce:GetCostAndUsage",
        "ce:GetCostAndUsageWithResources",
        "ce:GetAnomalies",
        "ce:GetDimensionValues"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AirflowReadOnly",
      "Effect": "Allow",
      "Action": [
        "airflow:ListEnvironments",
        "airflow:GetEnvironment"
      ],
      "Resource": "*"
    },
    {
      "Sid": "TransferReadOnly",
      "Effect": "Allow",
      "Action": [
        "transfer:ListServers",
        "transfer:DescribeServer",
        "transfer:ListAgreements",
        "transfer:DescribeAgreement",
        "transfer:ListProfiles",
        "transfer:DescribeProfile",
        "transfer:ListCertificates",
        "transfer:DescribeCertificate"
      ],
      "Resource": "*"
    }
  ]
}
```

## Setup: AWS CLI

### Step 1 — Create the IAM policy

```bash
aws iam create-policy \
  --policy-name a9s-readonly \
  --policy-document file://a9s-policy.json \
  --description "Minimal read-only policy for a9s — covers all 66 resource types + Cost Explorer"
```

Note the `PolicyArn` in the output (e.g., `arn:aws:iam::123456789012:policy/a9s-readonly`).

### Step 2 — Create the trust policy

Replace `YOUR_ACCOUNT_ID` and `YOUR_USER_NAME` with your values:

```bash
cat > a9s-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::YOUR_ACCOUNT_ID:user/YOUR_USER_NAME"
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {
        "sts:ExternalId": "a9s-readonly"
      }
    }
  }]
}
EOF
```

### Step 3 — Create the role

```bash
aws iam create-role \
  --role-name a9s-readonly \
  --assume-role-policy-document file://a9s-trust.json \
  --description "Read-only role for a9s terminal UI"
```

### Step 4 — Attach the policy

```bash
aws iam attach-role-policy \
  --role-name a9s-readonly \
  --policy-arn arn:aws:iam::YOUR_ACCOUNT_ID:policy/a9s-readonly
```

### Step 5 — Configure the profile

Add to `~/.aws/config`:

```ini
[profile a9s]
role_arn = arn:aws:iam::YOUR_ACCOUNT_ID:role/a9s-readonly
source_profile = default
external_id = a9s-readonly
region = us-east-1
```

### Step 6 — Launch a9s

```bash
a9s --profile a9s
```

Or set it as default for the session:

```bash
export AWS_PROFILE=a9s
a9s
```

## Setup: Terraform

```hcl
data "aws_caller_identity" "current" {}

resource "aws_iam_policy" "a9s_readonly" {
  name        = "a9s-readonly"
  description = "Minimal read-only policy for a9s — covers all 66 resource types + Cost Explorer"
  policy      = file("${path.module}/a9s-policy.json")
}

resource "aws_iam_role" "a9s_readonly" {
  name        = "a9s-readonly"
  description = "Read-only role for a9s terminal UI"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:user/YOUR_USER_NAME" }
      Action    = "sts:AssumeRole"
      Condition = { StringEquals = { "sts:ExternalId" = "a9s-readonly" } }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "a9s_readonly" {
  role       = aws_iam_role.a9s_readonly.name
  policy_arn = aws_iam_policy.a9s_readonly.arn
}

output "role_arn" {
  value = aws_iam_role.a9s_readonly.arn
}
```

Save the policy JSON alongside this as `a9s-policy.json` and run:

```bash
terraform init
terraform apply
```

Then add the role ARN output to `~/.aws/config` as shown in Step 5 above.

## Troubleshooting

**"AccessDenied" on a specific resource type** — that resource type uses an API action not in the policy. The error names the action verbatim (`is not authorized to perform: <service>:<Action>`); add that. Enrich failures are reported per resource type in the status line and name the action the same way.

**"AccessDenied" when browsing S3 objects** — the IAM action behind the ListObjectsV2 API call is `s3:ListBucket`, not `s3:ListObjectsV2`, and the one behind ListBuckets is `s3:ListAllMyBuckets`. Both are granted on `*` above. If you scope S3 actions to specific bucket ARNs, add the bucket to the resource list.

**Role assumption fails** — verify your `source_profile` has `sts:AssumeRole` permission for the `a9s-readonly` role ARN.

**Policy exceeds the size limit** — a managed policy is capped at 6,144 characters and an inline role policy at 10,240. The policy above is 4,960 minified, so it fits either. If you add regional or account-specific resource ARNs, watch for size growth.

## Keeping the Policy Up to Date

When a new a9s release adds a resource type, the new fetcher will have a corresponding interface in `internal/aws/interfaces.go`. Check the release notes or run:

```bash
git log --oneline --grep="feat:" | head -10
```

Then audit `internal/aws/interfaces.go` for new interface types and add any new actions to your policy. Run a9s against the role afterwards and read the status line: the enrich passes call APIs that are not in that file, and each failure names the action it needs.
