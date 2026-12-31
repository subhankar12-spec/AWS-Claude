# Production-Grade AWS EKS DevOps Platform
## End-to-end reference implementation: AWS Console + Terraform + GitHub Actions

> **Status:** Detailed implementation guide and reference solution. Treat the Terraform as a version-pinned baseline that must be validated in a sandbox account and adapted to your organization before production use. AWS service APIs, Terraform providers, Kubernetes add-ons, and GitHub Actions evolve; always run `terraform validate`, `terraform plan`, integration tests, and a security review before applying.

---

## 1. What we are building

A production-style, internet-facing application platform on Amazon EKS in **three Availability Zones**. The project demonstrates the infrastructure, delivery, security, observability, backup, audit, and operational controls expected in a serious DevOps environment.

The repository supplied for this project is [AWS-Claude](https://github.com/subhankar12-spec/AWS-Claude). It contains individual AWS service learning documents, including IAM, VPC, EC2, ECR, EKS, CloudWatch, CloudTrail, Systems Manager, KMS, Route 53, ACM, CloudFront, RDS/Aurora, DynamoDB, ElastiCache, SQS/SNS, EventBridge, Lambda, API Gateway, Secrets Manager, AWS Backup, Organizations/Control Tower, WAF and Shield. This guide turns the relevant pieces into **one integrated platform**, rather than deploying every service simply because it exists in the repository.

### Target outcomes

- Three-AZ VPC with public, private application, and isolated data subnets.
- Private EKS worker nodes; no public SSH access.
- Managed EKS control plane with private API endpoint and controlled administrative access.
- Managed node groups across AZs, autoscaling, pod disruption budgets, topology spread, and health probes.
- Amazon ECR with immutable tags, encryption, lifecycle policy, and vulnerability scanning.
- GitHub Actions using OIDC federation (no long-lived AWS access keys).
- AWS Load Balancer Controller, ALB ingress, Route 53, ACM, CloudFront, and AWS WAF.
- KMS encryption, Secrets Manager, EKS Pod Identity/IRSA where required, and least-privilege IAM.
- CloudTrail, EKS control-plane audit logs, VPC Flow Logs, AWS Config, GuardDuty, Security Hub, and centralized log retention.
- CloudWatch metrics, logs, alarms, dashboards, Container Insights, and optional Prometheus/Grafana.
- RDS Multi-AZ database, ElastiCache, S3, SQS/SNS, and EventBridge as realistic application dependencies.
- Backup, restore testing, deployment rollback, incident response, and disaster-recovery runbooks.

## 2. Architecture decisions (and what is deliberately not included)

A real production platform is not a checklist of every AWS product. Each service needs an owner, threat model, failure mode, and operational purpose. This project includes a broad set of relevant services but separates the **core platform** from **application-dependent extensions**.

| Area | Selected service | Why it belongs |
|---|---|---|
| DNS | Route 53 | Public hosted zone, application alias, health checks if needed |
| CDN / edge | CloudFront | TLS edge, caching of static content, global edge network, origin protection |
| TLS | ACM | CloudFront viewer certificate in `us-east-1`; ALB origin certificate in workload Region |
| Edge security | AWS WAF; Shield Standard | Managed web rules/rate limits; baseline DDoS protection |
| Network | VPC, subnets, route tables, IGW, NAT Gateway, VPC endpoints | Segmentation and controlled egress |
| Kubernetes | EKS | Managed Kubernetes control plane |
| Compute | EC2 managed node groups; optional Karpenter | Worker capacity and autoscaling |
| Registry | ECR | Private container image storage and scanning |
| Load balancing | ALB via AWS Load Balancer Controller | Layer-7 ingress, health checks, TLS |
| Identity | IAM, EKS access entries, Pod Identity/IRSA, GitHub OIDC | Human, workload, and CI identities |
| Secrets / keys | Secrets Manager, KMS | Secret lifecycle and encryption |
| Audit | CloudTrail, EKS control-plane logs, Config | API activity, Kubernetes audit, configuration history |
| Threat detection | GuardDuty, Security Hub, Inspector | Threat findings, posture checks, image/host vulnerability visibility |
| Observability | CloudWatch, Container Insights, ADOT/X-Ray (optional) | Metrics, logs, traces, alarms |
| Database | RDS PostgreSQL Multi-AZ | Stateful relational data |
| Cache | ElastiCache Redis/Valkey | Optional cache/session/rate-limit use cases |
| Object storage | S3 | Static uploads, artifacts, logs, backups |
| Async processing | SQS, SNS, EventBridge | Durable queues, notifications, event routing |
| Backup | AWS Backup, RDS automated backups, S3 versioning | Recovery and retention |
| Operations | Systems Manager, AWS Health, EventBridge | Fleet access and operational events |

### Services that are optional or situational

- **Global Accelerator:** useful for static anycast IPs, TCP/UDP, multi-Region failover, or specific latency needs. Not required for one Region behind CloudFront.
- **API Gateway:** add when API product features, API keys, usage plans, request transformation, or a managed API front door are needed. It is not a replacement for ALB in every EKS architecture.
- **Lambda:** use for event-driven glue, scheduled maintenance, or lightweight automation; do not add it without a workload.
- **DynamoDB:** use for key-value/document access patterns; this example uses PostgreSQL as its primary relational store.
- **VPC Lattice / Transit Gateway:** add for service-to-service connectivity across many VPCs/accounts, not for a single VPC lab.
- **Service mesh:** add Istio/App Mesh only when traffic policy, mTLS, or service-to-service telemetry justifies its complexity.
- **Multi-Region active-active:** not included in the default build. Multi-AZ is high availability inside one Region; it is not regional disaster recovery.

---

## 3. High-level architecture diagram

The following Mermaid diagram renders in GitHub Markdown and many Markdown editors. It is the logical architecture; AWS console screenshots and service icons are linked in the visual references section.

```mermaid
flowchart TB
    U[Users / Internet] --> R53[Route 53 public DNS]
    R53 --> CF[CloudFront distribution]
    WAF[AWS WAF web ACL] -. protects .-> CF
    CF -->|HTTPS origin| ALB[Public ALB across 3 AZs]
    ACM1[ACM viewer cert - us-east-1] -.-> CF
    ACM2[ACM regional cert] -.-> ALB

    subgraph VPC[AWS VPC - 3 Availability Zones]
      subgraph PUB[Public subnets - AZ-a / AZ-b / AZ-c]
        ALB
        NATa[NAT GW AZ-a]
        NATb[NAT GW AZ-b]
        NATc[NAT GW AZ-c]
      end
      subgraph PRIV[Private application subnets]
        EKS[EKS managed control plane]
        N1[Worker nodes AZ-a]
        N2[Worker nodes AZ-b]
        N3[Worker nodes AZ-c]
        PODS[Application pods - 3+ replicas]
        EKS --> N1
        EKS --> N2
        EKS --> N3
        N1 --> PODS
        N2 --> PODS
        N3 --> PODS
        ALB --> PODS
      end
      subgraph DATA[Isolated data subnets]
        RDS[(RDS PostgreSQL Multi-AZ)]
        REDIS[(ElastiCache - optional)]
      end
      PODS --> RDS
      PODS --> REDIS
    end

    PODS --> S3[S3]
    PODS --> SQS[SQS / SNS]
    GH[GitHub Actions] -->|OIDC role| ECR[ECR]
    GH -->|deploy via controlled runner / access| EKS
    ECR --> N1
    ECR --> N2
    ECR --> N3

    CT[CloudTrail] --> LOGS[Central log archive S3 + CloudWatch]
    EKSLOG[EKS audit / API / authenticator logs] --> LOGS
    FLOW[VPC Flow Logs] --> LOGS
    CONFIG[AWS Config] --> SEC[Security Hub]
    GD[GuardDuty] --> SEC
    INS[Inspector] --> SEC
    CW[CloudWatch alarms / dashboards] --> OPS[Operations / on-call]
```

### Request flow

1. A user resolves `app.example.com` in Route 53.
2. Route 53 returns the CloudFront distribution alias.
3. CloudFront terminates viewer TLS using an ACM certificate in `us-east-1`.
4. CloudFront evaluates AWS WAF rules and forwards dynamic requests to the ALB origin over HTTPS.
5. The ALB uses an ACM certificate in the application Region and forwards to healthy Kubernetes targets.
6. The Kubernetes Service routes to healthy application pods spread across three AZs.
7. Pods access RDS, ElastiCache, S3, and queues using private network paths and workload IAM roles.
8. Logs, metrics, traces, audit events, and security findings flow to the relevant AWS observability and security services.

**CloudFront origin protection:** do not assume that merely placing CloudFront in front of an ALB prevents direct ALB access. Configure an origin custom header or another verifiable origin-authentication mechanism, restrict the ALB security group to the CloudFront origin-facing managed prefix list where supported, and validate the design against current CloudFront VPC origin / origin access capabilities. Never treat a secret header as the only security boundary.

## 4. Network design

Example Region: `ap-south-1` (Mumbai). Use three AZ IDs/availability zones available to your account. Terraform should discover AZs rather than hard-code account-specific AZ names.

| Subnet tier | AZ-a | AZ-b | AZ-c | Purpose |
|---|---|---|---|---|
| Public | `10.0.0.0/24` | `10.0.1.0/24` | `10.0.2.0/24` | ALB, NAT Gateway |
| Private application | `10.0.16.0/20` | `10.0.32.0/20` | `10.0.48.0/20` | EKS nodes and pods |
| Isolated data | `10.0.64.0/24` | `10.0.65.0/24` | `10.0.66.0/24` | RDS / cache |

Use a CIDR plan that leaves room for Kubernetes pod IP consumption. The example ranges above are illustrative; calculate subnet sizes based on expected nodes, pods, ENIs, and future growth.

### Routing

- Public route table: `0.0.0.0/0 -> Internet Gateway`.
- Private application route tables: `0.0.0.0/0 -> NAT Gateway in the same AZ` for resilient zonal egress.
- Isolated data route tables: no default internet route.
- Add VPC endpoints for S3 (Gateway) and interface endpoints for services such as ECR API, ECR Docker, EC2, STS, CloudWatch Logs, Secrets Manager, KMS, and SSM as appropriate.
- NAT Gateways in each AZ improve AZ independence but incur fixed and data processing charges. Since this project explicitly prioritizes production resilience over cost, use one NAT Gateway per AZ.
- Use private EKS nodes. Do not expose node SSH to the internet. Use SSM or a controlled admin path.

## 5. Repository structure

Create a new project repository (or a dedicated directory inside the existing repository):

```text
eks-production-platform/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── console-walkthrough.md
│   ├── operations-runbook.md
│   └── disaster-recovery.md
├── terraform/
│   ├── bootstrap/
│   │   ├── main.tf
│   │   ├── backend.tf
│   │   └── variables.tf
│   ├── environments/
│   │   └── prod/
│   │       ├── backend.hcl
│   │       ├── terraform.tfvars
│   │       └── providers.tf
│   └── modules/
│       ├── network/
│       ├── security/
│       ├── eks/
│       ├── data/
│       ├── observability/
│       └── edge/
├── app/
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   └── tests/
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── pdb.yaml
│   └── network-policy.yaml
└── .github/
    └── workflows/
        ├── terraform-plan.yml
        └── build-deploy.yml
```

The examples below show the core root configuration. For a team, split each subsystem into reviewed Terraform modules and use separate AWS accounts for security/log archive, shared services, non-production, and production.

---

# PART I — AWS account and console preparation

## 6. Account foundation

For a real organization, use AWS Organizations and Control Tower with at least:
- Management account (billing and organization administration only).
- Log archive account (CloudTrail and centralized security logs).
- Security tooling account (GuardDuty/Security Hub delegated administrator).
- Workload production account.
- Non-production account.

Do not run workloads in the Organizations management account.

### Console checklist

1. Sign in to the intended workload account using IAM Identity Center / federated access.
2. Confirm the target Region is `Asia Pacific (Mumbai) ap-south-1`.
3. Open **IAM Identity Center** and create permission sets for platform administrators, developers, read-only auditors, and incident responders.
4. Enable MFA for privileged users.
5. Confirm root user MFA and remove root access keys.
6. Configure an organization CloudTrail trail in the log archive account.
7. Enable AWS Config in required Regions and aggregate configuration data.
8. Enable GuardDuty and Security Hub using delegated administration where available.
9. Define account-level budgets and anomaly alerts even when the project budget is not constrained; unexpected usage is an operational incident.
10. Record the account ID, Region, approved deployment role, and break-glass process in a secure internal runbook.

### Console verification

| Console | Verify |
|---|---|
| IAM Identity Center | Users/groups/permission sets; MFA |
| Organizations | Accounts, OUs, SCPs, delegated administrators |
| CloudTrail | Organization trail, multi-Region, log validation |
| AWS Config | Recorder, delivery channel, aggregator |
| GuardDuty | Detector enabled, EKS protection/runtime monitoring as selected |
| Security Hub | Standards enabled, findings aggregation |
| Billing | Cost anomaly detection, budgets, alerts |

## 7. Terraform workstation

Install:
- Terraform (pin a tested release in your toolchain).
- AWS CLI v2.
- `kubectl` matching the EKS Kubernetes minor version.
- `helm`.
- Docker or an OCI-compatible build tool.
- `jq`.
- `git`.

Configure SSO, not static IAM user keys:

```bash
aws configure sso
aws sso login --profile platform-admin
export AWS_PROFILE=platform-admin
export AWS_REGION=ap-south-1

aws sts get-caller-identity
aws eks list-clusters --region "$AWS_REGION"
terraform version
kubectl version --client
helm version
```

Never commit `.tfstate`, `.tfvars` containing secrets, AWS credentials, kubeconfig files, or Terraform plan files.

---

# PART II — Terraform implementation

## 8. Terraform conventions

- Pin provider versions and commit `.terraform.lock.hcl`.
- Use remote state in a dedicated S3 bucket with versioning, encryption, public access blocked, and tightly scoped IAM.
- Use DynamoDB state locking only where supported by the Terraform version/backend workflow in use; check current Terraform S3 backend locking guidance and prefer the currently recommended native locking configuration where available.
- Separate bootstrap state from platform state.
- Use separate state/workspaces or separate accounts for dev/stage/prod; do not rely on a workspace as an account security boundary.
- Use `prevent_destroy` for critical resources, but understand it can block legitimate teardown.
- Use explicit tags, names, and retention policies.
- Never put database passwords or application secrets in Terraform variables/state. Terraform state can contain secret values even when marked `sensitive`.

## 9. Bootstrap remote state (run once)

Create a dedicated state bucket and KMS key before the main platform. The bootstrap state itself can initially be local and then migrated to a secured remote backend.

`terraform/bootstrap/versions.tf`:

```hcl
terraform {
  required_version = ">= 1.8.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

`terraform/bootstrap/main.tf`:

```hcl
provider "aws" {
  region = var.aws_region
}

data "aws_caller_identity" "current" {}

resource "aws_kms_key" "terraform_state" {
  description             = "KMS key for Terraform state encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true

  tags = {
    Name        = "${var.project}-terraform-state"
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_kms_alias" "terraform_state" {
  name          = "alias/${var.project}-terraform-state"
  target_key_id = aws_kms_key.terraform_state.key_id
}

resource "aws_s3_bucket" "terraform_state" {
  bucket = "${var.project}-${data.aws_caller_identity.current.account_id}-${var.aws_region}-tfstate"

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Name        = "${var.project}-terraform-state"
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      kms_master_key_id = aws_kms_key.terraform_state.arn
      sse_algorithm     = "aws:kms"
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_ownership_controls" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    id     = "expire-noncurrent-state-versions"
    status = "Enabled"

    noncurrent_version_expiration {
      noncurrent_days = 365
    }
  }
}
```

`terraform/bootstrap/variables.tf`:

```hcl
variable "project" {
  description = "Short globally unique project identifier"
  type        = string
  default     = "acme-eks-prod"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "prod"
}

variable "aws_region" {
  description = "AWS deployment Region"
  type        = string
  default     = "ap-south-1"
}
```

Run:

```bash
cd terraform/bootstrap
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

After creating the bucket, configure the main root's S3 backend and migrate state using `terraform init -migrate-state`. Keep the KMS key policy and bucket policy restrictive; the example above intentionally leaves account-specific access policy hardening as a required deployment step.

## 10. Main provider and backend

`terraform/environments/prod/providers.tf`:

```hcl
terraform {
  required_version = ">= 1.8.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.30"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.13"
    }
  }

  backend "s3" {}
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project
      Environment = var.environment
      ManagedBy   = "Terraform"
      Owner       = "PlatformEngineering"
    }
  }
}
```

`terraform/environments/prod/backend.hcl` (fill in the real bucket and key):

```hcl
bucket       = "REPLACE_WITH_BOOTSTRAP_STATE_BUCKET"
key          = "eks-platform/prod/terraform.tfstate"
region       = "ap-south-1"
encrypt      = true
use_lockfile = true
```

`terraform/environments/prod/variables.tf`:

```hcl
variable "project" {
  type    = string
  default = "acme-eks"
}

variable "environment" {
  type    = string
  default = "prod"
}

variable "aws_region" {
  type    = string
  default = "ap-south-1"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "domain_name" {
  description = "Registered domain, for example example.com"
  type        = string
}

variable "hosted_zone_id" {
  description = "Route 53 public hosted zone ID for domain_name"
  type        = string
}

variable "app_subdomain" {
  type    = string
  default = "app"
}

variable "eks_version" {
  description = "Choose an EKS-supported Kubernetes version and update deliberately"
  type        = string
}

variable "node_instance_types" {
  type    = list(string)
  default = ["m7i.large", "m6i.large"]
}

variable "node_desired_size" {
  type    = number
  default = 3
}

variable "node_min_size" {
  type    = number
  default = 3
}

variable "node_max_size" {
  type    = number
  default = 12
}

variable "db_name" {
  type    = string
  default = "appdb"
}

variable "db_username" {
  type    = string
  default = "appadmin"
}
```

`terraform.tfvars`:

```hcl
project        = "acme-eks"
environment    = "prod"
aws_region     = "ap-south-1"
domain_name    = "example.com"
hosted_zone_id = "Z_REPLACE_ME"
eks_version    = "SET_TO_A_CURRENT_EKS_SUPPORTED_VERSION"
```

Do not commit real domain details if the repository is public. Use a local ignored tfvars file or a protected CI variable set.

## 11. VPC module (three AZs)

For a production build, the AWS VPC Terraform module is a good maintained abstraction. It is still Terraform: every input below maps to AWS resources. Pin the module version and review its changelog before upgrading.

`terraform/environments/prod/network.tf`:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 3)

  common_tags = {
    Project     = var.project
    Environment = var.environment
  }
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.8"

  name = "${var.project}-vpc"
  cidr = var.vpc_cidr

  azs = local.azs

  # Three public, three private application, and three isolated database subnets.
  public_subnets = [
    "10.0.0.0/24",
    "10.0.1.0/24",
    "10.0.2.0/24"
  ]

  private_subnets = [
    "10.0.16.0/20",
    "10.0.32.0/20",
    "10.0.48.0/20"
  ]

  database_subnets = [
    "10.0.64.0/24",
    "10.0.65.0/24",
    "10.0.66.0/24"
  ]

  create_database_subnet_group = true
  create_database_subnet_route_table = true

  enable_nat_gateway     = true
  single_nat_gateway     = false
  one_nat_gateway_per_az = true

  enable_dns_hostnames = true
  enable_dns_support   = true

  enable_flow_log                      = true
  create_flow_log_cloudwatch_iam_role  = true
  create_flow_log_cloudwatch_log_group = true
  flow_log_max_aggregation_interval    = 60

  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
  }

  # EKS cluster discovery and AWS Load Balancer Controller subnet discovery.
  public_subnet_names  = ["public-a", "public-b", "public-c"]
  private_subnet_names = ["private-a", "private-b", "private-c"]

  tags = local.common_tags
}
```

**Important:** The sample uses fixed CIDRs for readability. If you change the VPC CIDR, update every subnet CIDR consistently. Confirm three AZs exist in the selected Region and account. Subnet sizing must account for EKS ENIs and pod density; consider prefix delegation and custom networking if IP pressure is expected.

## 12. KMS keys and S3 application bucket

`security.tf`:

```hcl
resource "aws_kms_key" "application" {
  description             = "Application data encryption key"
  deletion_window_in_days = 30
  enable_key_rotation     = true
}

resource "aws_kms_alias" "application" {
  name          = "alias/${var.project}-application"
  target_key_id = aws_kms_key.application.key_id
}

resource "aws_s3_bucket" "uploads" {
  bucket = "${var.project}-${data.aws_caller_identity.current.account_id}-uploads"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "uploads" {
  bucket                  = aws_s3_bucket.uploads.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "uploads" {
  bucket = aws_s3_bucket.uploads.id

  rule {
    apply_server_side_encryption_by_default {
      kms_master_key_id = aws_kms_key.application.arn
      sse_algorithm     = "aws:kms"
    }
    bucket_key_enabled = true
  }
}
```

Also configure an S3 lifecycle policy, access logging or CloudTrail data events where required, replication for the DR design, and an explicit bucket policy that denies insecure transport (`aws:SecureTransport = false`).

## 13. EKS cluster and managed node groups

This baseline uses the community EKS Terraform module. Pin the module release you validate. Keep the cluster endpoint private; if administrators need access from outside the VPC, use a VPN, Direct Connect, or a controlled runner inside the network. Do not casually enable a public endpoint for `0.0.0.0/0`.

`eks.tf`:

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "${var.project}-${var.environment}"
  cluster_version = var.eks_version

  cluster_endpoint_private_access = true
  cluster_endpoint_public_access  = false

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  # EKS control-plane logs: API, audit, authenticator, controller manager, scheduler.
  cluster_enabled_log_types = [
    "api",
    "audit",
    "authenticator",
    "controllerManager",
    "scheduler"
  ]

  cloudwatch_log_group_retention_in_days = 365

  enable_cluster_creator_admin_permissions = true

  authentication_mode = "API"

  cluster_addons = {
    coredns = {
      most_recent = true
    }
    kube-proxy = {
      most_recent = true
    }
    vpc-cni = {
      most_recent = true
    }
    eks-pod-identity-agent = {
      most_recent = true
    }
    aws-ebs-csi-driver = {
      most_recent = true
    }
  }

  eks_managed_node_groups = {
    system = {
      name           = "system"
      use_name_prefix = false

      instance_types = var.node_instance_types
      capacity_type  = "ON_DEMAND"

      min_size     = var.node_min_size
      max_size     = var.node_max_size
      desired_size = var.node_desired_size

      subnet_ids = module.vpc.private_subnets

      labels = {
        role = "system"
      }

      update_config = {
        max_unavailable_percentage = 33
      }

      # No SSH key. Admin access is through approved mechanisms.
      create_iam_role = true
      iam_role_additional_policies = {
        AmazonSSMManagedInstanceCore = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
      }
    }
  }

  # Restrict cluster access to the cluster security group and explicitly managed access entries.
  cluster_security_group_additional_rules = {
    egress_all = {
      description = "Allow outbound traffic"
      protocol    = "-1"
      from_port   = 0
      to_port     = 0
      type        = "egress"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }

  tags = {
    "kubernetes.io/cluster/${var.project}-${var.environment}" = "owned"
  }
}
```

### EKS implementation notes

- The cluster control plane is AWS-managed and spans multiple AZs; your VPC subnets determine where cluster ENIs and worker networking are placed.
- Managed node groups spread capacity across their configured subnets/AZs, but you must still configure pod topology spread, PDBs, and enough spare capacity.
- `most_recent = true` is convenient for labs but can create non-reproducible upgrades. In a controlled production pipeline, pin add-on versions after compatibility testing.
- The EKS module's exact inputs change by major version. Run `terraform init`, inspect the selected module documentation, `terraform validate`, and `terraform plan`. Do not assume a snippet from an older major version is compatible.
- For production, use separate node groups for system workloads, general workloads, and specialized workloads (GPU/compute/memory) where required.
- Add Karpenter only after the base managed node group is stable. Keep a small managed node group for critical cluster add-ons.

### EKS access

Use EKS access entries and IAM Identity Center roles. Grant access to named roles, not individual long-lived IAM users. Define cluster-admin, developer, read-only, and incident-response access separately. Test access removal and emergency access before launch.

## 14. ECR repositories

`ecr.tf`:

```hcl
resource "aws_ecr_repository" "web" {
  name                 = "${var.project}/web"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "KMS"
    kms_key         = aws_kms_key.application.arn
  }

  image_tag_mutability_exclusion_filter {
    filter      = "dev-*"
    filter_type = "WILDCARD"
  }
}

resource "aws_ecr_lifecycle_policy" "web" {
  repository = aws_ecr_repository.web.name

  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Expire untagged images after 14 days"
        selection = {
          tagStatus   = "untagged"
          countType   = "sinceImagePushed"
          countUnit   = "days"
          countNumber = 14
        }
        action = { type = "expire" }
      },
      {
        rulePriority = 2
        description  = "Retain the latest 100 immutable release images"
        selection = {
          tagStatus     = "tagged"
          tagPatternList = ["sha-*"]
          countType     = "imageCountMoreThan"
          countNumber   = 100
        }
        action = { type = "expire" }
      }
    ]
  })
}
```

Enhanced scanning through Amazon Inspector can continuously scan supported OS and language packages. Enable it at the registry/account level with appropriate repository filters and cost/security ownership. Use image digests in deployment manifests; tags are labels, not cryptographic identities.

## 15. Database: RDS PostgreSQL Multi-AZ

`data.tf`:

```hcl
resource "aws_db_subnet_group" "app" {
  name       = "${var.project}-db-subnets"
  subnet_ids = module.vpc.database_subnets
}

resource "aws_security_group" "rds" {
  name        = "${var.project}-rds"
  description = "PostgreSQL access from approved EKS workloads only"
  vpc_id      = module.vpc.vpc_id

  ingress {
    description     = "PostgreSQL from EKS node security group (tighten to pod SG if using Security Groups for Pods)"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [module.eks.node_security_group_id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_db_instance" "postgres" {
  identifier = "${var.project}-postgres"

  engine         = "postgres"
  engine_version = "SET_TO_A_SUPPORTED_POSTGRES_VERSION"
  instance_class = "db.r6g.large"

  allocated_storage     = 100
  max_allocated_storage = 1000
  storage_type          = "gp3"
  storage_encrypted     = true
  kms_key_id            = aws_kms_key.application.arn

  db_name  = var.db_name
  username = var.db_username
  # Do not set a plaintext password here. Prefer RDS-managed master password
  # in Secrets Manager, if supported by the selected engine/provider version.
  manage_master_user_password = true

  multi_az               = true
  db_subnet_group_name   = aws_db_subnet_group.app.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false

  backup_retention_period = 35
  copy_tags_to_snapshot   = true
  deletion_protection     = true
  skip_final_snapshot     = false
  final_snapshot_identifier = "${var.project}-postgres-final"

  auto_minor_version_upgrade = true
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

  performance_insights_enabled          = true
  performance_insights_retention_period = 7

  apply_immediately = false
}
```

**Review before applying:** Set a currently supported PostgreSQL engine version and a valid instance class for the Region. Confirm provider support for `manage_master_user_password`. For stricter production, use a dedicated database KMS key, IAM database authentication where appropriate, TLS enforcement, parameter groups, deletion protection, and tested restore procedures. Multi-AZ DB instance deployment provides standby failover; it is not a read-scaling solution. Add a Multi-AZ DB cluster or read replicas only when the workload requires them.

## 16. Secrets Manager

Use Secrets Manager for application secrets, database connection credentials, and rotation. The RDS managed master password option creates/maintains a Secrets Manager secret. Grant the application role only `secretsmanager:GetSecretValue` for the specific secret ARN and `kms:Decrypt` for the relevant key, constrained by encryption context where practical.

Do not put secrets in:
- Terraform variables or outputs.
- Kubernetes ConfigMaps.
- GitHub repository files.
- Docker image layers.
- Helm values committed to source control.

For Kubernetes, use the AWS Secrets and Configuration Provider (ASCP) with Secrets Store CSI Driver or an approved External Secrets implementation. Decide whether secrets are mounted as files or synchronized into Kubernetes Secrets; the latter still requires Kubernetes secret encryption and RBAC controls.

## 17. Edge: ACM, ALB, CloudFront, Route 53, WAF

### Certificate strategy

1. Request/validate the **CloudFront viewer certificate in `us-east-1`**.
2. Request/validate a separate **regional ACM certificate** in `ap-south-1` for the ALB origin.
3. Use DNS validation records in Route 53.
4. Attach the regional certificate to the ALB HTTPS listener through the AWS Load Balancer Controller ingress annotations.
5. Configure CloudFront origin protocol policy as HTTPS-only.

`edge.tf` (certificate resources):

```hcl
provider "aws" {
  alias  = "use1"
  region = "us-east-1"
}

resource "aws_acm_certificate" "cloudfront" {
  provider          = aws.use1
  domain_name       = "${var.app_subdomain}.${var.domain_name}"
  validation_method = "DNS"

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_route53_record" "cloudfront_validation" {
  for_each = {
    for dvo in aws_acm_certificate.cloudfront.domain_validation_options :
    dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  zone_id = var.hosted_zone_id
  name    = each.value.name
  type    = each.value.type
  records = [each.value.record]
  ttl     = 60
}

resource "aws_acm_certificate_validation" "cloudfront" {
  provider                = aws.use1
  certificate_arn         = aws_acm_certificate.cloudfront.arn
  validation_record_fqdns = [for r in aws_route53_record.cloudfront_validation : r.fqdn]
}

resource "aws_acm_certificate" "alb" {
  domain_name       = "${var.app_subdomain}.${var.domain_name}"
  validation_method = "DNS"

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_route53_record" "alb_validation" {
  for_each = {
    for dvo in aws_acm_certificate.alb.domain_validation_options :
    dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  zone_id = var.hosted_zone_id
  name    = each.value.name
  type    = each.value.type
  records = [each.value.record]
  ttl     = 60
}

resource "aws_acm_certificate_validation" "alb" {
  certificate_arn         = aws_acm_certificate.alb.arn
  validation_record_fqdns = [for r in aws_route53_record.alb_validation : r.fqdn]
}
```

Because Terraform provider aliases are root-level provider configuration, pass `aws.use1` into modules/resources that need it. The default provider remains in the workload Region.

### AWS Load Balancer Controller

Install the AWS Load Balancer Controller using the official EKS chart and the IAM role/service-account or Pod Identity configuration recommended by the current controller release. Its IAM policy is versioned by the controller project; download the policy matching the exact controller release and review it rather than copying an unversioned policy.

The controller must be able to:
- Discover public subnets for internet-facing ALBs using `kubernetes.io/role/elb=1`.
- Discover private subnets for internal ALBs using `kubernetes.io/role/internal-elb=1`.
- Manage target groups, listeners, rules, security groups, and health checks.
- Use the ALB certificate ARN for HTTPS.

### Kubernetes ingress

Example `k8s/ingress.yaml` (replace placeholders):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: production
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:ACCOUNT_ID:certificate/REPLACE_ME
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/success-codes: "200"
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

### CloudFront distribution

Use CloudFront with:
- Viewer protocol policy: redirect HTTP to HTTPS.
- ACM viewer certificate from `us-east-1`.
- Origin protocol policy: HTTPS only.
- Separate cache behaviors for static assets and dynamic/API paths.
- Caching disabled or carefully configured for authenticated, personalized, and API responses.
- Forward only required headers, cookies, and query strings.
- WAF web ACL attached to the distribution.
- Access logs enabled and retained in a protected S3 bucket.
- Origin custom header or stronger origin authentication plus ALB network restrictions to prevent direct-origin bypass.

CloudFront distribution Terraform is intentionally a separate module in this guide because its cache policies, origin request policies, response headers policies, logging destination, and origin-authentication model must be designed around the application. Do not deploy a generic “cache everything” policy in front of an authenticated API. For a static frontend, use a long TTL for fingerprinted assets and short/no cache for HTML/API routes.

### Route 53 alias

Once CloudFront exists, create the DNS alias to the distribution:

```hcl
resource "aws_route53_record" "app" {
  zone_id = var.hosted_zone_id
  name    = "${var.app_subdomain}.${var.domain_name}"
  type    = "A"

  alias {
    name                   = aws_cloudfront_distribution.app.domain_name
    zone_id                = aws_cloudfront_distribution.app.hosted_zone_id
    evaluate_target_health = false
  }
}
```

The `aws_cloudfront_distribution.app` resource must be created in the edge module/root and use the ACM certificate in `us-east-1`. A separate AAAA alias is required if IPv6 is enabled.

## 18. WAF baseline

Attach AWS WAF to CloudFront (scope `CLOUDFRONT`, provider in `us-east-1`). Start with AWS Managed Rules common rule set, known bad inputs, SQLi, IP reputation, and a carefully tuned rate-based rule. Run in count mode first, inspect sampled requests, then move to block mode. Exclude only with documented risk acceptance. Do not block traffic based on a rule you have not tested against the application.

Shield Standard is automatically included for supported AWS services. Shield Advanced is a separately priced decision for organizations requiring enhanced DDoS response, cost protection, and response-team support.

---

# PART III — Application and Kubernetes

## 19. Sample application

Use a small Node.js HTTP service with:
- `/` — service information.
- `/health` — liveness endpoint.
- `/ready` — readiness endpoint.
- `/metrics` — optional Prometheus metrics.
- Structured JSON logs to stdout.
- Graceful SIGTERM handling.
- Non-root container execution.

The app should be deliberately simple; the project is about the platform. The database integration can be added as a second milestone using PostgreSQL and a migration tool.

Example minimal `app/src/server.js`:

```javascript
const http = require("node:http");

const port = Number(process.env.PORT || 8080);
const startedAt = new Date().toISOString();

const server = http.createServer((req, res) => {
  const path = new URL(req.url, `http://${req.headers.host}`).pathname;

  if (path === "/health" || path === "/ready") {
    res.writeHead(200, { "content-type": "application/json" });
    return res.end(JSON.stringify({ status: "ok" }));
  }

  if (path === "/") {
    res.writeHead(200, { "content-type": "application/json" });
    return res.end(JSON.stringify({
      service: "eks-production-demo",
      status: "running",
      startedAt
    }));
  }

  res.writeHead(404, { "content-type": "application/json" });
  res.end(JSON.stringify({ error: "not_found" }));
});

server.listen(port, "0.0.0.0", () => {
  console.log(JSON.stringify({ level: "info", event: "server_started", port }));
});

process.on("SIGTERM", () => {
  console.log(JSON.stringify({ level: "info", event: "shutdown_started" }));
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10000).unref();
});
```

`app/package.json`:

```json
{
  "name": "eks-production-demo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test"
  }
}
```

`app/Dockerfile`:

```dockerfile
FROM public.ecr.aws/docker/library/node:22-alpine

ENV NODE_ENV=production
WORKDIR /app

COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src

USER node
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:8080/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "src/server.js"]
```

Pin the base image by digest in a hardened release pipeline, scan it, and rebuild regularly for security updates.

## 20. Kubernetes deployment

`k8s/namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

`k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: production
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: web
          image: ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/acme-eks/web:sha-REPLACE_WITH_COMMIT
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 512Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          startupProbe:
            httpGet:
              path: /health
              port: http
            failureThreshold: 30
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
```

`k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
```

`k8s/hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
```

`k8s/pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

Add topology spread constraints to the pod spec so replicas are distributed across `topology.kubernetes.io/zone`. Use `whenUnsatisfiable: ScheduleAnyway` or `DoNotSchedule` according to the availability/capacity trade-off. Configure a Cluster Autoscaler or Karpenter for node scaling; HPA alone does not create node capacity.

## 21. Network policy and workload identity

- Use Kubernetes NetworkPolicy with a CNI implementation that enforces it (verify the selected EKS networking mode and policy feature support).
- Deny ingress by default in application namespaces; allow only ALB/controller traffic and explicitly required service-to-service paths.
- Give each workload its own IAM role through EKS Pod Identity or IRSA.
- Avoid using the node IAM role for application permissions.
- Use security groups for pods only where supported and operationally justified.
- Restrict Kubernetes RBAC by namespace and verb; no routine cluster-admin for developers.

---

# PART IV — CI/CD and GitOps

## 22. Pipeline design

Recommended flow:

```mermaid
flowchart LR
  DEV[Pull request] --> TEST[Unit tests / lint]
  TEST --> SEC[Secret scan / SAST / dependency scan]
  SEC --> TF[Terraform fmt / validate / plan]
  TF --> REVIEW[Approval]
  REVIEW --> APPLY[Terraform apply]
  APPLY --> BUILD[Build container]
  BUILD --> SBOM[SBOM + image scan]
  SBOM --> PUSH[Push immutable image to ECR]
  PUSH --> GITOPS[Update deployment repo with image digest]
  GITOPS --> ARGO[Argo CD sync]
  ARGO --> EKS[EKS rolling deployment]
  EKS --> VERIFY[Smoke test / rollout verification]
  VERIFY -->|failure| ROLLBACK[Rollback to previous digest]
```

Use GitHub Actions OIDC to assume a dedicated deployment role. Restrict the role trust policy to the exact GitHub organization/repository/branch or protected environment subject. Do not store AWS access keys in GitHub secrets.

## 23. GitHub OIDC IAM role

The OIDC provider is normally created once per AWS account. The role trust policy should restrict `token.actions.githubusercontent.com:sub` to the exact repository and protected branch/environment.

Illustrative trust policy (replace the subject):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:ORG/REPOSITORY:environment:production"
      }
    }
  }]
}
```

Split roles:
- Terraform plan role: read-only plus narrowly scoped plan permissions; ideally no production mutation.
- Terraform apply role: only the infrastructure resources managed by the state, protected by required approvals.
- Image publisher role: push to the one ECR repository; no cluster-admin.
- Deployment role: update the GitOps repository or invoke the deployment controller; no broad AWS admin.

## 24. GitHub Actions workflow skeleton

`.github/workflows/build-deploy.yml`:

```yaml
name: Build and publish container

on:
  push:
    branches: [main]
    paths:
      - "app/**"
      - ".github/workflows/build-deploy.yml"

permissions:
  id-token: write
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS credentials using OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ECR_PUBLISH_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          REPOSITORY: acme-eks/web
          IMAGE_TAG: sha-${{ github.sha }}
        run: |
          set -euo pipefail
          docker build -t "$REGISTRY/$REPOSITORY:$IMAGE_TAG" ./app
          docker push "$REGISTRY/$REPOSITORY:$IMAGE_TAG"
          DIGEST=$(aws ecr describe-images \
            --repository-name "$REPOSITORY" \
            --image-ids imageTag="$IMAGE_TAG" \
            --query 'imageDetails[0].imageDigest' \
            --output text)
          echo "Published $REGISTRY/$REPOSITORY@$DIGEST"
          echo "IMAGE_DIGEST=$DIGEST" >> "$GITHUB_ENV"
```

This workflow intentionally stops after publishing. A production implementation should add tests, SAST, dependency and secret scanning, SBOM generation, image signature/attestation, vulnerability policy gates, and a GitOps update using the immutable digest. Pin third-party GitHub Actions to full commit SHAs in production, not floating major tags.

### GitOps option

Use Argo CD or Flux to reconcile desired Kubernetes state from a protected Git repository. This separates build permissions from cluster deployment permissions and provides a visible deployment history. Install the controller with a dedicated IAM identity and restrict repository credentials. Do not let a general-purpose CI runner hold permanent cluster-admin credentials.

---

# PART V — Security, audit, and observability

## 25. Audit logging

### CloudTrail

- Organization trail across all enabled Regions.
- Management events read/write.
- S3 data events for sensitive buckets where justified.
- Lambda data events if required.
- Log file validation enabled.
- SSE-KMS encryption.
- Central log archive bucket in a separate account.
- Bucket policy denies non-TLS and unauthorized principals.
- Object Lock for immutable retention where compliance requires it.
- Alerts for trail stop/delete, KMS key disablement, public bucket policy changes, root activity, and privilege escalation.

### EKS control-plane logs

Enable all five:
- `api`
- `audit`
- `authenticator`
- `controllerManager`
- `scheduler`

Set retention according to compliance and incident-response requirements. CloudWatch Logs ingestion, storage, and query costs apply. Export long-term audit records to a central S3 log archive.

### VPC Flow Logs

Enable at VPC or subnet level and send to CloudWatch Logs or S3. Use them for network troubleshooting, threat investigation, and traffic baselining. Flow Logs do not capture every packet payload and should not be described as packet capture.

### AWS Config

Enable recording for supported resource types in all required Regions. Use an aggregator for organization-wide visibility. Apply managed rules and conformance packs aligned to your policy (for example, encryption, public access, logging, and network exposure). Config records configuration state; it is not a replacement for CloudTrail.

## 26. Threat detection and posture management

| Service | Configure | Operational response |
|---|---|---|
| GuardDuty | Enable in all Regions; EKS audit/runtime protection as selected | Route high-severity findings to incident queue/on-call |
| Security Hub | Enable standards and delegated admin | Triage, suppress only with documented reason |
| Inspector | ECR enhanced scanning and supported compute scanning | Block releases for defined critical/high vulnerabilities |
| IAM Access Analyzer | Analyze external access and unused permissions | Review findings and remove unintended access |
| Macie | Sensitive data discovery for selected S3 buckets | Investigate sensitive-data exposure |
| Detective (optional) | Enable where investigation needs justify it | Correlate GuardDuty findings and account activity |

Security Hub standards and individual controls evolve. Choose a baseline, record accepted exceptions, and review findings regularly rather than enabling a standard and assuming compliance.

## 27. CloudWatch observability

Enable:
- EKS control-plane logs.
- Container Insights / enhanced observability where supported.
- Node, pod, container, and cluster metrics.
- Application JSON logs to stdout/stderr.
- ALB access logs.
- CloudFront access logs.
- RDS enhanced monitoring and Performance Insights.
- VPC Flow Logs.
- CloudWatch dashboards and alarms.

Minimum alarms:
- ALB healthy host count below threshold.
- ALB 5xx rate and target response time.
- EKS node not ready / node group capacity failures.
- Pod crash loops, unavailable replicas, pending pods.
- CPU/memory saturation and disk pressure.
- HPA at max replicas for sustained periods.
- RDS CPU, storage, connections, replica/failover events.
- NAT Gateway packet drops / errors and unusual data transfer.
- CloudTrail delivery failures, security findings, and backup job failures.

Use SNS to notify an on-call channel or incident management integration. Define alarm owners, runbooks, severity, and response time. An alarm without an owner and action is noise.

## 28. Tracing

For distributed tracing, instrument the application using OpenTelemetry and export through AWS Distro for OpenTelemetry (ADOT) to X-Ray or a compatible backend. Propagate trace context through ALB, application services, and asynchronous messaging where supported. Avoid logging credentials, tokens, PII, or full request bodies.

---

# PART VI — Console walkthrough

## 29. VPC console

1. Open **VPC → Your VPCs → Create VPC**.
2. Create a VPC with the approved CIDR and DNS hostnames/support enabled.
3. Create three public subnets, three private application subnets, and three isolated data subnets in three AZs.
4. Create and attach an Internet Gateway.
5. Create one NAT Gateway in each public subnet and allocate one Elastic IP per NAT Gateway.
6. Create route tables and associate each subnet with the correct route table.
7. Add S3 Gateway endpoint and required interface endpoints.
8. Enable VPC Flow Logs and verify delivery.
9. Add EKS subnet discovery tags:
   - Public: `kubernetes.io/role/elb = 1`
   - Private: `kubernetes.io/role/internal-elb = 1`

Terraform should own these resources after bootstrap. Avoid making console-only changes that create drift.

## 30. EKS console

1. Open **EKS → Clusters → Create cluster**.
2. Use the approved cluster name and supported Kubernetes version.
3. Select the VPC and private subnets across three AZs.
4. Configure the cluster endpoint as private-only for this baseline.
5. Configure cluster IAM role and control-plane log types.
6. Enable EKS add-ons (VPC CNI, CoreDNS, kube-proxy, Pod Identity Agent, EBS CSI) at tested versions.
7. Create managed node groups in private subnets.
8. Confirm node group minimum capacity spans the AZs.
9. Configure EKS access entries for approved IAM roles.
10. Verify nodes are `Ready`, CoreDNS is healthy, and add-ons are active.

## 31. ECR console

1. Open **ECR → Private registry → Repositories → Create repository**.
2. Use a repository name such as `acme-eks/web`.
3. Enable immutable tags.
4. Enable scan-on-push; configure enhanced scanning if required.
5. Configure KMS encryption.
6. Add a lifecycle policy that retains release images long enough for rollback.
7. Review repository permissions and block broad public access.

## 32. ACM, Route 53, CloudFront, WAF

1. In `us-east-1`, request the CloudFront viewer certificate.
2. In the workload Region, request the ALB origin certificate.
3. Validate both certificates with DNS records in Route 53.
4. Create the ALB ingress and confirm its HTTPS listener and healthy targets.
5. Create the CloudFront distribution with the ALB as an HTTPS-only origin.
6. Attach the WAF web ACL to CloudFront.
7. Configure cache behaviors separately for static assets and API/dynamic paths.
8. Create Route 53 A/AAAA aliases to CloudFront.
9. Test TLS, redirect behavior, caching, WAF logging, and direct-origin restrictions.

## 33. Audit/security consoles

- **CloudTrail:** confirm organization trail and log validation.
- **CloudWatch Logs:** confirm `/aws/eks/<cluster>/cluster` receives all enabled control-plane log streams.
- **GuardDuty:** verify detector and EKS protection status.
- **Security Hub:** confirm standards and findings.
- **AWS Config:** verify recorder and delivery channel.
- **KMS:** review key policies, rotation, and deletion protection procedures.
- **Secrets Manager:** confirm rotation and resource policies.
- **AWS Backup:** verify plans, vault lock policy if required, and restore tests.

---

# PART VII — Deployment sequence and validation

## 34. Deployment order

Apply in this order to avoid dependency cycles:

1. Account foundation and SSO.
2. Terraform state bucket and KMS key.
3. VPC, subnets, NAT Gateways, VPC endpoints, Flow Logs.
4. KMS application keys and ECR.
5. EKS cluster, node groups, access entries, add-ons.
6. EKS workload identity and AWS Load Balancer Controller.
7. RDS, Secrets Manager, S3, queues/cache if required.
8. ACM certificates and DNS validation.
9. Kubernetes namespace, deployment, service, HPA, PDB, ingress.
10. ALB health checks and regional TLS.
11. CloudFront, WAF, Route 53 alias.
12. CloudTrail, Config, GuardDuty, Security Hub, alarms, dashboards, log archive.
13. CI/CD and GitOps.
14. Load, failure, security, and restore tests.

Some security services should be enabled at the account foundation stage, not deferred until the end. The sequence above is the workload dependency order, not a reason to delay organization-wide audit logging.

## 35. Terraform commands

```bash
cd terraform/environments/prod

terraform init -backend-config=backend.hcl
terraform fmt -recursive
terraform validate
terraform providers
terraform plan -out=tfplan
terraform show tfplan

# Only after review and required approval:
terraform apply tfplan
```

Do not run `terraform apply -auto-approve` against production from an unreviewed workstation. Store plans securely; plan files can contain sensitive data.

## 36. Configure kubectl and verify

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name acme-eks-prod

kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe nodes
kubectl get deployment,service,ingress,hpa,pdb -n production
```

Apply Kubernetes resources:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/pdb.yaml
kubectl apply -f k8s/ingress.yaml

kubectl rollout status deployment/web -n production
kubectl get ingress -n production
```

## 37. Production acceptance tests

### Availability
- Terminate one worker node; verify pods reschedule and service remains healthy.
- Cordon/drain a node in each AZ in a controlled test.
- Verify pod replicas spread across AZs.
- Simulate one AZ capacity loss in a non-production environment.
- Confirm ALB health checks remove unhealthy targets.
- Confirm PDBs do not block critical maintenance indefinitely.

### Security
- Confirm no public IPs on worker nodes.
- Confirm EKS endpoint is private-only and reachable only through approved access path.
- Confirm CI has no static AWS credentials.
- Confirm pods run non-root with read-only filesystem where possible.
- Confirm application IAM role cannot access unrelated secrets/buckets.
- Confirm RDS is not publicly accessible.
- Confirm S3 public access is blocked.
- Confirm ECR image immutability and scanning.
- Confirm WAF logs and CloudFront origin restrictions.
- Run a vulnerability scan and Kubernetes configuration scan.

### Observability and audit
- Confirm EKS audit events arrive in CloudWatch.
- Confirm CloudTrail records API activity.
- Confirm VPC Flow Logs are delivered.
- Trigger a test alarm and verify on-call notification.
- Confirm dashboard shows ALB, EKS, pod, and database metrics.
- Confirm logs do not contain secrets or sensitive payloads.

### Recovery
- Restore an RDS snapshot into an isolated test environment.
- Restore S3 objects from versioning/replication where configured.
- Rebuild EKS from Terraform and redeploy workloads from Git.
- Verify image retention preserves rollback versions.
- Conduct a game day and document RTO/RPO actually achieved.

---

# PART VIII — Backup, DR, and operations

## 38. Backup strategy

| Data | Protection | Test |
|---|---|---|
| Terraform state | S3 versioning, KMS, restricted access, optional replication | Restore prior state version in controlled recovery |
| RDS | Automated backups, snapshots, cross-Region copy if required | Restore to isolated DB and run validation |
| S3 uploads | Versioning, lifecycle, replication for DR | Restore deleted/overwritten object |
| ECR images | Lifecycle policy plus cross-Region/account replication if required | Pull a replicated digest |
| Kubernetes manifests | Git + protected branches | Rebuild cluster and reapply |
| Secrets | Secrets Manager replication where required; documented rotation | Recover/rotate in DR |
| Audit logs | Central log archive, retention controls, Object Lock if required | Verify retention and retrieval |

EKS itself is mostly declarative infrastructure; persistent application state should live in managed data services or explicitly backed-up persistent volumes. Do not assume an EBS volume snapshot alone constitutes a complete application-consistent backup.

## 39. DR design

The default project is **single-Region, multi-AZ**. Define RTO/RPO with the business. A stronger regional DR design may include:
- A second VPC and EKS cluster in another Region.
- Replicated ECR images.
- Cross-Region RDS backups or replication.
- S3 cross-Region replication.
- Secrets Manager replication.
- Route 53 failover or CloudFront origin failover.
- Reproducible infrastructure from Terraform and GitOps.

A warm-standby or active-active design has materially different cost and operational complexity. Multi-AZ does not protect against Region-wide outages, account compromise, or accidental destructive changes.

## 40. Operations runbook starter

| Event | First response | Recovery direction |
|---|---|---|
| Elevated 5xx | Check CloudFront, ALB target health, ingress, pod readiness | Roll back release or restore healthy target capacity |
| Pods Pending | Check node capacity, IP exhaustion, taints, resource requests | Scale node group / fix scheduling / address subnet IP pressure |
| Node NotReady | Check EC2 status, kubelet, CNI, disk pressure, AZ events | Replace node; drain if possible |
| RDS failover | Check RDS events, app connection retries, connection pool | Wait for failover; validate app recovery |
| ECR pull failure | Check image digest, repository policy, node IAM, VPC endpoints/NAT | Restore permissions/network path or redeploy known digest |
| Suspected credential compromise | Revoke/rotate credentials, isolate affected role/workload | Review CloudTrail, GuardDuty, Secrets Manager, access paths |
| WAF false positive | Inspect sampled request and rule match | Add narrow, documented exception; never disable all protections |
| Terraform drift | Review plan and CloudTrail change history | Import/reconcile safely; do not blindly overwrite |

Every runbook needs an owner, escalation route, severity, evidence-preservation steps, and post-incident review.

---

# PART IX — AWS visual references and learning resources

The diagram above is an original logical architecture. For official AWS service artwork, use the current AWS Architecture Icons package rather than copying random low-resolution icons:

- [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [Amazon EKS best practices](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)
- [EKS VPC and subnet considerations](https://docs.aws.amazon.com/eks/latest/best-practices/subnets.html)
- [EKS auditing and logging](https://docs.aws.amazon.com/eks/latest/best-practices/auditing-and-logging.html)
- [EKS control-plane logging](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)
- [EKS observability](https://docs.aws.amazon.com/eks/latest/userguide/eks-observe.html)
- [EKS runtime security and GuardDuty](https://docs.aws.amazon.com/eks/latest/best-practices/runtime-security.html)
- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform AWS VPC module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
- [Terraform AWS EKS module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)

For the final polished version, add screenshots captured from your own AWS account after deployment. Do not use screenshots from a different account as proof that your resources exist. Mask account IDs, ARNs, public IPs, DNS names, and other sensitive identifiers before publishing.

---

# PART X — Definition of done

The project is complete only when all of the following are true:

- [ ] Three AZs are actually used by the VPC and EKS node groups.
- [ ] Worker nodes are private and have no inbound SSH from the internet.
- [ ] EKS control-plane logs include audit and authenticator.
- [ ] EKS access is role-based and reviewed.
- [ ] Workloads use dedicated IAM roles, not node-role permissions.
- [ ] ECR images are immutable, scanned, and deployed by digest.
- [ ] GitHub Actions uses OIDC and protected environments.
- [ ] ALB health checks, HPA, PDB, probes, and topology spread are configured.
- [ ] ACM certificates are in the correct Regions.
- [ ] CloudFront, WAF, Route 53, and origin protection are tested.
- [ ] CloudTrail, Config, GuardDuty, Security Hub, and Flow Logs are enabled.
- [ ] CloudWatch dashboards and actionable alarms exist.
- [ ] RDS is private, encrypted, Multi-AZ, backed up, and restore-tested.
- [ ] Secrets are not committed or stored in Terraform state.
- [ ] S3 is encrypted, versioned, and blocked from public access.
- [ ] Incident, rollback, backup, and DR runbooks are exercised.
- [ ] Terraform plan is reviewed and infrastructure drift is controlled.

## Final engineering note

This guide is intentionally broad, but a genuinely production-ready implementation is not achieved by deploying the maximum number of AWS services. It is achieved by making every component secure, observable, recoverable, tested, owned, and maintainable. The next engineering pass should turn the clearly marked module boundaries (especially CloudFront/WAF, workload identity/controller installation, centralized cross-account logging, and CI/CD deployment) into version-pinned modules and validate the entire stack in a dedicated AWS account.
