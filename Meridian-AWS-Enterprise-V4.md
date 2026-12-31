# Meridian Commerce V4 • AWS enterprise DevOps practical textbook

**Goal** • Build a governed AWS account, run five retail services on private EKS workers, ship a reviewed image change through GitHub and Argo CD, then prove you can detect and recover a failure.

**Scope** • The main path uses one billable workload account in Mumbai. Enterprise chapters add optional accounts and services. Use fictitious customer details. This is a production architecture exercise with a public sample storefront, no payment controls and no customer authentication guarantee. Limit visitor access at WAF before sharing the address. No AWS resources were deployed during authoring. The Terraform and delivery files below belong to you. The application remains in [AWS Containers’ upstream project, v1.6.3](https://github.com/aws-containers/retail-store-sample-app/tree/v1.6.3).

| Session | Build | Evidence to keep |
|---|---|---|
| [1](#1-governance) | Control Tower and SSO | Workload account ID, role ARN, registered OU |
| [2](#2-workstation) | Local tools, GitHub and state | Caller identity, source and dependency locks |
| [3](#3-infrastructure) | Network, EKS, identity, data and backup | Reviewed plan, empty follow-up plan |
| [4](#4-cluster-access) | SSM tunnel, controllers, storage | Ready nodes, retained test file |
| [5](#5-database) | DB user and secret | Login with restricted role |
| [6](#6-delivery) | Actions, Helm and Argo CD | Digest, PR and reconciliation |
| [7](#7-edge) | DNS, TLS, WAF and CloudFront | HTTPS checkout, origin blocked |
| [8](#8-operations) | Backup event processing and API | Object, notification and signed request |
| [9](#9-observability) | Metrics, logs, traces and paging | Dashboard, query, alert and recovery |
| [10](#10-recovery) | Faults, restore and teardown | Timings and billing inventory |

### V4 advanced track

**Read 11–14 and 27 before creating anything.** If you choose the learning profile, copy its file after extraction as explained in 13. With no profile override the original three-zone standard path applies. Follow 1–9 in order, pause at the disk checkpoint for 16, then complete selected exercises and 30 before the destructive part of 10. Chapters 11–30 include optional paid extensions, simulations and operator procedures. They do not all run as one Terraform apply.

- [11 Account boundaries](#11-account-boundaries)
- [12 Network hub and routes](#12-network-hub-and-routes)
- [13 Terraform profiles and recovery](#13-terraform-profiles-and-recovery)
- [14 Review and apply automation](#14-review-and-apply-automation)
- [15 Inside EKS](#15-inside-eks)
- [16 Persistent storage and credential rotation](#16-persistent-storage-and-credential-rotation)
- [17 Capacity and scheduling](#17-capacity-and-scheduling)
- [18 Admission and isolation](#18-admission-and-isolation)
- [19 Software supply chain](#19-software-supply-chain)
- [20 Promote the same release](#20-promote-the-same-release)
- [21 Progressive delivery](#21-progressive-delivery)
- [22 Metrics and dashboards](#22-metrics-and-dashboards)
- [23 Logs and traces](#23-logs-and-traces)
- [24 SLOs and paging](#24-slos-and-paging)
- [25 Security operations](#25-security-operations)
- [26 Recovery across accounts](#26-recovery-across-accounts)
- [27 Cost ownership](#27-cost-ownership)
- [28 Incident workbook](#28-incident-workbook)
- [29 On-call and change control](#29-on-call-and-change-control)
- [30 End-to-end acceptance](#30-end-to-end-acceptance)

**Do not upgrade a running V3 environment with a blind apply.** Resource addresses changed. Use fresh accounts or a separately reviewed state migration with a backup and zero unintended replacements. The five child modules cover networking, data and backup, registry, event handling and the regional origin. EKS, IAM and the operations host stay in the root. Control Tower, the public edge and selected security services retain deliberate console steps.

**Reading order for a beginner** • First inspect one account without spending. Then budget for the reduced lab. Use a separate learning session for storage and identity. Move to the standard profile in a fresh environment only if you need the capacity or availability exercises. For all optional commands install the indicated CLI tools and verify their versions before use. Never run every code block as one script.

### Start here • choose a stopping point

**Edition 4 · operator checkpoints.** Use a clean folder. Preserve your old environment and state if you already started. These instructions are for a new sandbox. Never point a second checkout at a live backend to see what happens.

| Stop | What you do | Evidence required before continuing |
|---|---|---|
| Study only | Read diagrams and console examples. Extract files locally. | No account needed. Skip all provisioning and release commands. |
| Foundation | Follow sections 1–2. Governance and DNS can already incur fees. | Confirm the member ID, home Region, delegated zone, subscriptions and owner. |
| Before creating the stack | Section 3 through plan review | Validate the AWS provider, inspect the saved plan, review pricing, record a teardown time. |
| Private platform | Finish sections 3–5 | No unexpected plan drift, three Ready (two in learning) nodes, disk remount proof, scoped DB login and closed temporary rules. |
| Application | Section 6 | Git SHA, five image digests, successful checkout, persisted order and negative IAM test. |
| Public edge | Section 7 | Test from an allowed IP and a denied client, including blocked diagnostics paths. |
| Operate and restore | Sections 8–10 | Trace one backup, receive alarm and recovery, restore to an isolated copy. |
| Stop spending | Section 10 teardown | Check both state and the independent console inventory. |

**How to run a block.** Read the whole paragraph first. Copy one block at a time. A prompt or long-running port-forward means the terminal is occupied. Open another shell and follow the resume card. A red status, missing output or an exit code other than the documented one is a stop signal. Never continue by removing a permission check or disabling TLS. If you pause after apply, billing continues.

**Where execution happens.** Laptop = Bash in your clone. Terminal A holds the EKS tunnel. B runs Terraform, Helm and kubectl. C holds the temporary database tunnel. D holds one dashboard port-forward. GitHub-hosted runners have no network path to the Kubernetes API. Console screenshots are examples, not evidence that your stack succeeded.

### How to use this edition

Start with **Governance**. Follow each numbered implementation once. The illustrated subsections explain the same screens in more detail. When a screenshot and a Meridian setting differ, follow the lab value and check the live console before submitting.

- **Perform** means you are making an intentional change. Check the account and Region first.
- **Inspect** means open the resource that Terraform, Helm or Argo CD created. Leave editors with Cancel. Changing the console copy can introduce drift.
- **Verify** means collect evidence. Record the ID, result and time. Never save secret values, one-time passwords, session tokens or full state files in your evidence.
- **Recover** means rehearse in the isolated training account. Identify the protected original and the temporary copy before deletion.

**Reading the figures.** This edition contains 216 numbered reference screenshots across AWS, Argo CD and Grafana. They are linked to their publishers and require internet access. Some show older interfaces, partial panels, other workloads or third-party annotations. They are not captures of your account. Open Full size for small labels and Source for the original context. The screenshots illustrate individual controls. The tables and commands specify the actual configuration. Screens may change or be removed by their publishers.

**First study session.** Read sections 1 and 2 without applying infrastructure. Draw the three subnet tiers from memory. Explain why the state bucket outlives EKS. Then do the first cost review and decide whether to start section 3. The extractor in section 2 creates 57 implementation files in a fresh clone. Run it before adding workflows or other files at the same paths. Keep a separate directory for this edition.

### What runs where

| Where | Owner | When to change it |
|---|---|---|
| Payer account | Control Tower console | Accounts, OUs, identity, guardrails, billing |
| meridian-lab | Terraform | VPC, workers, EKS, access entries, add-ons, data stores, AWS Backup, publisher role, event routing, origin certificate |
| Private Kubernetes API | Operator Helm bootstrap | Controllers, Argo CD, autoscaler and monitoring |
| shop namespace | Argo CD | Service accounts, app chart, credentials mount, rollout settings and image digests |
| Member and global consoles | Operator steps | DNS aliases, viewer certificate, WAF, distribution, operational function, signed API and dashboards |

Keep a local checklist of the account ID, Region, hostnames, deployment revision and created resource IDs. Never record passwords there. **Read section 10 before the first apply.** You need a domain you control, separate email addresses for new accounts and permission to spend money. Each illustrated checkpoint includes a full-size link and a source link. Two additional images show the upstream application. The 25 Mermaid diagrams document this lab.

### How the pieces fit

An AWS account is a permission and billing boundary. A Region contains independent Availability Zones (AZs). A VPC is your IP network. Subnets live in one AZ each. EKS operates the Kubernetes API. EC2 nodes supply CPU and memory. A Deployment keeps copies of a pod running. A Service gives those pods a stable DNS name. Ingress describes the public routing rule. A controller converts that rule into an AWS load balancer. Helm renders Kubernetes objects from templates. Argo CD periodically compares them with the objects actually running.

```mermaid
flowchart TB
  U[Browser] --> D[Route 53 shop record]
  D --> F[CloudFront • viewer ACM in us-east-1]
  W[Global WAF • lab IP allowlist] --> F
  F -->|HTTPS • origin DNS| A[Public ALB • Mumbai ACM • CloudFront prefix list]
  subgraph VPC["10.60.0.0/16 • ap-south-1"]
    A -->|IP targets • port 8080| UI[UI pods]
    subgraph workers["Private EKS workers • AZ a / b / c"]
      UI --> C[Catalog • static seed]
      UI --> T[Carts]
      UI --> X[Checkout]
      X --> O[Orders]
      UI --> O
      P[Pod Identity agent] --> S[Secrets Store CSI]
    end
    subgraph isolated["Data subnets • local routes only"]
      O -->|5432| R[(Multi-AZ RDS PostgreSQL)]
      X -->|6379 TLS| E[(ElastiCache primary + replica)]
    end
    T --> G[DynamoDB gateway endpoint]
    H[SSM tunnel host] --> K[Private EKS API]
    workers --> N[One NAT gateway per AZ]
  end
  G --> B[(DynamoDB carts + GSI)]
  S --> M[Secrets Manager]
  R --> Z[AWS Backup]
  B --> Z
  Z --> EB[EventBridge] --> Q[SQS] --> L[Lambda archiver] --> BU[S3 + KMS]
  L --> SN[SNS on-call]
  Q --> DL[Dead-letter queue]
```

The UI uses HTTP inside the cluster. There is no service mesh here. The AWS-managed control plane sits outside your VPC, with private connectivity through EKS network interfaces. Public subnets have an internet gateway route. Work subnets send outbound traffic through their own AZ’s NAT. Data subnets inherit the VPC’s local-only main table. S3 and DynamoDB use gateway endpoints. The ALB goes directly to pod IPs registered from the UI Service. The DNS lookup in the diagram occurs before the HTTPS request.

![Upstream storefront reference, not a capture of this deployment](https://raw.githubusercontent.com/aws-containers/retail-store-sample-app/v1.6.3/docs/images/screenshot.png)

*Figure 1. Upstream AWS sample storefront. Your products and theme may differ.*

![Original application components](https://raw.githubusercontent.com/aws-containers/retail-store-sample-app/v1.6.3/docs/images/architecture.png)

*Figure 2. Upstream service relationships and available backends. Follow the first diagram for the actual backend selections in this exercise. Images are linked from the Apache-2.0 upstream project and need network access. Open this file in a Mermaid-capable Markdown viewer such as GitHub.*

## 1 Governance

### Decide whether to start

1. Use a new standalone AWS payer account you control, with a payment method, verified phone and recoverable mailbox. Existing company Organization? Ask its platform team for a governed sandbox and start at the account access steps. Do not build another landing zone in their management account.
2. **Cost gate**. Use [AWS Pricing Calculator](https://calculator.aws/) before provisioning. Select Asia Pacific (Mumbai). Enter 1 standard-support EKS cluster, 3 × m6i.xlarge Linux on demand, 180 GiB gp3, 1 × t3.micro, 3 NAT gateways plus GB processed and public IPv4 hours, ALB hours and LCUs, Multi-AZ db.t4g.medium PostgreSQL with 30 GiB, 2 cache.t4g.small nodes, CloudWatch ingestion and observations, Config recording across accounts, Backup, KMS, WAF and DNS. Include inter-AZ transfer, snapshots, public egress and taxes. Compare 8 hours with 730 hours. Some charges persist after compute stops. This stack can cost hundreds of dollars per month or more. It is unsuitable for a free-tier experiment.
3. In the payer console search **Billing and Cost Management → Budgets → Create budget → Customize → Cost budget**. Choose monthly, fixed, all services. Set your actual spending ceiling in USD. Add actual 50%, 80%, 100% and forecast 100% emails. Confirm receipt. Budgets can lag and do not stop resources. Set an independent teardown reminder. Activate Project, Owner and Environment under Cost allocation tags when visible.
4. Secure the root email, register two independent MFA devices under Security credentials, remove any root access keys and complete alternate contacts. Use a temporary administrative role for setup. Reserve root for tasks that require it. Use unique monitored email addresses for each member. Check Organizations account quota, EC2 standard instance vCPU quota (allow peak 9 × 4 plus the tunnel and surge), NAT and EIP quotas, and RDS availability in Service Quotas.

### 1A • Follow the money before launching anything

**Perform once · management account.** Open [Billing](https://console.aws.amazon.com/billing/home) in a separate browser profile labelled Management. Keep a second profile for the workload account. This helps prevent changing accounts in another tab mid-operation. In both profiles open the top-right account menu and record the last four digits of the ID. Check this before every Create or Delete.


**Find the cost controls**

Expand **Budgets and Planning**. Use Budgets for future notification and Cost Explorer for investigating spend that has already occurred. If you get Access denied, request billing access in the payer account.

![Find the cost controls](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0002.png)

*Screen 001 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0002.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0002.png)*


**Open the budget wizard**

Choose **Create budget** once. For an existing organization first search for an existing budget with the same scope.

![Open the budget wizard](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/00012.png)

*Screen 002 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/00012.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/00012.png)*


**Choose the correct wizard**

The illustration highlights the template path. Choose **Customize (advanced)** for this exercise so you can define all four notifications. Choose Cost budget and Next.

![Choose the correct wizard](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0003.png)

*Screen 003 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0003.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0003.png)*


**Name, amount and recipient**

This compact template shows the key inputs. In the advanced form use `meridian-total-monthly`, monthly, recurring, fixed, USD, your approved amount. For a standalone training payer use all services. For shared billing select Linked account and the workload member ID after provisioning, retaining an organization-wide budget as well.

![Name, amount and recipient](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0004.png)

*Screen 004 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0004.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0004.png)*


**Check the budget list**

Add thresholds individually. For 50, 80 and 100 choose Actual, percent of budget. For the last 100 choose Forecasted. Enter your monitored address on each. Review and create. Locate your named row. Forecast data may take time to become available.

![Check the budget list](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0008.png)

*Screen 005 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0008.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0008.png)*


**Interpret budget status**

Open the row and verify the limit and notification recipients. An OK state means the current reported spend is below threshold. It does not establish that AWS has stopped charging.

![Interpret budget status](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0005.png)

*Screen 006 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0005.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0005.png)*


**Worked check.** A hypothetical $100 budget with $58 recorded and $118 forecast should cross actual 50% and forecast 100%. Actual 80% is still pending. After the lab, group Cost Explorer by Service, then usage type. Look specifically for NAT gateway hours, instance hours, storage and log ingestion.

### Launch a landing zone

1. Sign in to **management**. In the Region selector choose **Asia Pacific (Mumbai)**. Open Control Tower → Set up landing zone. Home Region is a long-lived choice. If the wizard reports an existing Config recorder, trail, Identity Center instance or Organization conflict, inspect ownership before proceeding. Never remove an organization trail to clear a wizard warning.
2. Select the current supported landing zone version. Keep governance in Mumbai and include N. Virginia for edge administration where available. Leave Region deny off while learning. Global services and the us-east-1 ACM workflow need explicit consideration before enforcing it. Use the existing Organization if supported or let Control Tower create one with all features.
3. Set foundation OU **Security** and enable **Sandbox** if offered. For versions with selectable integrations enable IAM Identity Center, AWS Config, CloudTrail organization logging and centralized log access. Use **Log Archive** for central logs and **Audit** for security review and Config aggregation where prompted. Supply unique account emails. If your version requests additional integration accounts, provision the requested dedicated accounts. Keep the default service roles and encryption for bootstrap. Record retention choices, for example 365 days central logs and 90 days access logs when offered. Retain existing Identity Center home Region if already configured.
4. Read the review page including organization-wide effects, acknowledge permissions and launch. Wait until Landing zone settings shows the operation succeeded. Check Organizations → AWS accounts for the OU tree. Check Control Tower → Organization for enrollment and Controls for enabled mandatory controls. In CloudTrail → Trails locate the organization trail. In Log Archive → S3 open its destination prefix and confirm log arrival after a harmless API call. In the Config aggregator verify the member accounts appear. Event history alone cannot establish archive delivery.
5. In Control Tower → Organization choose root → Actions → Create organizational unit. Create **Workloads** and register it if needed. Use Sandbox for this exercise. For eventual production create separate NonProd and Prod OUs under Workloads and register both. In Controls library filter by preventive, detective and proactive. Apply available controls for public S3 exposure and encrypted storage to Sandbox first. Check operation status and compliance. Preventive policies can deny an administrator. Detective controls report after changes. Proactive controls apply to supported CloudFormation paths and do not cover every Terraform API request.
6. Control Tower → Account Factory → Network configuration. Disable default VPC creation for new accounts where supported. Choose **Provision account** or **Create account**. Enter `meridian-lab`, a new mailbox, Sandbox OU and the requested Identity Center owner details. Submit once. Monitor Account Factory / Organization and Service Catalog → Provisioned products. Stop if enrollment fails. Look at the failed provisioned product event and underlying StackSet in the indicated Region. Record the 12-digit ID only once Enrolled and compliant. Check for default VPCs without deleting shared resources.

```mermaid
flowchart LR
  M[Management • billing and governance] --> S[Security OU]
  S --> A[Audit • Config aggregation]
  S --> L[Log Archive • organization trail]
  M --> B[Sandbox OU] --> LAB[meridian-lab • all workload steps]
  M --> W[Workloads OU]
  W -. future .-> NP[NonProd account]
  W -. future .-> PR[Prod account]
```

### 1B • Read the Control Tower screens

**Perform the preceding launch once.** These are checkpoints for that same operation. [Control Tower](https://console.aws.amazon.com/controltower/home) has changed across landing-zone versions. The historic setup form below locates shared accounts. Use the integration choices in your current wizard. If a landing zone already exists, open **Landing zone settings** and review its version before touching the setup wizard.


**Shared accounts and home Region**

Write down the management ID, selected home Region, logging mailbox and audit mailbox. The management account is the payer. The log archive holds evidence, and Audit delegates investigation. Each new account needs a distinct address accessible to your organization. Do not paste addresses from the screen.

![Shared accounts and home Region](https://media.amazonwebservices.com/blog/2019/ct_make_lz_4.png)

*Screen 007 · [Full size](https://media.amazonwebservices.com/blog/2019/ct_make_lz_4.png) · [Source](https://aws.amazon.com/blogs/aws/aws-control-tower-set-up-govern-a-multi-account-aws-environment/)*


| Wizard area | Decision for Meridian | What to verify before leaving |
|---|---|---|
| Regions | Mumbai home, govern additional Regions intentionally | Confirm home Region with the owner. Record the list of governed Regions separately. |
| Organization | Existing approved organization or create one | Confirm management ID. A workload member cannot launch the organization landing zone. |
| Logging | Centralized organization trail and Config integration | Record the trail home Region and log bucket owner. Avoid duplicate organization trails. |
| Identity | Existing supported organization instance or enable integrated IAM Identity Center | Record the portal URL and its Region. A second account instance is unnecessary. |
| Governance | Security OU, Sandbox OU and mandatory controls | Confirm controls are enabled and record failures before provisioning members. |
| Review | Review execution roles, service-linked roles and estimated cost | Launch once. Check progress in the landing zone activity or recent operations. |


**Recognize completion**

An example dashboard shows completion and a summary. In your account check the latest operation, enrolled account list and registered OUs together. If stalled, open CloudFormation → StackSets → select the affected Control Tower stack set → Operations → failed account and Region. Read the first failure. Never manually edit a managed stack to force success.

![Recognize completion](https://media2.dev.to/dynamic/image/width%3D800%2Cheight%3D%2Cfit%3Dscale-down%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fzaxn40269fw2p8clozg6.png)

*Screen 008 · [Full size](https://media2.dev.to/dynamic/image/width%3D800%2Cheight%3D%2Cfit%3Dscale-down%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fzaxn40269fw2p8clozg6.png) · [Source](https://dev.to/aws-builders/aws-control-tower-landing-zone-setup-troubleshooting-account-limits-and-kms-policies-45me)*


**Find Account Factory**

Use the left navigation and review **Network configuration** first. Prevent duplicate default networks in vended accounts. Choose Create account only if the workload account has not already been submitted.

![Find Account Factory](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/04/04/Figure5_CreateNewAccount.png)

*Screen 009 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/04/04/Figure5_CreateNewAccount.png) · [Source](https://aws.amazon.com/blogs/mt/automate-account-customization-using-account-factory-customization-in-aws-control-tower/)*


**Fill the member account form**

Account email = new mailbox, display name = `meridian-lab`, owner details = actual authorized operator, managed OU = Sandbox. Use the identity fields your version displays. Review the OU path. A pre-existing account requires enrollment, not a second Create request.

![Fill the member account form](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2022/10/04/cloudops_2180_12.png)

*Screen 010 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2022/10/04/cloudops_2180_12.png) · [Source](https://aws.amazon.com/blogs/mt/bootstrapping-multiple-aws-accounts-for-aws-cdk-using-cloudformation-stacksets/)*


**Decide whether to customize**

Leave blueprint or Account Factory customization disabled for the first run. The illustration shows where optional customization appears. This project deploys the network in section 3. A blueprint creating another VPC or IAM provider would conflict.

![Decide whether to customize](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/04/04/Figure7_AFCFields.png)

*Screen 011 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/04/04/Figure7_AFCFields.png) · [Source](https://aws.amazon.com/blogs/mt/automate-account-customization-using-account-factory-customization-in-aws-control-tower/)*


**Prove governance.** Open Organizations → AWS accounts → expand Sandbox. Match the member ID with Control Tower → Organization. In the member Region open Config → Resources after recording begins. Look for the lab VPC after section 3. In the archive account use a read-only authorized session to follow the organization trail bucket prefix to a recent date and member ID. If you lack archive access, request verification from the audit owner. Store the trail name and timestamp, never the raw security log in the Git repo.

**Why administrator access sometimes fails.** An organization SCP sets an upper bound. A role policy grants permissions inside that bound. A permission boundary or explicit deny can narrow it again. For an unexpected denial collect the AWS action, Region, principal ARN and request ID. Check the member’s inherited SCPs with the governance owner before changing the Terraform role.

### Human access

1. IAM Identity Center → Settings → Authentication. Require MFA. Groups → Create group → `MeridianPlatform`. Create a user, complete the email invitation, enroll MFA and add the user to the group.
2. Multi-account permissions → Permission sets → Create → Predefined → AdministratorAccess. Use a one-hour session if configurable. AWS accounts → select **meridian-lab only** → Assign users or groups → group → permission set → Submit. Give observers ReadOnlyAccess separately. This elevated grant is for provisioning in an isolated account. Remove it after cleanup. For a company split networking, IAM, data, release and read-only roles.
3. Copy AWS access portal URL and SSO Region from Settings. Sign in through the portal. Select the member role. Verify the ID in the top-right menu on every console change. Use Mumbai by default from here on.
4. Route 53 → Hosted zones → Create public hosted zone for an owned subdomain such as `lab.example.org`. In the parent DNS zone add NS for `lab` with the four delegated nameservers. Verify `dig +short NS lab.example.org` returns that set from a public resolver. A zone alone does not register a domain. Substitute your own name throughout. The code looks up this zone.

### 1C • Match a person to an account and a role

**Perform once · Identity Center home Region.** The following screens expand the Human access steps. If an external identity provider manages users, provision the user and group there instead. Never create a second identity for convenience.


**Find the correct identity service**

Open IAM Identity Center. Older documentation says AWS SSO. Check Settings → Identity source and the portal URL. If Control Tower already enabled it, continue with the existing organization instance.

![Find the correct identity service](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/0004.png)

*Screen 012 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/0004.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/0004.png)*


**Start with Groups**

Choose Groups → Create group. Group assignment lets you remove one operator without editing every account policy.

![Start with Groups](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image06.png)

*Screen 013 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image06.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image06.png)*


**Name the platform group**

Enter `MeridianPlatform`. Add a purpose and owner in Description. Leave membership empty if your user does not exist yet.

![Name the platform group](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image07.png)

*Screen 014 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image07.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image07.png)*


**Create a named user**

Choose Users → Add user. For the built-in identity store use an individually monitored email and send a setup invitation. Do not share a password or take a screenshot of a one-time secret.

![Create a named user](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image09.png)

*Screen 015 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image09.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image09.png)*


**Add membership**

Select MeridianPlatform on the group step, review and add user. Finish the invitation in a separate browser and register MFA. Check Groups → MeridianPlatform → Users for your identity.

![Add membership](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image11.png)

*Screen 016 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image11.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image11.png)*


**Open permission sets**

Under Multi-account permissions choose Permission sets → Create permission set. This creates a template for a role. It does not yet grant account access.

![Open permission sets](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image14.png)

*Screen 017 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image14.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image14.png)*


**Select the policy type**

Choose Predefined → AdministratorAccess for this temporary sandbox bootstrap only. For a second read-only operator select ReadOnlyAccess. Never attach both to the same assignment by accident.

![Select the policy type](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image15.png)

*Screen 018 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image15.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image15.png)*


**Limit the session**

Record the exact permission set name. Choose one hour if available. Leave relay state blank. Finish the review page. After expiry use `aws sso login --profile meridian`.

![Limit the session](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image16.png)

*Screen 019 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image16.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image16.png)*


**Target the account**

AWS accounts → expand Sandbox → check only meridian-lab. Check its ID against your worksheet before choosing Assign users or groups.

![Target the account](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image22.png)

*Screen 020 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image22.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image22.png)*


**Assign the group**

Select Groups, search MeridianPlatform, and check the row. Avoid assigning the same user directly as well, which makes offboarding harder.

![Assign the group](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image23.png)

*Screen 021 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image23.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image23.png)*


**Choose one permission set**

Select the sandbox provisioning set. If the list is empty, check which Identity Center instance and Region you opened.

![Choose one permission set](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image24.png)

*Screen 022 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image24.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image24.png)*


**Read the final pairing**

Confirm exactly one member, one group and one permission set. Submit and wait for provisioning. Test through the portal. The account tile should display the assigned role. Record its IAM ARN through the CLI in section 2.

![Read the final pairing](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image25.png)

*Screen 023 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image25.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image25.png)*


**Checkpoint.** User can log in but sees no tile → check group membership and assignment. Tile appears but console access fails → check permission-set provisioning and reauthenticate. Console works but CLI fails → compare CLI SSO Region with the portal Region. The workload Region remains Mumbai.

## 2 Workstation

Use Ubuntu or WSL2 with Bash. Keep all tools in the same Linux environment. Install Git, curl, unzip, jq, DNS tools, Python, PostgreSQL client, AWS CLI v2 and Session Manager plugin. Install [Terraform 1.13.5](https://releases.hashicorp.com/terraform/1.13.5/), [Helm 3.18.6](https://helm.sh/docs/intro/install/), [kubectl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) matching your selected Kubernetes minor and [Docker](https://docs.docker.com/engine/install/ubuntu/). Verify vendor checksums. For WSL enable Docker Desktop integration for the distribution. The [SSM plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) must be on the same PATH as the CLI.

```bash
sudo apt-get update
sudo apt-get install -y git curl unzip jq dnsutils python3 python3-yaml python3-venv openssl postgresql-client
aws --version
session-manager-plugin --version
terraform version
helm version --short
kubectl version --client
docker version
aws configure sso --profile meridian
# Enter the portal URL, Identity Center Region, registration scope sso:account:access,
# workload account, AdministratorAccess, default ap-south-1, JSON.
export AWS_PROFILE=meridian AWS_REGION=ap-south-1 AWS_DEFAULT_REGION=ap-south-1
aws sso login
aws sts get-caller-identity
```

**Create a private repository** named `meridian-platform` with main and README. Clone it. The code blocks marked **File** are complete file contents. Create their parent folders first. Review the extractor and embedded files before executing them. Commands run from the clone root unless noted. You can also extract the marked blocks automatically. Save this document one level above the clone under its delivered name, then run this once in a fresh clone.

```bash
umask 077
python3 - <<'PY'
from pathlib import Path
import re
doc=Path('../Meridian-AWS-Enterprise-V4.md').read_text()
files=re.findall(r'\*\*File\*\* `([.\w/-]+)`\n\n```[^\n]+\n(.*?)\n```',doc,re.S)
if len(files)!=57 or len(dict(files))!=57:
    raise SystemExit("Wrong edition or incomplete document. Expected 57 unique files.")
for name,_ in files:
    p=Path(name)
    if p.is_absolute() or '..' in p.parts or p.exists() or p.is_symlink() or any(a.is_symlink() for a in p.parents):
        raise SystemExit("Unsafe or existing path. Use an empty directory: "+name)
for name,body in files:
    p=Path(name)
    p.parent.mkdir(parents=True,exist_ok=True)
    with p.open('x') as f: f.write(body+'\n')
    print(p)
PY
```

**File** `.gitignore`

```text
**/.terraform/
*.tfstate*
*.tfvars*
*.tfplan
*.auto.tfvars.json
*.backend
.env*
*.pem
*.key
kubeconfig*
source.tgz
render.yaml
*.zip
*.kube
*.tfplan.json
*.tfplan.txt
crash*.log
*.tfstate.*
.terraformrc
*.local
*.tar
*.tgz
__pycache__/
```

### GitHub identity and account-specific inputs

GitHub → repository Settings → Environments → New environment → `publish`. Permit only selected branch `main`. Add reviewers if your plan supports them. Settings → Secrets and variables → Actions → Variables → New repository variable `AWS_ACCOUNT` containing the workload ID. Protect main against force pushes and require PRs after bootstrap. Never give the publisher cluster access.

GitHub can include immutable owner/repo IDs in the OIDC subject. Determine the exact value **before** trusting it. Commit this temporary workflow through the GitHub UI on main, run it from Actions, then pull main locally. It prints only the subject and audience. Delete it after setup. Use the same environment for the release workflow.

```yaml
name: identify
on: workflow_dispatch
permissions: {id-token: write}
jobs:
  identity:
    runs-on: ubuntu-24.04
    environment: publish
    steps:
      - shell: python
        run: |
          import os,json,urllib.request,base64
          url=os.environ["ACTIONS_ID_TOKEN_REQUEST_URL"]+"&audience=sts.amazonaws.com"
          req=urllib.request.Request(url,headers={"Authorization":"Bearer "+os.environ["ACTIONS_ID_TOKEN_REQUEST_TOKEN"]})
          token=json.load(urllib.request.urlopen(req))["value"]
          claims=json.loads(base64.urlsafe_b64decode(token.split(".")[1]+"==="))
          print(claims["sub"],claims["aud"])
```

Replace the example inputs. Re-export them after opening a new terminal. Use the IAM role ARN including its path. STS assumed-role session ARNs are invalid for an EKS access entry.

```bash
export ACCOUNT=111122223333 ZONE=lab.example.org EMAIL=ops@example.org
export SUBJECT='repo:OWNER/meridian-platform:environment:publish'
test "$(aws sts get-caller-identity --query Account --output text)" = "$ACCOUNT" || exit 1
ROLE=$(aws sts get-caller-identity --query Arn --output text | cut -d/ -f2)
ADMIN=$(aws iam get-role --role-name "$ROLE" --query Role.Arn --output text)
echo "$ADMIN"
aws eks describe-cluster-versions --query 'clusterVersions[].[clusterVersion,status,endOfStandardSupportDate]' --output table
# Pick a standard-support minor with all seven add-ons and autoscaler available.
export K8S=1.35
aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName'
aws rds describe-orderable-db-instance-options --engine postgres --db-instance-class db.t4g.medium --query "OrderableDBInstanceOptions[?starts_with(EngineVersion,'16.')].EngineVersion" --output text
```

If 1.35 is unavailable, use a supported minor and update kubectl and the autoscaler together. Check that AZs a, b and c are enabled. Confirm PostgreSQL 16 and Redis 7.1 are orderable before applying. A new account must not already have the GitHub IAM provider or duplicate named resources. Import existing resources deliberately or choose a clean sandbox.

### Preflight • stop a wrong account before writing state

Save the exact subject printed by the temporary workflow. Set the real workload ID as a string with all 12 digits. Set EMAIL to a monitored inbox and ZONE without a final dot. The public NS check compares the four delegated servers with Route 53. A private hosted zone cannot satisfy this test. If a corporate resolver hides the delegation, verify from a trusted public resolver before proceeding. This check cannot determine whether you picked the intended organization. Compare the ID with Account Factory yourself.

**File** `scripts/guard.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
export AWS_PAGER="" AWS_REGION=ap-south-1 AWS_DEFAULT_REGION=ap-south-1
: "${AWS_PROFILE:?select the meridian SSO profile}"
: "${ACCOUNT:?set the 12-digit workload account}"
[[ $ACCOUNT =~ ^[0-9]{12}$ && $ACCOUNT != 111122223333 ]] || { echo "Replace the example account."; exit 1; }
for cmd in aws jq terraform git helm kubectl session-manager-plugin python3 openssl curl psql docker dig; do
  command -v "$cmd" >/dev/null || { echo "Missing: $cmd"; exit 1; }
done
aws --version | grep -q 'aws-cli/2\.'
actual=$(aws sts get-caller-identity --query Account --output text)
[[ $actual == "$ACCOUNT" ]] || { echo "Wrong account: $actual"; exit 1; }
if [[ -n ${AWS_ACCESS_KEY_ID:-} || -n ${AWS_SECRET_ACCESS_KEY:-} ]]; then
  echo "Use a clean SSO shell without competing static credentials."; exit 1
fi
if [[ ${1:-} == initial ]]; then
  : "${ZONE:?provide your delegated public zone}"
  : "${EMAIL:?provide your own operations email}"
  : "${SUBJECT:?paste the exact subject from identify}"
  [[ "$ZONE" != *example.org && "$ZONE" != *. && "$EMAIL" != *example.org && "$SUBJECT" != *OWNER* && "$SUBJECT" != *'*'* ]] || { echo "Example, wildcard or trailing dot remains."; exit 1; }
  id=$(aws route53 list-hosted-zones-by-name --dns-name "$ZONE" --output json |
    jq -er --arg z "$ZONE." '[.HostedZones[]|select(.Name==$z and .Config.PrivateZone==false)]|if length==1 then .[0].Id else error("expected one matching public zone") end')
  wanted=$(aws route53 get-hosted-zone --id "$id" | jq -r '.DelegationSet.NameServers[]'|sed 's/\.$//'|sort)
  actualns=$(dig +short NS "$ZONE"|sed 's/\.$//'|sort)
  [[ -n "$wanted" && "$wanted" == "$actualns" ]] || { echo "Fix delegation or wait for DNS."; exit 1; }
  zones='["ap-south-1a","ap-south-1b","ap-south-1c"]'
  if [[ -f infra/profile.auto.tfvars.json ]] && jq -e '.profile=="learning"' infra/profile.auto.tfvars.json >/dev/null; then
    zones='["ap-south-1a","ap-south-1b"]'
  fi
  aws ec2 describe-availability-zones --filters Name=state,Values=available |
    jq -e --argjson wanted "$zones" '($wanted-[.AvailabilityZones[].ZoneName])==[]' >/dev/null
  docker info >/dev/null
  python3 -c 'import yaml'
  echo "PASS: identity, tools, public delegation, zones and Docker."
  exit 0
fi
vars=infra/lab.auto.tfvars.json
jq -e --arg id "$ACCOUNT" '.account==$id and (.admin|startswith("arn:aws:iam::"+$id+":role/")) and (.addons|length==7) and (.release|length>4)' "$vars" >/dev/null
[[ $(terraform -chdir=infra workspace show) == default ]]
jq -e --arg b "meridian-state-$ACCOUNT-ap-south-1" '.backend.type=="s3" and .backend.config.bucket==$b and .backend.config.key=="lab/meridian.tfstate" and .backend.config.region=="ap-south-1"' infra/.terraform/terraform.tfstate >/dev/null
echo "PASS: workload account $ACCOUNT, default workspace, expected S3 state."
if [[ ${1:-} == cluster ]]; then
  [[ ${KUBECONFIG:-} == "$PWD/meridian.kube" ]]
  [[ $(kubectl config current-context) == meridian ]]
  ep=$(terraform -chdir=infra output -raw endpoint)
  kubectl config view --minify -o json | jq -e --arg host "${ep#https://}" '.clusters[0].cluster | .server=="https://127.0.0.1:9443" and .["tls-server-name"]==$host and (.["insecure-skip-tls-verify"]!=true)' >/dev/null
  kubectl get --raw=/readyz | grep -qx ok
  echo "PASS: tunnel and cluster API."
fi
```

```bash
bash scripts/guard.sh initial
```

**Expected** • PASS for identity, tools, public delegation, zones and Docker. If Docker fails in WSL, enable integration for the same distribution used by Bash. If the account is wrong, clear competing AWS environment credentials and sign in again. If DNS fails, check the parent delegation and retry after DNS updates. Do not create a duplicate zone. Run the state creation commands only once. For an existing exercise resume with the same state bucket and key. Never repoint a failed apply to a fresh state.

### Remote state bootstrap

Terraform records physical IDs in state. State may contain sensitive values. Keep the bucket separate from resources it tracks. The S3 backend stores a temporary lock object while writing. Do not force-unlock an active run.

```bash
set -euo pipefail
export STATE="meridian-state-$ACCOUNT-ap-south-1"
aws s3api create-bucket --bucket "$STATE" --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-public-access-block --bucket "$STATE" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket "$STATE" --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket "$STATE" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
cat > infra/lab.backend <<EOF
bucket = "$STATE"
key = "lab/meridian.tfstate"
region = "ap-south-1"
encrypt = true
use_lockfile = true
allowed_account_ids = ["$ACCOUNT"]
EOF
aws s3api get-bucket-versioning --bucket "$STATE"
```

S3 → bucket → Permissions should show all public access blocked. Allow only platform automation and designated operators to read state and write the lock. Production teams should use a dedicated state account, TLS-only bucket policy, narrowly scoped KMS and audited break-glass recovery. DynamoDB in this lab belongs to carts.

### 2A • Verify the backend and mark the ownership boundary

**Inspect · workload account.** S3 → General purpose buckets → search the exact value of `$STATE`. Open the bucket, not a similarly named bucket in the management account. Do this immediately after the bootstrap commands. The state object itself appears after the first successful state write.


**Public access protection**

Permissions → Block public access. Expect all four blocks on. Some articles illustrate clearing a checkbox for a website. Meridian’s state and archive buckets must keep all four enabled. Cancel the editor.

![Public access protection](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2022/08/19/edit-block-access.png)

*Screen 024 · [Full size](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2022/08/19/edit-block-access.png) · [Source](https://aws.amazon.com/blogs/opensource/scale-your-nextcloud-with-storage-on-amazon-simple-storage-service-amazon-s3/)*


**Version history**

Properties → Bucket Versioning should read Enabled. Default encryption for state is SSE-S3. The separate event bucket uses SSE-KMS. Inspect both after apply to see the difference.

![Version history](https://manula.s3.amazonaws.com/user/20826/img/v221-c05-s05-f24-en.jpeg)

*Screen 025 · [Full size](https://manula.s3.amazonaws.com/user/20826/img/v221-c05-s05-f24-en.jpeg) · [Source](https://manual.mylio.com/24.3/en/topic/use-amazon-aws-with-mylio-photos)*


**Understand the GitHub identity provider**

After section 3 open IAM → Identity providers → token.actions.githubusercontent.com. The equivalent creation fields are OpenID Connect, provider URL `https://token.actions.githubusercontent.com` and audience `sts.amazonaws.com`. If the provider exists before the plan, resolve ownership before applying.

![Understand the GitHub identity provider](https://storage.ghost.io/c/5f/2f/5f2f4d20-2abf-4534-8d40-7aa233aedd43/content/images/2025/05/image-19.png)

*Screen 026 · [Full size](https://storage.ghost.io/c/5f/2f/5f2f4d20-2abf-4534-8d40-7aa233aedd43/content/images/2025/05/image-19.png) · [Source](https://devopscube.com/github-actions-oidc-aws/)*


**Trace the provider to the publisher**

Confirm the audience. Then open Roles → meridian-publish → Trust relationships. Compare the entire sub claim with your workflow output, including case, IDs and environment. Under Permissions locate five repository ARNs. The authentication token action alone needs a wildcard resource.

![Trace the provider to the publisher](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2023/08/28/img1-8.png)

*Screen 027 · [Full size](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2023/08/28/img1-8.png) · [Source](https://aws.amazon.com/blogs/security/validate-iam-policies-by-using-iam-policy-validator-for-aws-cloudformation-and-github-actions/)*


**State exercise.** After the first apply open Objects → lab/ → meridian.tfstate → Versions. Record only version IDs and dates. Do not download or paste the content. A temporary `.tflock` while an operation runs is expected. When a lock appears abandoned, coordinate with the operator and identify its owner and run before taking any recovery action.

## 3 Infrastructure

### Pin platform inputs

Resolve version-dependent values once. Retain the resulting non-secret versions in your approved change record. Rerunning this block can select an upgrade. Review the differences first.

```bash
set -euo pipefail
REL=$(aws ssm get-parameter --name "/aws/service/eks/optimized-ami/$K8S/amazon-linux-2023/x86_64/standard/recommended/release_version" --query Parameter.Value --output text)
ADD='{}'
for name in vpc-cni kube-proxy eks-pod-identity-agent coredns aws-ebs-csi-driver metrics-server amazon-cloudwatch-observability; do
  ver=$(aws eks describe-addon-versions --addon-name "$name" --kubernetes-version "$K8S" |
    jq -er '[.addons[].addonVersions[]|select(any(.compatibilities[];.defaultVersion==true))|.addonVersion][0] // error("no default")')
  ADD=$(jq -c --arg k "$name" --arg v "$ver" '.[$k]=$v' <<<"$ADD")
done
jq -n --arg account "$ACCOUNT" --arg admin "$ADMIN" --arg subject "$SUBJECT" --arg email "$EMAIL" --arg k8s "$K8S" --arg release "$REL" --arg zone "$ZONE" --argjson addons "$ADD" '$ARGS.named' > infra/lab.auto.tfvars.json
curl -fsSL https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.14.1/docs/install/iam_policy.json -o infra/iam_policy.json
echo '16f232c9d9f79366fe949c4550ad517a202380058a9e48d45a4e215044a20a6a  infra/iam_policy.json' | sha256sum -c -
```

### Network and compute

A root module connects five child modules. Each environment must have a different account, state bucket, zone and deployment role. The network uses /20 worker subnets because the VPC CNI normally gives each pod a VPC address. The managed node group creates an EC2 Auto Scaling group. Terraform owns min/max and initial size. Cluster Autoscaler will own desired size. Nodes have encrypted gp3 roots and IMDSv2. A single node group spanning three AZs does not guarantee one node in every AZ at all times.

**File** `infra/main.tf`

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "= 6.75.0" }
  }
  backend "s3" {}
}
variable "account" { type = string }
variable "admin" { type = string }
variable "subject" { type = string }
variable "email" { type = string }
variable "k8s" { type = string }
variable "release" { type = string }
variable "zone" { type = string }
variable "addons" { type = map(string) }
variable "destroy_ok" { default = false }
resource "terraform_data" "boundary" {
  input = var.stage
  lifecycle {
    precondition {
      condition     = var.stage != "prod" || !local.small
      error_message = "Learning capacity is forbidden in prod."
    }
  }
}
provider "aws" {
  region              = "ap-south-1"
  allowed_account_ids = [var.account]
  default_tags {
    tags = { Project = "meridian", Environment = var.stage, Owner = "platform", ManagedBy = "Terraform" }
  }
}
locals {
  n     = "meridian"
  small = var.profile == "learning"
  az    = slice(["ap-south-1a", "ap-south-1b", "ap-south-1c"], 0, local.small ? 2 : 3)
  apps  = toset(["ui", "catalog", "cart", "checkout", "orders"])
}
module "network" {
  source = "./modules/network"
  az     = local.az
  cidr   = var.cidr
  small  = local.small
  name   = local.n
}
locals {
  services = { cluster = "eks", node = "ec2", ops = "ec2", backup = "backup" }
  policies = {
    cluster = ["cluster", "AmazonEKSClusterPolicy"]
    worker  = ["node", "AmazonEKSWorkerNodePolicy"]
    pull    = ["node", "AmazonEC2ContainerRegistryPullOnly"]
    ops     = ["ops", "AmazonSSMManagedInstanceCore"]
    backup  = ["backup", "service-role/AWSBackupServiceRolePolicyForBackup"]
    restore = ["backup", "service-role/AWSBackupServiceRolePolicyForRestores"]
  }
}
resource "aws_iam_role" "svc" {
  for_each           = local.services
  name               = "meridian-${each.key}"
  assume_role_policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Action = "sts:AssumeRole", Principal = { Service = "${each.value}.amazonaws.com" } }] })
}
resource "aws_iam_role_policy_attachment" "svc" {
  for_each   = local.policies
  role       = aws_iam_role.svc[each.value[0]].name
  policy_arn = "arn:aws:iam::aws:policy/${each.value[1]}"
}
resource "aws_cloudwatch_log_group" "eks" {
  name              = "/aws/eks/meridian/cluster"
  retention_in_days = 30
}
resource "aws_eks_cluster" "lab" {
  name                      = local.n
  version                   = var.k8s
  role_arn                  = aws_iam_role.svc["cluster"].arn
  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]
  access_config {
    authentication_mode                         = "API"
    bootstrap_cluster_creator_admin_permissions = false
  }
  vpc_config {
    subnet_ids              = module.network.work
    endpoint_private_access = true
    endpoint_public_access  = false
  }
  depends_on = [aws_iam_role_policy_attachment.svc, aws_cloudwatch_log_group.eks, module.network]
}
resource "aws_eks_access_entry" "admin" {
  cluster_name  = aws_eks_cluster.lab.name
  principal_arn = var.admin
}
resource "aws_eks_access_policy_association" "admin" {
  cluster_name  = aws_eks_cluster.lab.name
  principal_arn = aws_eks_access_entry.admin.principal_arn
  policy_arn    = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
  access_scope { type = "cluster" }
}
locals { sg = aws_eks_cluster.lab.vpc_config[0].cluster_security_group_id }
resource "aws_security_group" "ops" {
  name   = "meridian-ops"
  vpc_id = module.network.vpc
  egress {
    protocol    = "tcp"
    from_port   = 443
    to_port     = 443
    cidr_blocks = ["0.0.0.0/0"]
  }
}
resource "aws_vpc_security_group_ingress_rule" "api" {
  security_group_id            = local.sg
  referenced_security_group_id = aws_security_group.ops.id
  ip_protocol                  = "tcp"
  from_port                    = 443
  to_port                      = 443
}
data "aws_ssm_parameter" "ami" { name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64" }
resource "aws_iam_instance_profile" "ops" { role = aws_iam_role.svc["ops"].name }
resource "aws_instance" "ops" {
  ami                    = data.aws_ssm_parameter.ami.value
  instance_type          = "t3.micro"
  subnet_id              = module.network.work[0]
  iam_instance_profile   = aws_iam_instance_profile.ops.name
  vpc_security_group_ids = [aws_security_group.ops.id]
  metadata_options { http_tokens = "required" }
  root_block_device { encrypted = true }
  tags       = { Name = "meridian-tunnel" }
  depends_on = [module.network]
}
resource "aws_launch_template" "workers" {
  name_prefix = "meridian-"
  metadata_options {
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }
  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      encrypted             = true
      volume_size           = 60
      volume_type           = "gp3"
      delete_on_termination = true
    }
  }
}
resource "aws_eks_node_group" "workers" {
  cluster_name    = aws_eks_cluster.lab.name
  node_group_name = "general"
  node_role_arn   = aws_iam_role.svc["node"].arn
  subnet_ids      = module.network.work
  instance_types  = local.small ? ["m6i.large"] : ["m6i.xlarge"]
  ami_type        = "AL2023_x86_64_STANDARD"
  release_version = var.release
  version         = var.k8s
  launch_template {
    id      = aws_launch_template.workers.id
    version = aws_launch_template.workers.latest_version
  }
  scaling_config {
    desired_size = local.small ? 2 : 3
    min_size     = local.small ? 2 : 3
    max_size     = local.small ? 4 : 9
  }
  update_config { max_unavailable = 1 }
  lifecycle { ignore_changes = [scaling_config[0].desired_size] }
  depends_on = [aws_iam_role_policy_attachment.svc, aws_eks_addon.base]
}
resource "aws_eks_addon" "base" {
  for_each                    = toset(["vpc-cni", "kube-proxy", "eks-pod-identity-agent"])
  cluster_name                = aws_eks_cluster.lab.name
  addon_name                  = each.key
  addon_version               = var.addons[each.key]
  resolve_conflicts_on_create = "OVERWRITE"
  depends_on                  = [aws_eks_pod_identity_association.bind]
}
resource "aws_eks_addon" "extra" {
  for_each                    = toset(["coredns", "aws-ebs-csi-driver", "metrics-server", "amazon-cloudwatch-observability"])
  cluster_name                = aws_eks_cluster.lab.name
  addon_name                  = each.key
  addon_version               = var.addons[each.key]
  resolve_conflicts_on_create = "OVERWRITE"
  depends_on                  = [aws_eks_node_group.workers]
}
output "vpc" { value = module.network.vpc }
output "instance" { value = aws_instance.ops.id }
output "endpoint" { value = aws_eks_cluster.lab.endpoint }

variable "profile" {
  type    = string
  default = "standard"
  validation {
    condition     = contains(["standard", "learning"], var.profile)
    error_message = "Select standard or learning."
  }
}
variable "stage" {
  type    = string
  default = "lab"
  validation {
    condition     = contains(["lab", "dev", "stage", "prod"], var.stage)
    error_message = "Use lab, dev, stage or prod."
  }
}
variable "cidr" {
  type    = string
  default = "10.60.0.0/16"
  validation {
    condition     = can(regex("^10[.][0-9]{1,3}[.]0[.]0/16$", var.cidr)) && can(cidrnetmask(var.cidr))
    error_message = "Use a dedicated 10.x.0.0/16."
  }
}
output "workers" { value = module.network.work }
output "work_routes" { value = module.network.routes }
output "nat_count" { value = module.network.nat_count }
```

### Data and recovery

Standard RDS uses PostgreSQL Multi-AZ with a standby. Learning uses one instance without a standby. It is not an Aurora cluster or a read-scaling solution. Aurora is an alternative design exercise in section 10. Orders gets a dedicated database login. Terraform provisions only the secret container. Redis uses TLS and network isolation but no Redis ACL, a limitation of this sample configuration. The data security group trusts the shared node group. A compromised pod could reach both ports. Apply additional pod security groups or enforced network policies before using sensitive data.

**File** `infra/data.tf`

```hcl
module "data" {
  source     = "./modules/data"
  vpc        = module.network.vpc
  subnets    = module.network.data
  nodes      = local.sg
  backup     = aws_iam_role.svc["backup"].arn
  account    = var.account
  small      = local.small
  destroy_ok = var.destroy_ok
  depends_on = [aws_iam_role_policy_attachment.svc]
}
output "postgres" { value = module.data.postgres }
output "master_secret" { value = module.data.master_secret }
output "redis" { value = module.data.redis }
output "secret" { value = module.data.secret }
output "archive" { value = module.data.archive }
```

### Workload identities and CI

The agent supplies temporary credentials. The node role permits the agent to call EKS Auth. The pod role trusts the EKS Pods service and checks the cluster and service-account session tags. Preserve session tags. A principal able to create pods using a service account can exercise its IAM privileges. Restrict Kubernetes RBAC accordingly. GitHub uses a different trust path via an external OIDC issuer.

**File** `infra/identity.tf`

```hcl
locals {
  pod = {
    cni    = ["kube-system", "aws-node"]
    ebs    = ["kube-system", "ebs-csi-controller-sa"]
    cw     = ["amazon-cloudwatch", "cloudwatch-agent"]
    alb    = ["kube-system", "aws-load-balancer-controller"]
    carts  = ["shop", "carts"]
    orders = ["shop", "orders"]
    scale  = ["kube-system", "cluster-autoscaler"]
  }
  managed = { cni = "AmazonEKS_CNI_Policy", ebs = "AmazonEBSCSIDriverPolicyV2", cw = "CloudWatchAgentServerPolicy" }
}
resource "aws_iam_role" "pod" {
  for_each = local.pod
  name     = "meridian-pod-${each.key}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "pods.eks.amazonaws.com" }, Action = ["sts:AssumeRole", "sts:TagSession"],
    Condition = { StringEquals = { "aws:RequestTag/kubernetes-namespace" = each.value[0], "aws:RequestTag/kubernetes-service-account" = each.value[1], "aws:RequestTag/eks-cluster-name" = local.n } } }]
  })
}
resource "aws_iam_role_policy_attachment" "managed" {
  for_each   = local.managed
  role       = aws_iam_role.pod[each.key].name
  policy_arn = "arn:aws:iam::aws:policy/${each.value}"
}
resource "aws_eks_pod_identity_association" "bind" {
  for_each        = local.pod
  cluster_name    = aws_eks_cluster.lab.name
  namespace       = each.value[0]
  service_account = each.value[1]
  role_arn        = aws_iam_role.pod[each.key].arn
  depends_on      = [aws_iam_role_policy_attachment.managed]
}
resource "aws_iam_role_policy" "alb" {
  role   = aws_iam_role.pod["alb"].id
  policy = file("${path.module}/iam_policy.json")
}
resource "aws_iam_role_policy" "orders" {
  role   = aws_iam_role.pod["orders"].id
  policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Action = ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"], Resource = module.data.secret }] })
}
resource "aws_iam_role_policy" "cart" {
  role   = aws_iam_role.pod["carts"].id
  policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Action = [for a in ["DescribeTable", "GetItem", "PutItem", "UpdateItem", "DeleteItem", "Query", "Scan", "BatchWriteItem", "BatchGetItem"] : "dynamodb:${a}"], Resource = [module.data.table, "${module.data.table}/index/*"] }] })
}
resource "aws_iam_role_policy" "scale" {
  role = aws_iam_role.pod["scale"].id
  policy = jsonencode({ Version = "2012-10-17", Statement = [
    { Effect = "Allow", Action = ["autoscaling:DescribeAutoScalingGroups", "autoscaling:DescribeAutoScalingInstances", "autoscaling:DescribeLaunchConfigurations", "autoscaling:DescribeScalingActivities", "autoscaling:DescribeTags", "ec2:DescribeImages", "ec2:DescribeInstanceTypes", "ec2:DescribeLaunchTemplateVersions", "ec2:GetInstanceTypesFromInstanceRequirements", "eks:DescribeNodegroup"], Resource = "*" },
    { Effect = "Allow", Action = ["autoscaling:SetDesiredCapacity", "autoscaling:TerminateInstanceInAutoScalingGroup"], Resource = "*", Condition = { StringEquals = { "aws:ResourceTag/k8s.io/cluster-autoscaler/meridian" = "owned", "aws:ResourceTag/k8s.io/cluster-autoscaler/enabled" = "true" } } }
  ] })
}
module "registry" {
  source     = "./modules/registry"
  apps       = local.apps
  destroy_ok = var.destroy_ok
}
resource "aws_iam_openid_connect_provider" "gh" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}
resource "aws_iam_role" "ci" {
  name               = "meridian-publish"
  assume_role_policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Principal = { Federated = aws_iam_openid_connect_provider.gh.arn }, Action = "sts:AssumeRoleWithWebIdentity", Condition = { StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com", "token.actions.githubusercontent.com:sub" = var.subject } } }] })
}
resource "aws_iam_role_policy" "ci" {
  role = aws_iam_role.ci.id
  policy = jsonencode({ Version = "2012-10-17", Statement = [
    { Effect = "Allow", Action = "ecr:GetAuthorizationToken", Resource = "*" },
    { Effect = "Allow", Action = [for a in ["BatchCheckLayerAvailability", "InitiateLayerUpload", "UploadLayerPart", "CompleteLayerUpload", "PutImage", "BatchGetImage", "GetDownloadUrlForLayer", "DescribeImages", "DescribeImageScanFindings"] : "ecr:${a}"], Resource = module.registry.arns }
  ] })
}
```

### Events and edge prerequisites

The managed CloudFront prefix list consumes substantial security group rule quota. This dedicated SG only admits port 443 from that list. It identifies CloudFront infrastructure, not a particular distribution. Section 7 binds the origin to your distribution with a separate header check.

**File** `infra/ops.tf`

```hcl
module "events" {
  source = "./modules/events"
  email  = var.email
}
module "origin" {
  source = "./modules/origin"
  zone   = var.zone
  vpc    = module.network.vpc
  cidr   = var.cidr
}
output "topic" { value = module.events.topic }
output "edge" { value = module.origin.edge }
output "cert" { value = module.origin.cert }
```

### Child module implementations

Each directory owns one resource group. Module inputs carry IDs rather than searching by an ambiguous name. Read network first, then the data, event, origin and registry modules. The extractor creates all directories.

**File** `infra/modules/data/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.75.0, < 7.0" }
  }
}
variable "vpc" { type = string }
variable "subnets" { type = list(string) }
variable "nodes" { type = string }
variable "backup" { type = string }
variable "account" { type = string }
variable "small" { type = bool }
variable "destroy_ok" { type = bool }
resource "aws_security_group" "data" {
  name   = "meridian-data"
  vpc_id = var.vpc
}
resource "aws_vpc_security_group_ingress_rule" "data" {
  for_each                     = toset(["5432", "6379"])
  security_group_id            = aws_security_group.data.id
  referenced_security_group_id = var.nodes
  ip_protocol                  = "tcp"
  from_port                    = tonumber(each.key)
  to_port                      = tonumber(each.key)
}
resource "aws_db_subnet_group" "db" { subnet_ids = var.subnets }
resource "aws_db_instance" "orders" {
  identifier                      = "meridian-orders"
  engine                          = "postgres"
  engine_version                  = "16"
  instance_class                  = var.small ? "db.t4g.small" : "db.t4g.medium"
  allocated_storage               = 30
  max_allocated_storage           = 100
  storage_type                    = "gp3"
  storage_encrypted               = true
  db_name                         = "orders"
  username                        = "dbowner"
  manage_master_user_password     = true
  multi_az                        = !var.small
  publicly_accessible             = false
  db_subnet_group_name            = aws_db_subnet_group.db.name
  vpc_security_group_ids          = [aws_security_group.data.id]
  backup_retention_period         = 7
  backup_window                   = "18:00-19:00"
  maintenance_window              = "sun:20:00-sun:21:00"
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  deletion_protection             = !var.destroy_ok
  skip_final_snapshot             = false
  final_snapshot_identifier       = "meridian-final-${var.account}"
  copy_tags_to_snapshot           = true
}
resource "aws_elasticache_subnet_group" "db" {
  name       = "meridian"
  subnet_ids = var.subnets
}
resource "aws_elasticache_replication_group" "cache" {
  replication_group_id       = "meridian"
  description                = "Checkout sessions"
  engine                     = "redis"
  engine_version             = "7.1"
  node_type                  = "cache.t4g.small"
  num_cache_clusters         = var.small ? 1 : 2
  automatic_failover_enabled = !var.small
  multi_az_enabled           = !var.small
  transit_encryption_enabled = true
  at_rest_encryption_enabled = true
  subnet_group_name          = aws_elasticache_subnet_group.db.name
  security_group_ids         = [aws_security_group.data.id]
}
resource "aws_dynamodb_table" "cart" {
  name         = "meridian-cart"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"
  dynamic "attribute" {
    for_each = toset(["id", "customerId"])
    content {
      name = attribute.value
      type = "S"
    }
  }
  global_secondary_index {
    name            = "idx_global_customerId"
    hash_key        = "customerId"
    projection_type = "ALL"
  }
  point_in_time_recovery { enabled = true }
  deletion_protection_enabled = !var.destroy_ok
}
resource "aws_secretsmanager_secret" "orders" {
  name                    = "meridian/orders-app"
  recovery_window_in_days = 7
}
resource "aws_kms_key" "audit" {
  description             = "Meridian archive"
  enable_key_rotation     = true
  deletion_window_in_days = 30
}
resource "aws_s3_bucket" "audit" { bucket = "meridian-events-${var.account}" }
resource "aws_s3_bucket_public_access_block" "audit" {
  bucket                  = aws_s3_bucket.audit.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_versioning" "audit" {
  bucket = aws_s3_bucket.audit.id
  versioning_configuration { status = "Enabled" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "audit" {
  bucket = aws_s3_bucket.audit.id
  rule {
    bucket_key_enabled = true
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.audit.arn
    }
  }
}
resource "aws_backup_vault" "db" { name = "meridian-daily" }
resource "aws_backup_plan" "db" {
  name = "meridian"
  rule {
    rule_name         = "daily"
    target_vault_name = aws_backup_vault.db.name
    schedule          = "cron(0 1 * * ? *)"
    lifecycle { delete_after = 14 }
  }
}
resource "aws_backup_selection" "db" {
  name         = "orders-cart"
  iam_role_arn = var.backup
  plan_id      = aws_backup_plan.db.id
  resources    = [aws_db_instance.orders.arn, aws_dynamodb_table.cart.arn]

}
output "postgres" { value = aws_db_instance.orders.endpoint }
output "master_secret" { value = aws_db_instance.orders.master_user_secret[0].secret_arn }
output "redis" { value = "${aws_elasticache_replication_group.cache.primary_endpoint_address}:6379" }
output "secret" { value = aws_secretsmanager_secret.orders.arn }
output "archive" { value = aws_s3_bucket.audit.id }

output "table" { value = aws_dynamodb_table.cart.arn }
```

**File** `infra/modules/events/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.75.0, < 7.0" }
  }
}
variable "email" { type = string }
resource "aws_sns_topic" "ops" { name = "meridian-oncall" }
resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.ops.arn
  protocol  = "email"
  endpoint  = var.email
}
resource "aws_sqs_queue" "dlq" {
  name                      = "meridian-dead"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}
resource "aws_sqs_queue" "events" {
  name                       = "meridian-events"
  sqs_managed_sse_enabled    = true
  visibility_timeout_seconds = 180
  redrive_policy             = jsonencode({ deadLetterTargetArn = aws_sqs_queue.dlq.arn, maxReceiveCount = 5 })
}
resource "aws_cloudwatch_event_rule" "backup" {
  name          = "meridian-backup-events"
  event_pattern = jsonencode({ source = ["aws.backup"], "detail-type" = ["Backup Job State Change"] })
}
resource "aws_sqs_queue_policy" "events" {
  queue_url = aws_sqs_queue.events.url
  policy    = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Principal = { Service = "events.amazonaws.com" }, Action = "sqs:SendMessage", Resource = aws_sqs_queue.events.arn, Condition = { ArnEquals = { "aws:SourceArn" = aws_cloudwatch_event_rule.backup.arn } } }] })
}
resource "aws_cloudwatch_event_target" "events" {
  rule       = aws_cloudwatch_event_rule.backup.name
  arn        = aws_sqs_queue.events.arn
  depends_on = [aws_sqs_queue_policy.events]
}
resource "aws_cloudwatch_metric_alarm" "queue" {
  for_each            = { dead = [aws_sqs_queue.dlq.name, "ApproximateNumberOfMessagesVisible", 0], lag = [aws_sqs_queue.events.name, "ApproximateAgeOfOldestMessage", 300] }
  alarm_name          = "meridian-${each.key}"
  namespace           = "AWS/SQS"
  dimensions          = { QueueName = each.value[0] }
  metric_name         = each.value[1]
  statistic           = "Maximum"
  comparison_operator = "GreaterThanThreshold"
  threshold           = each.value[2]
  period              = 60
  evaluation_periods  = 2
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.ops.arn]
  ok_actions          = [aws_sns_topic.ops.arn]
}

output "topic" { value = aws_sns_topic.ops.arn }
```

**File** `infra/modules/network/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.75.0, < 7.0" }
  }
}
variable "az" { type = list(string) }
variable "cidr" { type = string }
variable "small" { type = bool }
variable "name" { type = string }
resource "aws_vpc" "v" {
  cidr_block           = var.cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  tags                 = { Name = var.name }
}
resource "aws_internet_gateway" "ig" { vpc_id = aws_vpc.v.id }
resource "aws_subnet" "public" {
  count             = length(var.az)
  vpc_id            = aws_vpc.v.id
  availability_zone = var.az[count.index]
  cidr_block        = cidrsubnet(aws_vpc.v.cidr_block, 8, count.index)
  tags              = { Name = "edge-${count.index}", "kubernetes.io/role/elb" = "1" }
}
resource "aws_subnet" "work" {
  count             = length(var.az)
  vpc_id            = aws_vpc.v.id
  availability_zone = var.az[count.index]
  cidr_block        = cidrsubnet(aws_vpc.v.cidr_block, 4, 1 + count.index)
  tags              = { Name = "work-${count.index}", "kubernetes.io/role/internal-elb" = "1" }
}
resource "aws_subnet" "db" {
  count             = length(var.az)
  vpc_id            = aws_vpc.v.id
  availability_zone = var.az[count.index]
  cidr_block        = cidrsubnet(aws_vpc.v.cidr_block, 8, 64 + count.index)
  tags              = { Name = "data-${count.index}" }
}
resource "aws_route_table" "edge" {
  vpc_id = aws_vpc.v.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.ig.id
  }
}
resource "aws_route_table_association" "edge" {
  count          = length(var.az)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.edge.id
}
resource "aws_eip" "nat" {
  count  = var.small ? 1 : length(var.az)
  domain = "vpc"
}
resource "aws_nat_gateway" "nat" {
  count         = var.small ? 1 : length(var.az)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  depends_on    = [aws_internet_gateway.ig, aws_route_table_association.edge]
}
resource "aws_route_table" "work" {
  count  = length(var.az)
  vpc_id = aws_vpc.v.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat[var.small ? 0 : count.index].id
  }
}
resource "aws_route_table_association" "work" {
  count          = length(var.az)
  subnet_id      = aws_subnet.work[count.index].id
  route_table_id = aws_route_table.work[count.index].id
}
resource "aws_vpc_endpoint" "gateway" {
  for_each        = toset(["s3", "dynamodb"])
  service_name    = "com.amazonaws.ap-south-1.${each.key}"
  vpc_id          = aws_vpc.v.id
  route_table_ids = aws_route_table.work[*].id
}

output "vpc" { value = aws_vpc.v.id }
output "work" { value = aws_subnet.work[*].id }
output "data" { value = aws_subnet.db[*].id }
output "edge" { value = aws_subnet.public[*].id }
output "nat_count" { value = length(aws_nat_gateway.nat) }
output "routes" { value = aws_route_table.work[*].id }
```

**File** `infra/modules/origin/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.75.0, < 7.0" }
  }
}
variable "zone" { type = string }
variable "vpc" { type = string }
variable "cidr" { type = string }
data "aws_route53_zone" "public" {
  name         = var.zone
  private_zone = false
}
resource "aws_acm_certificate" "origin" {
  domain_name       = "origin.${var.zone}"
  validation_method = "DNS"
  lifecycle { create_before_destroy = true }
}
resource "aws_route53_record" "proof" {
  for_each = { for d in aws_acm_certificate.origin.domain_validation_options : d.domain_name => d }
  zone_id  = data.aws_route53_zone.public.zone_id
  name     = each.value.resource_record_name
  type     = each.value.resource_record_type
  ttl      = 300
  records  = [each.value.resource_record_value]
}
resource "aws_acm_certificate_validation" "origin" {
  certificate_arn         = aws_acm_certificate.origin.arn
  validation_record_fqdns = [for r in aws_route53_record.proof : r.fqdn]
}
data "aws_ec2_managed_prefix_list" "cf" { name = "com.amazonaws.global.cloudfront.origin-facing" }
resource "aws_security_group" "edge" {
  name   = "meridian-cloudfront"
  vpc_id = var.vpc
  ingress {
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    prefix_list_ids = [data.aws_ec2_managed_prefix_list.cf.id]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.cidr]
  }
}
output "edge" { value = aws_security_group.edge.id }
output "cert" { value = aws_acm_certificate_validation.origin.certificate_arn }
```

**File** `infra/modules/registry/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.75.0, < 7.0" }
  }
}
variable "apps" { type = set(string) }
variable "destroy_ok" { type = bool }
resource "aws_ecr_repository" "app" {
  for_each             = var.apps
  name                 = "meridian/${each.key}"
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration { scan_on_push = true }
  force_delete = var.destroy_ok
}

output "arns" { value = [for r in aws_ecr_repository.app : r.arn] }
```

### Apply in the workload account

Check the chosen profile from chapter 13 now. These commands use the standard profile unless you selected an override.

```bash
set -euo pipefail
terraform -chdir=infra fmt -recursive -check
terraform -chdir=infra init -backend-config=lab.backend
terraform -chdir=infra validate
bash scripts/guard.sh
terraform -chdir=infra plan -lock-timeout=5m -out=lab.tfplan
terraform -chdir=infra show lab.tfplan
```

#### Read the plan before authorizing spend

Do not continue on a validation error. For `Failed to load plugin schemas` inspect the platform and provider binary, then try a supported local shell. A successful formatter cannot establish that an AWS argument is valid. Never paste plan JSON into a public issue.

| Review item | Expected | Stop if |
|---|---|---|
| Provider and state | Same intended member, ap-south-1 and lab/meridian.tfstate | Another workspace, payer or unfamiliar bucket |
| Network | 9 subnets, 3 NAT gateways and 3 EIPs (learning 6 subnets, 1 NAT and 1 EIP) | Unexpected public node addresses or overlapping enterprise CIDRs |
| EKS | Private endpoint, designated admin and 3 initial workers (learning 2) | Wrong principal path or unsupported version |
| Storage | Protected RDS and DynamoDB, 2 cache nodes (learning 1) | Final snapshot skipped or deletion protection disabled |
| IAM | 7 distinct pod associations and a single trusted GitHub subject | Business secrets granted to nodes or an unknown publisher |
| Cost | Approved hourly and residual items | No owner or no cleanup time |

The [Terraform saved-plan workflow](https://developer.hashicorp.com/terraform/cli/commands/apply) treats a saved plan as approval. This wrapper adds a typed confirmation and rejects deletions during the build. It checks scope, not whether every individual change makes sense. Review the whole plan. If the state changed or a plan is stale, discard it and generate a new plan. Run on a private terminal.

**File** `scripts/approve.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
bash scripts/guard.sh
case "${1:-}" in
  build) plan=lab.tfplan ;;
  unlock) plan=unlock.tfplan ;;
  destroy) plan=remove.tfplan ;;
  *) echo 'Use build, unlock or destroy'; exit 2 ;;
esac
tf(){ terraform -chdir=infra "$@"; }
tf show -json "$plan" | jq -e --arg id "$ACCOUNT" --arg mode "$1" '
  .variables.account.value==$id and
  .variables.destroy_ok.value==($mode!="build") and
  ([.resource_changes[]? | select(.mode=="managed" and .change.actions!=["no-op"])] as $changes |
    ($changes|length)>0 and
    all($changes[];
      if $mode=="build" then (.change.actions|index("delete")==null)
      elif $mode=="destroy" then .change.actions==["delete"]
      else (.change.actions==["update"] and (.type=="aws_ecr_repository" or .type=="aws_db_instance" or .type=="aws_dynamodb_table")) end
    ))' >/dev/null || { echo "Plan is empty or outside this exercise. Inspect again."; exit 1; }
before=$(sha256sum "infra/$plan")
tf show -no-color "$plan"
read -r -p "Type $1 $ACCOUNT after reviewing every change: " answer </dev/tty
[[ "$answer" == "$1 $ACCOUNT" && "$before" == "$(sha256sum "infra/$plan")" ]] || exit 1
tf apply -lock-timeout=5m "$plan"
rm -f "infra/$plan"
```

**Billable step.** Proceed only after that review. Run from the clone root. The confirmation must contain your actual member ID.

```bash
bash scripts/approve.sh build
```

**Verify after apply.** Use this branch to handle Terraform’s detailed exit codes even in a shell with `set -e`.

```bash
terraform -chdir=infra output
rc=0
terraform -chdir=infra plan -detailed-exitcode || rc=$?
case "$rc" in
  0) echo 'PASS: no changes' ;;
  2) echo 'STOP: compare the proposed changes before continuing' ;;
  *) echo 'STOP: plan failed' ;;
esac
```

Exit 0 means no changes, 2 means investigate drift, 1 is an error. Commit `.terraform.lock.hcl` and the controller policy. Never commit plans. Confirm the SNS subscription email. If creation stalls, examine EKS → cluster → Add-ons → Health issues, EC2 → Auto Scaling Groups → Activity and RDS → Events. After a partial failure fix the cause, create a fresh plan against the same state, and apply only the remaining changes. Do not routinely use target or delete the state.

**Console walkthrough**. VPC → Your VPCs → meridian → Resource map. Select each public table and check 0/0 → IGW. Each work table must point to its local NAT (learning uses the shared NAT in edge-0) and show two prefix-list routes. Data subnets should use the local-only main table. EC2 → Instances → meridian-tunnel has no public address and no inbound rule. EKS → meridian → Networking shows private only. Compute → general → three Ready (two in learning) nodes once bootstrapped. RDS → meridian-orders → Connectivity shows Publicly accessible No. Open DynamoDB → meridian-cart → Indexes and confirm `idx_global_customerId` is Active. In Backup → Settings enable service opt-in for RDS and DynamoDB if needed. Check the plan selection includes both ARNs.


### 3A • Reconstruct the network from the console

**Inspect after apply · Mumbai.** The screenshots include creation forms so you can learn what the code means. Open details on your existing resource. If you open a create or edit form for comparison, cancel it without saving. The example resource names and highlighted selections belong to other labs.


**Identify the VPC**

Open VPC → Your VPCs. Filter by Name meridian and copy the VPC ID. Use that ID as your filter throughout this exercise. The default VPC can look deceptively similar.

![Identify the VPC](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-2.png)

*Screen 028 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-2.png)*


**Read the VPC fields**

The equivalent choice is VPC only, manual IPv4 CIDR `10.60.0.0/16`, no IPv6 allocation, default tenancy. VPC and more would create additional resources managed outside this state.

![Read the VPC fields](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-3.png)

*Screen 029 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-3.png)*


**Orient yourself on the resource map**

Select the VPC → Resource map. Follow the line from a subnet to its route table and gateway. Count nine explicit subnets in standard or six in learning. A main route table exists even when you do not create one explicitly.

![Orient yourself on the resource map](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-5.png)

*Screen 030 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-5.png)*


**Confirm both DNS settings**

Actions → Edit VPC settings. DNS resolution and DNS hostnames must both be enabled. These help private EKS endpoint resolution. Cancel. If either is disabled, compare the plan with the deployed VPC before opening any network ports.

![Confirm both DNS settings](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-6.png)

*Screen 031 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-6.png)*


#### Read the subnet plan

The table uses standard lab defaults. In learning omit the last row and use edge-0 for all NAT traffic. For Dev, Stage and Prod substitute the second octet from the selected profile throughout the table. The first architecture diagram describes standard capacity.

| AZ | Public ALB and NAT | Private workers and ENIs | Isolated data |
|---|---|---|---|
| ap-south-1a | edge-0 · 10.60.0.0/24 | work-0 · 10.60.16.0/20 | data-0 · 10.60.64.0/24 |
| ap-south-1b | edge-1 · 10.60.1.0/24 | work-1 · 10.60.32.0/20 | data-1 · 10.60.65.0/24 |
| ap-south-1c | edge-2 · 10.60.2.0/24 | work-2 · 10.60.48.0/20 | data-2 · 10.60.66.0/24 |

A /20 contains 4,096 addresses. With the usual five AWS-reserved addresses it begins with 4,091 usable IPs. Compare this to a /24 with 251 usable addresses. Every NAT, network interface or assigned pod address changes the available count. Node CPU headroom does not guarantee free pod addresses.


**Filter by VPC**

Subnets → filter VPC ID. Use the table preferences to show AZ, available IPv4 addresses, IPv4 CIDR and route table. Sort by name. Count three rows per tier in standard and two in learning.

![Filter by VPC](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-1.png)

*Screen 032 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-1.png)*


**Verify the parent network**

The create form shows where the parent is selected. A subnet created in the wrong VPC cannot be fixed by changing its Name tag.

![Verify the parent network](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-2.png)

*Screen 033 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-2.png)*


**Match one row precisely**

Open work-0. Verify ap-south-1a and 10.60.16.0/20. Under Tags look for `kubernetes.io/role/internal-elb=1`. On edge-0 look for `kubernetes.io/role/elb=1`. Do not tag data subnets for load balancer discovery.

![Match one row precisely](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-3.png)

*Screen 034 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-3.png)*


**Inspect subnet actions**

Open Actions → Edit subnet settings. Confirm automatic public IPv4 assignment is off on workers and data. Leave it off on edge subnets too in this design. The public ALB and NAT allocate their own public addresses. Cancel.

![Inspect subnet actions](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-9.png)

*Screen 035 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-9.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-9.png)*


**Check the full list**

Record the actual IDs against the applicable cells above. Check that each named subnet occupies the expected AZ and that no duplicate CIDR appears. Visible examples may show fewer subnets.

![Check the full list](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-8.png)

*Screen 036 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-8.png)*


#### Route one packet yourself


**Find the internet gateway**

VPC → Internet gateways. Locate the row whose attached VPC is your recorded VPC. A search by friendly name may miss an untagged resource.

![Find the internet gateway](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-1.png)

*Screen 037 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-1.png)*


**Verify attachment**

Expect Attached and the exact VPC ID. An attached gateway alone does not give a private instance a public address.

![Verify attachment](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-5.png)

*Screen 038 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-5.png)*


**Identify the route tables**

Filter by VPC. Expect the main table, one shared edge table and one work table per selected AZ. Record each route table ID. Use subnet associations to distinguish them.

![Identify the route tables](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-1.png)

*Screen 039 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-1.png)*


**Recognize the local route**

Every table needs the VPC-local route. The data subnets use the main table implicitly. Inspect that table for any unexpected default route.

![Recognize the local route](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-3.png)

*Screen 040 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-3.png)*


**Interpret the default route**

On the edge table the destination is `0.0.0.0/0` and target type Internet Gateway. Verify the target matches the ID above. Route status must be Active.

![Interpret the default route](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-5.png)

*Screen 041 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-5.png)*


**Read subnet associations**

Open Subnet associations and distinguish Explicit from Subnets without explicit associations. Only the edge subnets belong to the shared edge table.

![Read subnet associations](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-6.png)

*Screen 042 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-6.png)*


**Cross-check IDs, not display names**

The association editor shows eligible subnets. Compare with your worksheet. Cancel instead of saving. A work subnet accidentally bound here loses its intended NAT path.

![Cross-check IDs, not display names](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-7.png)

*Screen 043 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-7.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-7.png)*


**Check Elastic IP allocations**

VPC → Elastic IPs. Match one allocation per NAT gateway. Each allocation is billed while retained. Record the public IPs if using the optional synthetic probe.

![Check Elastic IP allocations](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img1.png)

*Screen 044 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img1.png)*


**Read NAT gateway placement**

VPC → NAT gateways → filter by VPC. Each gateway should be public and in an edge subnet with its own allocation. The screenshot shows creation controls. Check equivalent values in Details.

![Read NAT gateway placement](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-5.png)

*Screen 045 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-5.png)*


**Confirm availability**

Wait for Available. Record the gateway ID and subnet ID together. Pending does not mean worker egress is usable. For Failed check the failure message, EIP quota and internet gateway attachment.

![Confirm availability](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-7.png)

*Screen 046 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-7.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-7.png)*


**Check private associations**

For the work-1 table, the only explicitly associated worker subnet should be work-1. Repeat for work-0 and, on standard only, work-2.

![Check private associations](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img12.png)

*Screen 047 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img12.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img12.png)*


**Follow a private default route**

Select each work table → Routes. Destination 0/0 must point to the NAT in the same AZ on standard and the single NAT in edge-0 on learning. Observe the separate prefix-list routes for DynamoDB and S3. A more specific prefix route wins over the default.

![Follow a private default route](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img14.png)

*Screen 048 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img14.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img14.png)*


**Validate the complete path**

Trace work-1 → NAT in edge-1 (learning uses edge-0) → edge route table → IGW. Then VPC → Endpoints → open S3 and DynamoDB. Each should be Gateway, Available and associated with every work table in the selected profile. No endpoint ENI is required for these gateway endpoints.

![Validate the complete path](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img15.png)

*Screen 049 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img15.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img15.png)*


**Solved incident.** Only pods in AZ b fail to pull an external image. First compare work-1’s associated route table with work-0. Next check NAT state and the route from edge-1. If S3 calls still work, the gateway endpoint explains why they survive an internet-egress problem. Do not change IAM until the actual failure distinguishes a timeout from an authorization error.

#### Inspect security groups and the operator host


**Start from the network interface**

EC2 → Network Interfaces. Select an interface from a worker and open its security group link. Compare the ID with EKS → meridian → Networking → Cluster security group. A matching display name alone proves nothing.

![Start from the network interface](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-1.png)

*Screen 050 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-1.png)*


**Inspect the group scope**

Open meridian-ops. Verify it belongs to the Meridian VPC. Inbound should be empty. Outbound should contain TCP 443 to the IPv4 default destination except during the short database bootstrap window.

![Inspect the group scope](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-2.png)

*Screen 051 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-2.png)*


**Read a security group reference**

In meridian-data find TCP 5432 and 6379. Source is the EKS cluster SG ID. The pictured port may be SSH or another example. Never copy that port. A source SG matches attached interfaces, it does not authenticate a database user.

![Read a security group reference](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-8.png)

*Screen 052 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/5-Security-Group/SG-8.png)*


**Identify the operator AMI**

EC2 → Instances → meridian-tunnel → Details. Compare the Amazon Linux 2023 x86_64 AMI with the Systems Manager public parameter. The host has a private address and no SSH key requirement.

![Identify the operator AMI](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img11.png)

*Screen 053 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img11.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img11.png)*


**Check instance networking**

Networking shows work-0, a private IPv4 and no public IPv4. Security shows meridian-ops and an instance profile backed by meridian-ops. If the wizard illustration suggests a key or public IP, leave both absent.

![Check instance networking](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img13.png)

*Screen 054 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img13.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/1-Create-EC2-Server/EC2-img13.png)*


**Find the instance through Systems Manager**

Systems Manager → Fleet Manager → Managed nodes. Paste the EC2 ID. Status must be Online. For an absent row check SSM Agent, instance profile, DNS and outbound HTTPS. A Windows remote desktop option in the example is irrelevant for this Linux host.

![Find the instance through Systems Manager](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2023/06/19/fleetmanager.png)

*Screen 055 · [Full size](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2023/06/19/fleetmanager.png) · [Source](https://aws.amazon.com/blogs/big-data/ingest-transform-and-deliver-events-published-by-amazon-security-lake-to-amazon-opensearch-service/)*


### 3B • Inspect the Kubernetes control plane


**Verify the endpoint mode**

EKS → Clusters → meridian → Networking. Verify endpoint access Private, expected VPC, cluster SG and the profile’s work subnet IDs. Compare IDs with your worksheet. A redacted value in the picture is not a value to enter.

![Verify the endpoint mode](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AoWM5FjIWK2Gs1-y8V5Jfqw.png)

*Screen 056 · [Full size](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AoWM5FjIWK2Gs1-y8V5Jfqw.png) · [Source](https://medium.com/%40leocherian/amazon-eks-cluster-with-private-endpoint-e1c70ea1be5f)*


**Read the cluster strip**

Check Active, Kubernetes version and support status before changing add-ons. Record the endpoint and access mode. The console may show a different Kubernetes minor than your pinned input.

![Read the cluster strip](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-observability-tab.webp)

*Screen 057 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-observability-tab.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-observability-tab.webp)*


**Read managed node capacity**

Compute → Node groups → general → Details. Minimum 3, initial desired 3, maximum 9. The screenshot shows the edit view. Cancel it. After autoscaling, desired may differ. Check EC2 → Auto Scaling groups → Activity before treating this as drift.

![Read managed node capacity](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/compute/managed-node-groups/basics/added-nodes.webp)

*Screen 058 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/compute/managed-node-groups/basics/added-nodes.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/fundamentals/compute/managed-node-groups/basics/added-nodes.webp)*


| Console field | Expected lab state | If different |
|---|---|---|
| Compute mode | Standard managed node group, no Auto Mode resources | Check the selected cluster and Terraform owner. |
| Node image | Amazon Linux 2023 x86_64 standard | Compare release_version from SSM and the group AMI release. |
| Instance and storage | m6i.xlarge (learning m6i.large), encrypted 60 GiB gp3 | Follow the actual launch template version to EC2. |
| Access | API mode, explicit platform role with cluster scope | Recheck Identity Center role ARN and EKS access policy. |
| Node IAM | Worker and ECR pull permissions | Check node role separately from orders and carts roles. |
| Update | Maximum one unavailable node | Inspect PDBs before changing Kubernetes minor. |

**Why the console can show a healthy cluster but no pods.** EKS overview is an AWS API call. The Resources tab also needs Kubernetes authorization and the relevant EKS console permissions. An empty or denied Resources view is not itself an outage. Test `kubectl auth can-i list pods -n shop` through the private tunnel in section 4.

## 4 Cluster access

### Resume card for every new shell after apply

Run from the repository root. Restore only non-secret settings. If an SSO session has expired, authenticate again. Before cluster commands check the active context points at the intended private API.

```bash
export AWS_PROFILE=meridian AWS_REGION=ap-south-1 AWS_DEFAULT_REGION=ap-south-1 AWS_PAGER=""
export ACCOUNT=$(jq -er .account infra/lab.auto.tfvars.json)
export ZONE=$(jq -er .zone infra/lab.auto.tfvars.json)
export K8S=$(jq -er .k8s infra/lab.auto.tfvars.json)
export KUBECONFIG="$PWD/meridian.kube"
ver(){ awk -v c="$1" '$1==c{print $2}' charts.lock; }
aws sts get-caller-identity || aws sso login --profile meridian
bash scripts/guard.sh
```

Cross-check the printed account against your independently recorded member ID. Reopen Terminal A after a laptop sleep or SSM timeout. Port 9443 is for the API, 15432 for PostgreSQL, 8443 for Argo CD, 8080 for the storefront, 3000 for Grafana and 9090 for Prometheus. Keep forwards on loopback. If a port is busy, identify the owning process before deciding whether to reuse or stop it.

### Open the private API without SSH

Systems Manager → Fleet Manager → Managed nodes. Wait for meridian-tunnel to be Online. The instance profile grants SSM connectivity only. Update SSM Agent if the remote-host port forwarding document is unsupported. The operator needs StartSession, ResumeSession and TerminateSession on the intended target and document. Port-forward payloads cannot be audited like an interactive shell. Restrict who may open them.

**Terminal A**, from the root, with the AWS exports from section 2. Keep this running.

```bash
I=$(terraform -chdir=infra output -raw instance)
HOST=$(terraform -chdir=infra output -raw endpoint | sed 's@https://@@')
aws ssm start-session --target "$I" --document-name AWS-StartPortForwardingSessionToRemoteHost \
 --parameters "$(jq -nc --arg h "$HOST" '{host:[$h],portNumber:["443"],localPortNumber:["9443"]}')"
```

**Terminal B**. Re-export your profile and Region. Keep this shell for all cluster work. The local socket carries traffic to AWS. The original DNS name verifies the certificate. Do not disable TLS verification. In any additional cluster shell run the same AWS exports and set KUBECONFIG to the absolute path of meridian.kube.

```bash
export AWS_PROFILE=meridian AWS_REGION=ap-south-1 AWS_DEFAULT_REGION=ap-south-1
export KUBECONFIG="$PWD/meridian.kube"
HOST=$(terraform -chdir=infra output -raw endpoint | sed 's@https://@@')
aws eks update-kubeconfig --name meridian --alias meridian
CL=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
kubectl config set-cluster "$CL" --server=https://127.0.0.1:9443 --tls-server-name="$HOST"
export ACCOUNT=$(jq -er .account infra/lab.auto.tfvars.json)
bash scripts/guard.sh cluster
kubectl get --raw='/readyz'
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get pods -A
kubectl auth can-i create deployments -n shop
kubectl create namespace shop --dry-run=client -o yaml | kubectl apply -f -
```

Expect `ok`, three Ready (two in learning) workers and `yes`. Connection refused means check Terminal A. TLS hostname mismatch means verify `tls-server-name` and the cluster CA. Unauthorized means compare `aws sts get-caller-identity` with EKS → Access → access entries. Reauthenticate SSO when expired. Never configure the Actions runner to connect to this tunnel.

### Understand and verify Pod Identity

```mermaid
sequenceDiagram
  participant P as Orders pod
  participant C as CSI AWS provider
  participant A as Node identity agent
  participant E as EKS Auth
  participant S as Secrets Manager
  P->>C: Mount orders-db using shop/orders
  C->>A: Request pod-scoped credentials
  A->>E: AssumeRoleForPodIdentity
  E-->>A: Temporary role session with tags
  A-->>C: Short-lived AWS credentials
  C->>S: Read only meridian/orders-app
  S-->>C: Current secret version
  C-->>P: Mounted files and synced Secret
```

1. Open EKS → meridian → Add-ons. Check **EKS Pod Identity Agent** is Active. Kubernetes → kube-system → DaemonSets → eks-pod-identity-agent. Desired and Ready should match Linux nodes. The agent uses the node IAM role to contact the regional EKS Auth API through NAT. An endpoint-only network needs the eks-auth VPC endpoint and other service endpoints.
2. Open IAM → Roles → meridian-pod-orders → Trust relationships. Verify service `pods.eks.amazonaws.com`, AssumeRole and TagSession. Verify trust conditions for meridian, shop and orders. Permissions → inline policy should reference the application secret ARN only. The master secret ARN must be absent.
3. EKS → meridian → Access → Pod Identity associations. Compare all seven associations to `local.pod`. An association belongs to a cluster, namespace and exact service account name. The AWS record can exist before Kubernetes creates the service account. There is no IRSA role annotation in this design.
4. To learn the manual path without creating drift, open Create association, choose the existing role, enter namespace and service account, inspect and cancel. The Terraform equivalent is `aws_eks_pod_identity_association.bind`. For an eighth workload create a dedicated role, add the mapping and only the new permissions, apply, and update its pod template. Existing pods require recreation to receive newly injected identity settings.
5. After deploying carts, run the following disposable identity check. Only an authorized cluster administrator should be able to launch this test. It prints identity and table status, never credentials.

```bash
aws eks list-pod-identity-associations --cluster-name meridian --output table
kubectl -n kube-system get ds eks-pod-identity-agent aws-node
# Run these after section 6, when the carts service account exists.
kubectl -n shop run whoami --image=public.ecr.aws/aws-cli/aws-cli:latest --restart=Never \
  --overrides='{"spec":{"serviceAccountName":"carts"}}' --command -- sh -ec \
  'aws sts get-caller-identity; aws dynamodb describe-table --table-name meridian-cart --query Table.TableStatus'
kubectl -n shop logs -f whoami --pod-running-timeout=120s
kubectl -n shop delete pod whoami
```

Look for `assumed-role/meridian-pod-carts/` and ACTIVE. If the node role appears, stop. Inspect pod serviceAccountName, supported AWS SDK default credential chain, environment variable overrides and IMDS restrictions. For AccessDenied inspect the exact action, resource, permission boundary and SCP. For role assumption errors inspect session tags, the agent logs and node role `eks-auth:AssumeRoleForPodIdentity`. Prefer pinning even temporary diagnostic images by digest for shared clusters.

### 4A • Follow one role from IAM to the pod

**Inspect · EKS and IAM.** This is a walkthrough of the Terraform-created identity mappings. The AWS illustrations use an example cluster and service account. Use the following mapping as your answer key.

| Workload | Kubernetes namespace / service account | Role suffix after meridian-pod- | Proof |
|---|---|---|---|
| CNI | kube-system / aws-node | cni | Nodes assign VPC IPs to new pods |
| EBS | kube-system / ebs-csi-controller-sa | ebs | PVC binds to an encrypted volume |
| Monitoring | amazon-cloudwatch / cloudwatch-agent | cw | New container metrics appear |
| Load balancer | kube-system / aws-load-balancer-controller | alb | Ingress produces an ALB |
| Capacity | kube-system / cluster-autoscaler | scale | ASG discovery succeeds |
| Cart | shop / carts | carts | STS and table check succeed |
| Order | shop / orders | orders | CSI mounts only the app secret |


**Inspect IAM permissions**

IAM → Roles → meridian-pod-orders → Permissions. Expand the inline policy JSON. Check GetSecretValue and DescribeSecret on the ARN returned by `terraform -chdir=infra output -raw secret`. The example policy is illustrative. A wildcard or the master secret is a failed review.

![Inspect IAM permissions](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-1.jpg)

*Screen 059 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-1.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Check which cluster you opened**

EKS → Clusters → meridian. Check the workload account ID and Mumbai before opening Add-ons. Ignore the sample cluster name.

![Check which cluster you opened](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-2.jpg)

*Screen 060 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-2.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Find the agent**

Add-ons → search Pod Identity. If Active, select it to inspect the installed version. Do not press Get more add-ons to install it again. If missing compare Terraform state and AWS add-on health.

![Find the agent](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-3.jpg)

*Screen 061 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-3.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Identify the correct add-on**

The agent is separate from VPC CNI, CoreDNS and the EBS driver. In an empty practice cluster the equivalent path is Get more add-ons → Amazon EKS Pod Identity Agent → Next.

![Identify the correct add-on](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-4.jpg)

*Screen 062 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-4.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Compare versions**

Compare the installed version with `addons["eks-pod-identity-agent"]` in lab.auto.tfvars.json. The agent uses the node role. Do not select a business application role for it.

![Compare versions](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-5.jpg)

*Screen 063 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-5.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Read the review page**

A preview shows which add-on would be added. Cancel. Check the deployed agent DaemonSet has one Ready pod per eligible node. A successful add-on status alone does not test the orders identity.

![Read the review page](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-6.jpg)

*Screen 064 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-6.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Locate the associations table**

Access → Pod Identity associations. This is separate from IAM access entries used by human operators. Filter by shop. Before the Helm release the Kubernetes service account may not yet exist.

![Locate the associations table](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-7.jpg)

*Screen 065 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-7.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Map all three fields**

Role `meridian-pod-orders`, namespace `shop`, service account `orders`. For carts use `meridian-pod-carts`, `shop`, `carts`. Preserve session tags. Terraform already created these. If using Create association as a preview, cancel before submission.

![Map all three fields](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-8.jpg)

*Screen 066 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-8.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**Read the resulting row**

Open the association ID and verify its role ARN, exact namespace, account name and cluster. Record the ID. If you changed an association, allow propagation and recreate only the affected pod through the normal rollout path.

![Read the resulting row](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-9.jpg)

*Screen 067 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2023/11/16/2023-ekspodidentity-9.jpg) · [Source](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)*


**After delivery, compare the two ends.** Run this read-only check from Terminal B. It shows role assignments and pod identities without displaying tokens.

```bash
for sa in orders carts; do
  assoc=$(aws eks list-pod-identity-associations --cluster-name meridian \
    --namespace shop --service-account "$sa" --query 'associations[0].associationId' --output text)
  test "$assoc" != None || { echo "Missing association for $sa"; continue; }
  aws eks describe-pod-identity-association --cluster-name meridian --association-id "$assoc" \
    --query 'association.[namespace,serviceAccount,roleArn,disableSessionTags]' --output table
  kubectl -n shop get deploy "$sa" -o jsonpath='{.spec.template.spec.serviceAccountName}{"\n"}'
done
```

**Negative test.** Repeat the disposable carts check using a new pod name and service account `default` in shop. Do not give it a role. Expect missing credentials or an authorization error on the table. A successful table read is a failure of the isolation test. Investigate fallback credentials or a broad role before proceeding. Delete the test pod.

### EBS CSI • provision, mount and remount an encrypted volume

CSI is the interface Kubernetes uses to ask storage drivers for volumes. EBS is a zonal block disk. The controller creates and attaches the disk. The node plugin mounts it. A StorageClass defines how to provision it. A PVC requests capacity. The PV records the physical disk. Secrets Store CSI below serves a separate purpose.

1. EKS → Add-ons → Amazon EBS CSI Driver → Active. IAM → meridian-pod-ebs → verify AmazonEBSCSIDriverPolicyV2. Access → association → kube-system / ebs-csi-controller-sa. Check the node DaemonSet and controller. This cluster uses standard EC2 nodes, so use `ebs.csi.aws.com`.
2. Apply this disposable test. WaitForFirstConsumer postpones disk creation until scheduling chooses an AZ. ReadWriteOnce permits one node to mount read-write. It does not provide cross-zone failover.

**File** `tests/disk.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: {name: meridian-gp3}
provisioner: ebs.csi.aws.com
parameters: {type: gp3, encrypted: "true", csi.storage.k8s.io/fstype: ext4}
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: disk-check, namespace: shop}
spec:
  storageClassName: meridian-gp3
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 4Gi}
---
apiVersion: v1
kind: Pod
metadata: {name: disk-check, namespace: shop}
spec:
  containers:
    - name: test
      image: busybox:1.37
      command: ["sh","-c","sleep 3600"]
      volumeMounts: [{name: disk, mountPath: /data}]
  volumes:
    - name: disk
      persistentVolumeClaim: {claimName: disk-check}
```

```bash
kubectl -n kube-system get deploy ebs-csi-controller
kubectl -n kube-system get ds ebs-csi-node
kubectl get csidrivers
kubectl apply -f tests/disk.yaml
kubectl -n shop wait --for=condition=Ready pod/disk-check --timeout=5m
kubectl -n shop exec disk-check -- sh -c 'echo meridian-ok >/data/probe'
PV=$(kubectl -n shop get pvc disk-check -o jsonpath='{.spec.volumeName}')
VOL=$(kubectl get pv "$PV" -o jsonpath='{.spec.csi.volumeHandle}')
aws ec2 describe-volumes --volume-ids "$VOL" --query 'Volumes[].[VolumeId,Encrypted,AvailabilityZone,VolumeType]'
kubectl -n shop delete pod disk-check
kubectl apply -f tests/disk.yaml
kubectl -n shop wait --for=condition=Ready pod/disk-check --timeout=5m
kubectl -n shop exec disk-check -- cat /data/probe
```

**Optional snapshot detour** • Complete chapter 16 now if desired. Follow its cleanup exactly once and skip the original disk removal below when already completed.

**Stop here before deletion.** Confirm `meridian-ok`. Open EC2 → Volumes now, follow screen 071 below and capture the volume ID, AZ, gp3 type, encryption and attachment. Compare with the node hosting the replacement pod. If anything differs, retain the test claim while investigating.

**Delete only the disposable disk after collecting the evidence.**

```bash
bash scripts/guard.sh cluster
kubectl -n shop delete pod disk-check
kubectl -n shop delete pvc disk-check
aws ec2 wait volume-deleted --volume-ids "$VOL"
```

3. Expect `meridian-ok` after remount. In EC2 → Volumes search the ID. It should disappear after the claim is deleted. Leave the class for Prometheus. For a retained production volume use a separate Retain class, snapshots and a tested recovery plan. If Pending, describe the PVC and pod. An unscheduled consumer, missing AZ capacity and IAM failure have different events. For a multi-attach error wait for the old attachment to release. Never force-detach a live writer.

### 4B • Explain a storage failure from console evidence


**Locate storage add-ons**

EKS → meridian → Add-ons. Search for Amazon EBS CSI Driver. Confirm the provider and installed version. Do not add another copy through Helm.

![Locate storage add-ons](https://www.eksworkshop.com/assets/images/select-add-ons-ea52e3033f416a1f4fa21ab435a3ded8.jpg)

*Screen 068 · [Full size](https://www.eksworkshop.com/assets/images/select-add-ons-ea52e3033f416a1f4fa21ab435a3ded8.jpg) · [Source](https://www.eksworkshop.com/docs/observability/resource-view/addon_view)*


**Compare the identity mechanism**

In the add-on settings some screens offer IRSA. This lab uses an independent Pod Identity association on ebs-csi-controller-sa. Do not add an IRSA role just because that dropdown exists. Verify via Access.

![Compare the identity mechanism](https://kubernetes-tutorial.schoolofdevops.com/images/eks/03/09.png)

*Screen 069 · [Full size](https://kubernetes-tutorial.schoolofdevops.com/images/eks/03/09.png) · [Source](https://kubernetes-tutorial.schoolofdevops.com/eks_storage/)*


**Inspect the driver status**

The add-on should become Active. Under Health issues distinguish a version or configuration conflict from an unhealthy replica. If nodes have not joined, address node registration first.

![Inspect the driver status](https://kubernetes-tutorial.schoolofdevops.com/images/eks/03/10.png)

*Screen 070 · [Full size](https://kubernetes-tutorial.schoolofdevops.com/images/eks/03/10.png) · [Source](https://kubernetes-tutorial.schoolofdevops.com/eks_storage/)*


**Inspect the EBS evidence**

During the disk test, pause immediately before the final pod and PVC deletion. EC2 → Elastic Block Store → Volumes → paste `$VOL`. Check Type gp3, Size 4 GiB, Encrypted, State in-use, and attachment to the node running disk-check. Record the AZ. After the claim is deleted verify the same volume ID disappears.

![Inspect the EBS evidence](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/storage/ebs/ebsVolumeScrenshot.webp)

*Screen 071 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/storage/ebs/ebsVolumeScrenshot.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/fundamentals/storage/ebs/ebsVolumeScrenshot.webp)*


| Observation | Layer to inspect | Solved next step |
|---|---|---|
| PVC Pending, no consumer | Scheduler | Start disk-check. WaitForFirstConsumer is expected. |
| PVC Pending, provisioning failed | EBS controller | Read PVC events and controller logs. Check role, policy and AZ. |
| PV Bound, pod Pending | Topology | Compare PV node affinity, disk AZ and Ready nodes in that AZ. |
| Pod stuck ContainerCreating | Node plugin | Inspect VolumeAttachment and pod events for the exact mount failure. |
| Orders reports FailedMount for orders-db | Secrets Store CSI | Inspect AWS provider, secret ARN and JMESPath. Provisioning another EBS volume cannot fix this. |

### Install platform charts

Terraform manages AWS add-ons. Helm here manages platform controllers. Argo CD will own the application. Do not install an EKS managed add-on and a second Helm copy of the same driver. Pin resolved versions in a file and commit it. Before first installation inspect each chart’s Kubernetes support, resources and changelog. Reuse the lock on repeat runs.

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
helm repo add aws-provider https://aws.github.io/secrets-store-csi-driver-provider-aws
helm repo add argo https://argoproj.github.io/argo-helm
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
if [ ! -s charts.lock ]; then
  for chart in secrets-store-csi-driver/secrets-store-csi-driver aws-provider/secrets-store-csi-driver-provider-aws argo/argo-cd autoscaler/cluster-autoscaler prometheus-community/kube-prometheus-stack; do
    helm search repo "$chart" -o json | jq -er --arg c "$chart" '.[]|select(.name==$c)|[.name,.version,.app_version]|@tsv'
  done > charts.lock.tmp
  test "$(wc -l <charts.lock.tmp)" -eq 5 && mv charts.lock.tmp charts.lock
fi
cat charts.lock
ver(){ awk -v c="$1" '$1==c{print $2}' charts.lock; }
VPC=$(terraform -chdir=infra output -raw vpc)
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
 --version 1.14.1 -n kube-system --set clusterName=meridian --set region=ap-south-1 \
 --set vpcId="$VPC" --set serviceAccount.name=aws-load-balancer-controller --wait --timeout 10m
D=secrets-store-csi-driver/secrets-store-csi-driver
helm upgrade --install csi "$D" --version "$(ver "$D")" -n kube-system \
 --set syncSecret.enabled=true --set enableSecretRotation=true --set rotationPollInterval=5m \
 --set-json 'tokenRequests=[{"audience":"sts.amazonaws.com"},{"audience":"pods.eks.amazonaws.com"}]' --wait
P=aws-provider/secrets-store-csi-driver-provider-aws
helm upgrade --install ascp "$P" --version "$(ver "$P")" -n kube-system \
 --set secrets-store-csi-driver.install=false --wait
kubectl get csidriver secrets-store.csi.k8s.io -o yaml
kubectl -n kube-system get ds
kubectl get ingressclass alb
```

**Token audiences matter**. For a separately installed driver check `spec.tokenRequests` for `pods.eks.amazonaws.com`. If absent use the following upgrade and verify again. The provider needs a bound token for Pod Identity. Check the installed driver chart’s values if the path changes.

```bash
helm upgrade csi "$D" --version "$(ver "$D")" -n kube-system --reuse-values \
 --set-json 'tokenRequests=[{"audience":"sts.amazonaws.com"},{"audience":"pods.eks.amazonaws.com"}]' --wait
kubectl get csidriver secrets-store.csi.k8s.io -o jsonpath='{.spec.tokenRequests}'
```

Secrets Manager → AWS provider → CSI mounted files → synced Kubernetes Secret → orders environment variables. Sync creates an additional Kubernetes copy. Limit Secret read permissions. The Secret exists only while a volume consumer exists. File refresh does not update a running process’s environment. For rotation, change the database credential and secret in a coordinated maintenance procedure, wait for sync, roll pods, check login and retire the previous credential. For zero downtime use alternating users.

### Scale nodes and pods independently

1. EC2 → Auto Scaling Groups → select the EKS general group → Tags. Check `k8s.io/cluster-autoscaler/enabled=true` and `k8s.io/cluster-autoscaler/meridian=owned` on the **ASG**. If missing, add these tags to the ASG and codify them with aws_autoscaling_group_tag before enabling scaling. A node group tag alone is insufficient.
2. Select a chart whose app version has the same Kubernetes minor. Use `helm search repo autoscaler/cluster-autoscaler --versions | head -40`. Edit that row in charts.lock to match. Do not assume the newest release matches.

```bash
CA=autoscaler/cluster-autoscaler
K8S=$(jq -er .k8s infra/lab.auto.tfvars.json)
appver=$(awk -v c="$CA" '$1==c{print $3}' charts.lock)
[[ ${appver#v} == "$K8S".* ]] || { echo "Select an autoscaler matching $K8S first."; exit 1; }
helm upgrade --install autoscaler "$CA" --version "$(ver "$CA")" -n kube-system \
 --set autoDiscovery.clusterName=meridian --set awsRegion=ap-south-1 \
 --set rbac.serviceAccount.name=cluster-autoscaler --set extraArgs.balance-similar-node-groups=true --wait
kubectl -n kube-system logs -l app.kubernetes.io/instance=autoscaler --tail=30
kubectl top nodes
```

3. Check logs for discovered groups and absence of authorization errors. Metrics Server supplies CPU to the UI HPA. HPA raises replicas from 2 to 8 at 65% of requested CPU. The autoscaler increases nodes only when pending pods could fit on new nodes. A PDB limits voluntary disruption, not a zone failure. Check actual placements after release.

## 5 Database

### 5A • Inspect the data tier before sending credentials

**Inspect · workload account.** The RDS example screens use a different engine and may show free-tier or single-AZ defaults. Read the control labels and compare your deployed settings with the values here. Never create a second live database while following these pictures.


**Locate DB subnet groups**

RDS → Subnet groups. Find the group by its VPC ID. Terraform assigns the name, so use the Subnet group link on meridian-orders if multiple groups exist.

![Locate DB subnet groups](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0005.png)

*Screen 072 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0005.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0005.png)*


**Read the parent VPC field**

Check the Meridian VPC ID. A DB subnet group describes placement. It grants no network access by itself.

![Read the parent VPC field](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0006.png)

*Screen 073 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0006.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0006.png)*


**Map Availability Zones to subnets**

The group must contain data-0, data-1 and, on standard only, data-2. Compare IDs from section 3A. The list should exclude edge and work subnets.

![Map Availability Zones to subnets](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0007.png)

*Screen 074 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0007.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0007.png)*


**Check membership after creation**

Verify one entry for each selected AZ. If an entire AZ is missing, compare the deployed group with the Terraform subnet list before any failover test.

![Check membership after creation](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0008.png)

*Screen 075 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0008.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0008.png)*


**Find the instance**

RDS → Databases → filter meridian-orders. Expect one logical DB instance with a Multi-AZ standby on standard and no standby on learning. A standby is not a read endpoint.

![Find the instance](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0004.png)

*Screen 076 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0004.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0004.png)*


**Identify engine and creation method**

The wizard equivalent is Standard create → PostgreSQL → major 16. Do not select the sample’s MySQL tile. Confirm the actual engine under Configuration.

![Identify engine and creation method](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0005.png)

*Screen 077 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0005.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0005.png)*


**Separate identifier, database and login**

The identifier is meridian-orders, the database is orders and the managed administrator is dbowner. Use the RDS-managed master secret. The application uses a different login, orders_app.

![Separate identifier, database and login](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0006.png)

*Screen 078 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0006.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0006.png)*


**Read instance sizing**

Configuration → DB instance class. Expect db.t4g.medium. Under Monitoring examine CPU credit balance as well as CPU usage for a burstable class. If credits stay low under steady load, reassess sizing.

![Read instance sizing](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0007.png)

*Screen 079 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0007.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0007.png)*


**Check storage limits**

Expect encrypted general purpose gp3, initial 30 GiB, maximum 100 GiB. Storage autoscaling does not automatically shrink the disk. An increase in allocated size persists after the load passes.

![Check storage limits](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0008.png)

*Screen 080 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0008.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0008.png)*


**Read connectivity choices**

Do not automatically connect an EC2 compute resource. Terraform owns security group rules. Select the existing DB → Connectivity & security and verify VPC, DB subnet group and public access No.

![Read connectivity choices](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0009.png)

*Screen 081 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/0009.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/0009.png)*


**Inspect security and placement**

Confirm meridian-data by ID and TCP 5432. Copy the endpoint without the port for the TLS hostname. The application’s connection setting includes the port. Never pin the resolved IP.

![Inspect security and placement](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00011.png)

*Screen 082 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00011.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00011.png)*


**Read the endpoint on the running instance**

The endpoint and port remain discoverable here after a failover. Wait for Available. On the Maintenance & backups tab check automated backups, latest restorable time and deletion protection under Configuration.

![Read the endpoint on the running instance](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00018.png)

*Screen 083 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00018.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00018.png)*


**Understand pending changes**

If settings differ, inspect Pending modifications and Events before applying another plan. A scheduled maintenance change can explain a temporary mismatch. Record the event time and change owner.

![Understand pending changes](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00023.png)

*Screen 084 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00023.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00023.png)*


#### Inspect the other two stores


**Verify the customer index**

DynamoDB → Tables → meridian-cart → Indexes. Find `idx_global_customerId`. Partition key `customerId` is String, projection ALL, status Active. The base partition key is String `id`. No sort key is required. Do not create an extra index. Under Backups verify PITR. In Explore table items use a synthetic item and confirm you can query its customerId using the index.

![Verify the customer index](https://kodekloud.com/kk-media/image/upload/v1752858755/notes-assets/images/AWS-Certified-Developer-Associate-DynamoDB-Indexes-GSI-LSI-Demo/dynamodb-global-secondary-index-creation.jpg)

*Screen 085 · [Full size](https://kodekloud.com/kk-media/image/upload/v1752858755/notes-assets/images/AWS-Certified-Developer-Associate-DynamoDB-Indexes-GSI-LSI-Demo/dynamodb-global-secondary-index-creation.jpg) · [Source](https://notes.kodekloud.com/docs/AWS-Certified-Developer-Associate/Databases/DynamoDB-Indexes-GSI-LSI-Demo/page)*


**Check the cache failover pair**

ElastiCache → Redis OSS caches → meridian → Shards and nodes. Find the primary and replica, verify distinct AZs and automatic failover. Copy the primary endpoint, not a specific node endpoint. Confirm in-transit encryption and port 6379. Under Metrics compare Evictions and ReplicationLag. An application URL beginning with `redis://` would conflict with this TLS configuration.

![Check the cache failover pair](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2026/02/17/image-52931-1.png)

*Screen 086 · [Full size](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2026/02/17/image-52931-1.png) · [Source](https://aws.amazon.com/blogs/database/resilience-testing-on-amazon-elasticache-with-aws-fault-injection-service/)*


**Exercise.** The product list works and carts persist, but the checkout service reports a TLS handshake error. Which dependency comes first? Check the checkout ConfigMap value for `rediss://` and the cache endpoint. A functioning catalog tells you nothing about the checkout-to-cache path.

#### Identify the two secrets without revealing either


**Understand the key-value form**

Secrets Manager → Secrets → search meridian/orders-app. Terraform creates an empty secret container first. The initializer writes the username and password as JSON in section 5. Do not manually store the admin credentials here. An empty value before initialization is expected.

![Understand the key-value form](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2018/04/01/store_new_secert-1024x835.png)

*Screen 087 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2018/04/01/store_new_secert-1024x835.png) · [Source](https://aws.amazon.com/blogs/aws/aws-secrets-manager-store-distribute-and-rotate-credentials-securely/)*


**Match the secret name and ARN**

Select the secret and compare its ARN with the Terraform output. Record only its name, ARN and current version stage. The RDS-managed secret has a different name and rotation lifecycle.

![Match the secret name and ARN](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2020/05/14/secretsmgr1.png)

*Screen 088 · [Full size](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2020/05/14/secretsmgr1.png) · [Source](https://aws.amazon.com/blogs/devops/deploying-a-serverless-application-using-aws-cdk/)*


**Review encryption settings**

The wizard illustrates the encryption choice. The application secret uses the service default key in this lab. The project archive KMS key is for S3. If changing to a customer-managed secret key, review its policy and narrowly scope kms:Decrypt on the consuming role before rollout.

![Review encryption settings](https://d2908q01vomqb2.cloudfront.net/d435a6cdd786300dff204ee7c2ef942d3e9034e2/2023/04/27/ComoutilizaroAWSrosipedr-4.png)

*Screen 089 · [Full size](https://d2908q01vomqb2.cloudfront.net/d435a6cdd786300dff204ee7c2ef942d3e9034e2/2023/04/27/ComoutilizaroAWSrosipedr-4.png) · [Source](https://aws.amazon.com/es/blogs/aws-spanish/como-utilizar-aws-secrets-manager-para-almacenar-y-rotar-de-forma-segura-sus-claves-ssh/)*

### Initialize PostgreSQL without putting passwords in Terraform

1. RDS → Databases → meridian-orders → Connectivity & security. Record the endpoint and port. On EC2 → Security Groups create two **temporary** rules. On meridian-ops, add outbound TCP 5432 destination meridian-data. On meridian-data, add inbound TCP 5432 source meridian-ops. Record rule IDs. Terraform manages ops egress, so finish this before another apply. Do not add an internet CIDR.
2. Terminal C with the AWS exports, from the repo root, open the database tunnel. Keep A alive too.

```bash
DBHOST=$(terraform -chdir=infra output -raw postgres | cut -d: -f1)
aws ssm start-session --target "$(terraform -chdir=infra output -raw instance)" \
 --document-name AWS-StartPortForwardingSessionToRemoteHost \
 --parameters "$(jq -nc --arg h "$DBHOST" '{host:[$h],portNumber:["5432"],localPortNumber:["15432"]}')"
```

3. Terminal B, run this once against a fresh database. The RDS master is retrieved in a subshell with tracing disabled. Hostaddr connects locally while host validates the RDS certificate. Generate a dedicated random password. Only a non-secret ARN is stored in Terraform. Never paste a password in GitHub, chat or a command argument. Use a trusted, single-user administration host.

```bash
(
set -euo pipefail
set +x
CAFILE=$(mktemp)
trap 'rm -f "$CAFILE"' EXIT
curl -fsSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem > "$CAFILE"
export PGHOST=$(terraform -chdir=infra output -raw postgres | cut -d: -f1)
export PGHOSTADDR=127.0.0.1 PGPORT=15432 PGDATABASE=orders PGUSER=dbowner
export PGSSLMODE=verify-full PGSSLROOTCERT="$CAFILE"
MASTER=$(terraform -chdir=infra output -raw master_secret)
APP=$(terraform -chdir=infra output -raw secret)
PGPASSWORD=$(aws secretsmanager get-secret-value --secret-id "$MASTER" --query SecretString --output text | jq -er .password)
export PGPASSWORD
[[ -n "$PGPASSWORD" && "$PGPASSWORD" != null ]]
# Refuse to overwrite either side of an existing or partial initialization.
role_exists=$(psql -XAt -v ON_ERROR_STOP=1 -c "select count(*) from pg_roles where rolname='orders_app'")
versions=$(aws secretsmanager list-secret-version-ids --secret-id "$APP" --include-deprecated | jq -er '.Versions | length')
if [[ "$role_exists" != 0 || "$versions" != 0 ]]; then
  echo "STOP: existing role or secret version. Follow the recovery table."
  exit 1
fi
pw=$(openssl rand -hex 32)
printf '%s' "$pw" | jq -Rs '{username:"orders_app",password:.}' |
 aws secretsmanager put-secret-value --secret-id "$APP" --secret-string file:///dev/stdin >/dev/null
psql -X -v ON_ERROR_STOP=1 <<SQL
BEGIN;
CREATE ROLE orders_app LOGIN PASSWORD '$pw' NOSUPERUSER NOCREATEDB NOCREATEROLE;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
GRANT CONNECT ON DATABASE orders TO orders_app;
GRANT USAGE, CREATE ON SCHEMA public TO orders_app;
COMMIT;
SQL
PGPASSWORD="$pw" PGUSER=orders_app psql -X -c 'select current_user,current_database();'
)
```

4. Expect `orders_app | orders`. The user owns its migration objects and has CREATE for the sample’s startup migrations. Separate DDL and runtime permissions for real customer data. Avoid SQL statement logging of password operations. If interrupted, inspect the existing role and AWSCURRENT secret before resuming. Do not regenerate over a functioning login. Stop Terminal C and remove the two temporary rules by ID. A subsequent Terraform plan should be empty.


#### If database initialization stops halfway

| Role | Secret versions | Safe next action |
|---|---|---|
| Missing | None | Check TLS and network first, then run the initializer once. |
| Missing | Present | Inspect stage metadata. For an interrupted fresh lab only, use the existing AWSCURRENT password in the same private subshell, skip the secret write and execute just the role transaction. |
| Exists | Present | Test the application login. If successful, skip bootstrap. If it fails, coordinate a credential repair. Never overwrite an active version as a retry. |
| Exists | None | Stop. Confirm this is the correct DB and secret ARN. Investigate deletion or a previous deployment before rotating anything. |

For the second row only, reuse the subshell setup through `export PGPASSWORD`. Replace the version guard, password generation and secret write with the following two lines before the existing SQL transaction. The format restriction accepts only the original 32-byte hex password. Do not interpolate arbitrary secret text into SQL.

```bash
pw=$(aws secretsmanager get-secret-value --secret-id "$APP" --version-stage AWSCURRENT --query SecretString --output text | jq -er 'select(.username=="orders_app")|.password')
[[ "$pw" =~ ^[0-9a-f]{64}$ ]] || exit 1
```

**After checkout in section 6.** Reopen the temporary access window for the read-only verification below, then remove both rules. Use the same temporary CA bundle, PGHOST, PGHOSTADDR, PGPORT, PGDATABASE, PGSSLMODE, PGSSLROOTCERT and APP setup inside a private subshell. Run only the following diagnostic body, without any role creation. Compare the order ID and total quantity with your synthetic checkout. Do not query customer addresses.

```bash
PGUSER=orders_app
PGPASSWORD=$(aws secretsmanager get-secret-value --secret-id "$APP" --query SecretString --output text | jq -er .password)
export PGUSER PGPASSWORD
psql -X -v ON_ERROR_STOP=1 <<'SQL'
BEGIN READ ONLY;
SELECT o.id, o.created_date, sum(i.quantity) AS units
FROM orders AS o JOIN order_items AS i ON i.order_id = o.id
GROUP BY o.id, o.created_date ORDER BY o.created_date DESC LIMIT 5;
COMMIT;
SQL
unset PGPASSWORD
```

## 6 Delivery

```mermaid
flowchart LR
  S[Approved source SHA and image digests] --> CI[Actions • test and build UI]
  ID[GitHub OIDC] --> R[Publisher IAM role] --> CI
  CI --> E[Private immutable ECR]
  CI --> ART[images.yaml artifact]
  ART --> PR[Human promotion PR]
  PR --> V[Terraform validate and Helm lint]
  V --> G[Protected main]
  G -->|read-only polling| AR[Argo CD in EKS]
  AR -->|Helm render and sync| K[Kubernetes API]
  E -->|node pulls by digest| P[Pods]
  K --> P
```

**Ownership**. Terraform provisions AWS. Helm CLI bootstraps controllers. Argo CD renders the application chart and applies objects. There is no application Helm release in `helm list`. A reviewer promotes five immutable references together. The runner never receives kubeconfig or long-lived AWS keys. Infrastructure apply remains a reviewed operator action in this lab.

### Prepare a reproducible release

Run from the clone root. Keep the application source outside the infrastructure repository. Download from the approved tag, compare the [release](https://github.com/aws-containers/retail-store-sample-app/releases/tag/v1.6.3) and inspect upstream changes before trusting hashes. Initial hashes record what you reviewed. They cannot establish provenance alone. Docker must be running.

```bash
set -euo pipefail
curl -fsSL https://codeload.github.com/aws-containers/retail-store-sample-app/tar.gz/refs/tags/v1.6.3 -o source.tgz
sha256sum source.tgz > source.sha256
tar -xzf source.tgz -C ..
: > upstream.lock
for a in catalog cart checkout orders; do
  image=public.ecr.aws/aws-containers/retail-store-sample-$a:1.6.3
  docker pull --platform linux/amd64 "$image"
  echo "$a $(docker image inspect "$image" --format '{{index .RepoDigests 0}}')" >> upstream.lock
done
cat upstream.lock
```

The script copies only upstream Helm packages, writes an umbrella chart and patches the orders deployment to mount the CSI volume. The catalog uses its built-in product seed. Cart data uses DynamoDB, checkout uses Redis, and orders persist in RDS. The sample’s internal order messaging stays in memory. AWS messaging in section 8 transports **operations events**. It does not claim order delivery guarantees.

**File** `vendor.sh`

```bash
set -euo pipefail
cd gitops
src=../../retail-store-sample-app-1.6.3/src
: "${ZONE:?provide the delegated zone}"
for a in ui catalog cart checkout orders; do test -s "$src/$a/chart/Chart.yaml"; done
for k in cert edge secret postgres redis; do
  value=$(terraform -chdir=../infra output -raw "$k")
  [[ -n "$value" && "$value" != null ]] || { echo "Missing Terraform output $k"; exit 1; }
  printf -v "$k" '%s' "$value"
done
mkdir -p shop/{charts,templates}
cat > shop/Chart.yaml <<'YAML'
apiVersion: v2
name: shop
version: 1.0.0
dependencies:
YAML
for a in ui catalog cart checkout orders; do
  echo "  - name: retail-store-sample-$a-chart
    alias: $a
    version: 1.6.3" >>shop/Chart.yaml
  rm -rf "shop/charts/$a"
  cp -R "$src/$a/chart" "shop/charts/$a"
  rm -rf "shop/charts/$a/templates/tests"
done
# A real CSI mount keeps the synced Secret alive for envFrom.
python3 - <<'PY'
from pathlib import Path
p=Path('shop/charts/orders/templates/deployment.yaml')
s=p.read_text()
for anchor,extra in [
('          volumeMounts:', '''
            - name: orders-credentials
              mountPath: /mnt/orders
              readOnly: true'''),
('      volumes:', '''
        - name: orders-credentials
          csi:
            driver: secrets-store.csi.k8s.io
            readOnly: true
            volumeAttributes:
              secretProviderClass: orders-db''')]:
    assert s.count(anchor)==1
    s=s.replace(anchor,anchor+extra)
p.write_text(s)
PY
cat >shop/values.yaml <<EOF
origin: origin.$ZONE
cert: $cert
edge: $edge
secret: $secret
EOF
for a in ui catalog cart checkout orders; do
  name=$a
  if [ "$a" = cart ]; then name=carts; fi
  cat >> shop/values.yaml <<EOF
$a:
  fullnameOverride: $name
  replicaCount: 2
  serviceAccount: {create: true, name: $name}
  resources:
    requests: {cpu: 250m, memory: 512Mi}
    limits: {memory: 1Gi}
  podDisruptionBudget: {enabled: true, minAvailable: 1, maxUnavailable: null}
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels: {app.kubernetes.io/name: $name}
EOF
  case "$a" in
  ui) cat >>shop/values.yaml <<EOF
  autoscaling: {enabled: true, minReplicas: 2, maxReplicas: 8, targetCPUUtilizationPercentage: 65}
  app:
    endpoints:
      catalog: http://catalog
      carts: http://carts
      orders: http://orders
      checkout: http://checkout
EOF
  ;;
  catalog) echo '  app: {persistence: {provider: in-memory, secret: {create: false}}}' >>shop/values.yaml ;;
  cart) echo '  app: {persistence: {provider: dynamodb, dynamodb: {tableName: meridian-cart, createTable: false}}}' >>shop/values.yaml ;;
  orders) cat >>shop/values.yaml <<EOF
  app:
    persistence:
      provider: postgres
      endpoint: $postgres
      database: orders
      secret: {create: false, name: orders-db}
    messaging: {provider: in-memory, rabbitmq: {secret: {create: false}}}
EOF
  ;;
  checkout) cat >>shop/values.yaml <<EOF
  app:
    persistence:
      provider: redis
      redis: {tls: true, endpoint: $redis}
    endpoints: {orders: http://orders}
EOF
  ;;
  esac
done
```

**File** `gitops/shop/templates/edge.yaml`

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: orders-db
  annotations: {argocd.argoproj.io/sync-wave: "-1"}
spec:
  provider: aws
  parameters:
    region: ap-south-1
    usePodIdentity: "true"
    objects: |
      - objectName: "{{ .Values.secret }}"
        objectType: secretsmanager
        jmesPath:
          - {path: username, objectAlias: username}
          - {path: password, objectAlias: password}
  secretObjects:
    - secretName: orders-db
      type: Opaque
      data:
        - {objectName: username, key: RETAIL_ORDERS_PERSISTENCE_USERNAME}
        - {objectName: password, key: RETAIL_ORDERS_PERSISTENCE_PASSWORD}
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: storefront
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/security-groups: "{{ .Values.edge }}"
    alb.ingress.kubernetes.io/manage-backend-security-group-rules: "true"
    alb.ingress.kubernetes.io/certificate-arn: "{{ .Values.cert }}"
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health/readiness
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06
spec:
  ingressClassName: alb
  rules:
    - host: {{ .Values.origin }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ui
                port: {number: 80}
```

```bash
export ZONE=$(jq -r .zone infra/lab.auto.tfvars.json)
bash vendor.sh
helm lint gitops/shop
helm template shop gitops/shop -n shop > render.yaml
grep -E 'image:|RETAIL_.*(ENDPOINT|PROVIDER)|secretProviderClass' render.yaml
```

Expected five Deployments, five Services, five PDBs, one HPA, one Ingress, one SecretProviderClass and no generated database password. The first render uses public defaults for inspection only. Do not sync it. The reviewed digest overlay below replaces every image. Rerunning vendor.sh replaces the five vendored chart directories. Review diffs including the orders patch. Upstream Helm test hooks are omitted to keep the project restricted to its allowed resources.

### Release verification for the laptop and runner

This contract checks the real rendered objects. It rejects a swapped backend image, a mutable tag, incorrect namespace-level identity wiring, mismatched selectors, a missing secrets mount and unexpected exposure. It expects exactly the five-service baseline. For intentional additions update the tests in the same reviewed PR. Run after receiving the digest overlay. Use Python 3 and PyYAML.

**File** `scripts/contract.py`

```python
import os, re, sys, yaml
from pathlib import Path

def require(ok, message):
    if not ok:
        raise SystemExit("STOP: " + message)

account = os.environ["ACCOUNT"]
require(re.fullmatch(r"[0-9]{12}", account), "invalid AWS account")
docs = [o for o in yaml.safe_load_all(Path(sys.argv[1]).read_text()) if o]
index = {(o["kind"], o["metadata"]["name"]): o for o in docs}
require(len(index) == len(docs), "duplicate objects")
names = {"ui","catalog","carts","checkout","orders"}
for kind in ["Deployment","Service","ServiceAccount","PodDisruptionBudget"]:
    require({n for k,n in index if k == kind} == names, kind + " names")
require(len(docs)==28, "unexpected chart object count, review the new release")
for n in sorted(names):
    d=index["Deployment",n]["spec"]
    t=d["template"]
    p=t["spec"]
    labels=t["metadata"]["labels"]
    c=p["containers"][0]
    require(len(p["containers"])==1 and not p.get("initContainers"), n+" unexpected extra image")
    repo="cart" if n=="carts" else n
    prefix=f"{account}.dkr.ecr.ap-south-1.amazonaws.com/meridian/{repo}:"
    require(re.fullmatch(re.escape(prefix)+r"[\w.-]+@sha256:[0-9a-f]{64}",c["image"]), n+" wrong repository or digest")
    require(p["serviceAccountName"]==n, n+" wrong service account")
    svc=index["Service",n]["spec"]
    require(svc.get("type","ClusterIP")=="ClusterIP" and svc["ports"][0]["port"]==80, n+" unexpected service exposure")
    for selector in [svc["selector"], d["selector"]["matchLabels"],
                     index["PodDisruptionBudget",n]["spec"]["selector"]["matchLabels"],
                     p["topologySpreadConstraints"][0]["labelSelector"]["matchLabels"]]:
        require(selector and selector.items()<=labels.items(), n+" stale selector")
    require("readinessProbe" in c and "cpu" in c["resources"]["requests"],n+" missing health or CPU request")
orders=index["Deployment","orders"]["spec"]["template"]["spec"]
require(any(v.get("csi",{}).get("volumeAttributes",{}).get("secretProviderClass")=="orders-db" for v in orders["volumes"]),"missing CSI mount")
sp=index["SecretProviderClass","orders-db"]["spec"]
require(sp["parameters"]["usePodIdentity"]=="true" and "meridian/orders-app" in sp["parameters"]["objects"],"orders identity/secret")
require(index["HorizontalPodAutoscaler","ui"]["spec"]["minReplicas"]>=2,"unsafe UI minimum")
require(index["Ingress","storefront"]["spec"]["rules"][0]["http"]["paths"][0]["backend"]["service"]["name"]=="ui","incorrect ingress")
print("PASS: five workloads and their release contracts")
```

### GitHub Actions

**File** `.github/workflows/publish.yml`

```yaml
name: release
on:
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: publish
  cancel-in-progress: false
jobs:
  build:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    timeout-minutes: 50
    env:
      AWS_REGION: ap-south-1
      ACCOUNT: ${{ vars.AWS_ACCOUNT }}
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
        with:
          persist-credentials: false
      - uses: actions/setup-java@cf277c60eb25467037889841efdb72551f06f6c3 # v4
        with:
          distribution: corretto
          java-version: '21'
      - name: Verify source and test UI
        run: |
          set -euo pipefail
          curl -fsSL https://codeload.github.com/aws-containers/retail-store-sample-app/tar.gz/refs/tags/v1.6.3 -o source.tgz
          sha256sum -c source.sha256
          tar -xzf source.tgz
          cd retail-store-sample-app-1.6.3/src/ui
          ./mvnw -B test
          docker build -t local-ui:lab .
          docker save local-ui:lab -o "$RUNNER_TEMP/ui.tar"
      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4
        with:
          name: ui-build-${{ github.run_id }}-${{ github.run_attempt }}
          path: ${{ runner.temp }}/ui.tar
          retention-days: 1
          if-no-files-found: error
  publish:
    needs: build
    runs-on: ubuntu-24.04
    environment: publish
    permissions:
      contents: read
      id-token: write
    timeout-minutes: 40
    env:
      AWS_REGION: ap-south-1
      ACCOUNT: ${{ vars.AWS_ACCOUNT }}
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
        with:
          persist-credentials: false
      - uses: actions/download-artifact@d3f86a106a0bac45b974a628896c90dbdf5c8093 # v4
        with:
          name: ui-build-${{ github.run_id }}-${{ github.run_attempt }}
          path: ${{ runner.temp }}
      - run: docker load -i "$RUNNER_TEMP/ui.tar"
      - uses: aws-actions/configure-aws-credentials@61815dcd50bd041e203e49132bacad1fd04d2708 # v5
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT }}:role/meridian-publish
          aws-region: ap-south-1
          allowed-account-ids: ${{ vars.AWS_ACCOUNT }}
      - name: Publish and record immutable image references
        run: |
          set -euo pipefail
          reg="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
          aws ecr get-login-password | docker login --username AWS --password-stdin "$reg"
          tag="${GITHUB_SHA:0:12}-$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT"
          : > images.yaml
          for a in ui catalog cart checkout orders; do
            src=local-ui:lab
            if [[ $a != ui ]]; then
              src=$(awk -v a="$a" '$1==a {print $2}' upstream.lock)
              [[ $src == public.ecr.aws/aws-containers/retail-store-sample-$a@sha256:* ]]
              docker pull --platform linux/amd64 "$src"
            fi
            dst="$reg/meridian/$a"
            docker tag "$src" "$dst:$tag"
            docker push "$dst:$tag"
            digest=$(aws ecr describe-images --repository-name "meridian/$a" --image-ids imageTag="$tag" --query 'imageDetails[0].imageDigest' --output text)
            [[ "$digest" =~ ^sha256:[a-f0-9]{64}$ ]]
            printf '%s:\n  image:\n    repository: %s\n    tag: "%s@%s"\n' "$a" "$dst" "$tag" "$digest" >>images.yaml
          done
          cat images.yaml >> "$GITHUB_STEP_SUMMARY"
      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4
        with:
          name: release-images-${{ github.run_attempt }}
          path: images.yaml
          if-no-files-found: error
```


**File** `.github/workflows/review.yml`

```yaml
name: review
on: [pull_request]
permissions:
  contents: read
jobs:
  static:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
        with: {persist-credentials: false}
      - uses: hashicorp/setup-terraform@b9cd54a3c349d3f38e8881555d616ced269862dd # v3
        with: {terraform_version: 1.13.5}
      - uses: azure/setup-helm@1a275c3b69536ee54be43f2070a358922e12c8d4 # v4
        with: {version: v3.18.6}
      - run: |
          set -euo pipefail
          terraform -chdir=infra fmt -recursive -check
          terraform -chdir=infra init -backend=false -lockfile=readonly
          terraform -chdir=infra validate
          terraform -chdir=infra/modules/network init -backend=false
          terraform -chdir=infra/modules/network test
          helm lint gitops/shop -f gitops/shop/images.yaml
          helm template shop gitops/shop -n shop -f gitops/shop/images.yaml > /tmp/render.yaml
          python3 -m venv "$RUNNER_TEMP/check"
          "$RUNNER_TEMP/check/bin/pip" install PyYAML==6.0.3
          "$RUNNER_TEMP/check/bin/python" scripts/contract.py /tmp/render.yaml
        env:
          ACCOUNT: ${{ vars.AWS_ACCOUNT }}
```


1. Inspect `git status --short`. Stage only the named directories and lock files. Ensure .terraform, state, backend, environment inputs, downloaded source and kubeconfig are excluded. Include the upstream license with redistributed charts. Include a change note identifying the orders CSI patch. Start with the initial trusted baseline on main in the new repository. The review workflow needs images.yaml, so enable the PR gate after baseline.
2. Run Actions → release → Run workflow → main → Run. Review the environment request. The runner tests and builds UI using upstream Java 21. It mirrors the other four reviewed images for linux/amd64. Repeated runs produce unique tags even for the same commit. Review ECR → Private registry → Repositories → each image → scanning results. Wait for results. Block promotion for unresolved critical findings, missing scans or unsupported OS unless your security owner documents a reviewed exception. Enable Inspector enhanced scanning for language package coverage. This gate is manual.
3. On the run summary → Artifacts → release-images-ATTEMPT for the latest successful attempt. The separate ui-build artifact is an intermediate Docker archive. If publishing fails choose Re-run all jobs so that the matching build artifact is created again. Extract `images.yaml` into `gitops/shop/images.yaml`. Confirm each line references your registry and tag@sha256. In a fresh shell re-export AWS_ACCOUNT or use ACCOUNT from section 2. For each service compare the artifact digest to ECR, for example `aws ecr describe-images --repository-name meridian/ui --query 'imageDetails[].[imageTags,imageDigest]'`. An OCI index digest can differ from a running platform manifest digest.
4. Settings → Rules → Rulesets → New branch ruleset → target default branch. Block deletion and force pushes, require pull request, require `static` after its first run. Require independent approval in a team. A solo lab needs a second reviewer if you turn on mandatory approvals. Protect workflow, lock and IAM paths with CODEOWNERS in an organization. Review the pinned dependencies before granting access to a sensitive environment. The supplied workflows pin actions to commit SHAs. Review updates on a separate branch.
5. The PR is the deployment decision. Never auto-merge an unreviewed CI artifact. If registry login fails, check subject, audience, environment branch and account. If tests fail before OIDC, inspect upstream Maven output. If a push fails partway, rerun and use only the new complete artifact.

```bash
# Baseline. First edit bootstrap/argo.yaml with the correct repository owner.
if grep -q 'OWNER/' bootstrap/argo.yaml; then echo 'Replace OWNER first'; exit 1; fi
cp ../retail-store-sample-app-1.6.3/LICENSE gitops/UPSTREAM-LICENSE
echo 'Orders Deployment modified for Secrets Store CSI volume and mount.' > gitops/CHANGES
git add .gitignore .github infra profiles delivery enterprise platform observability security gitops tests operations scripts bootstrap vendor.sh charts.lock source.sha256 upstream.lock
git diff --cached --stat
git ls-files --error-unmatch infra/.terraform.lock.hcl infra/iam_policy.json
```

**Stop and review** `git diff --cached` privately. No credential, state, downloaded application source, plan or environment file belongs in the commit. Verify the temporary identify workflow has been removed from main and you have pulled that change. Only then run the baseline commit.

```bash
git commit -m "Bootstrap Meridian platform and reviewed upstream charts"
git push origin main
```

**Wait for Actions.** Run the release on main. Only the publishing job gets OIDC permission. Check the scan results and place the five-service overlay in gitops/shop as described above. Continue on a clean main checkout with that new overlay.

```bash
git switch -c promote/first
helm lint gitops/shop -f gitops/shop/images.yaml
helm template shop gitops/shop -n shop -f gitops/shop/images.yaml >render.yaml
grep 'image:' render.yaml
export ACCOUNT=$(jq -er .account infra/lab.auto.tfvars.json)
python3 scripts/contract.py render.yaml
git add gitops/shop/images.yaml
git commit -m "Promote reviewed five-service release"
git push -u origin promote/first
```

GitHub → Pull requests → Compare & pull request → verify static workflow, image digests and diff → merge. Back locally run `git switch main && git pull --ff-only`. For the next release update the reviewed source reference and checksums consistently, regenerate charts as appropriate, repeat tests and promote a new overlay. For a second account copy the existing image manifests and verify digest equality. Never rebuild between testing and promotion.

### 6A • Approve a release using evidence

**Inspect before merging the promotion PR.** In GitHub → Actions open the completed run. Compare the run commit to the reviewed source lock and the target branch. The run summary contains five immutable references. Download the artifact from that run. A green build alone does not say which digest the cluster will run.


**Read an ECR image row**

Mumbai → ECR → Private registry → Repositories → meridian/ui → Images. Select the tag in images.yaml. Compare the full digest, not the abbreviated table cell. Repeat for cart, checkout, catalog and orders. Record one line per service with repository, digest, source commit and scan status.

![Read an ECR image row](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/continuousdelivery/codepipeline/ecr_image.webp)

*Screen 090 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/continuousdelivery/codepipeline/ecr_image.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/continuousdelivery/codepipeline/ecr_image.webp)*


**Determine the active scanning mode**

Open registry Scanning settings. Check whether basic or enhanced scanning applies to this repository and which filters match. The picture shows an example. Do not switch the entire organization to a billable scanning mode without authorization.

![Determine the active scanning mode](https://aws.github.io/aws-security-services-best-practices/images/security-hub/security-hub-ecr-config.png)

*Screen 091 · [Full size](https://aws.github.io/aws-security-services-best-practices/images/security-hub/security-hub-ecr-config.png) · [Source](https://aws.github.io/aws-security-services-best-practices/ko/guides/security-hub/)*


**Interpret the summary**

Open the scan findings for the image. If the result is pending, missing or unsupported, record it as unverified. A severity bar is a summary. Open individual findings to evaluate affected packages and fix availability.

![Interpret the summary](https://d2908q01vomqb2.cloudfront.net/fe2ef495a1152561572949784c16bf23abb28057/2021/12/15/InspectorECR-2.jpg)

*Screen 092 · [Full size](https://d2908q01vomqb2.cloudfront.net/fe2ef495a1152561572949784c16bf23abb28057/2021/12/15/InspectorECR-2.jpg) · [Source](https://aws.amazon.com/blogs/containers/container-scanning-updates-in-amazon-ecr-private-registries-using-amazon-inspector/)*


**Use Inspector if enhanced scanning is enabled**

Inspector → Findings → By container image. Filter by the repository and digest. A tag can change between runs in an external registry. The digest is the actual artifact identity.

![Use Inspector if enhanced scanning is enabled](https://d2908q01vomqb2.cloudfront.net/fe2ef495a1152561572949784c16bf23abb28057/2021/12/16/Screen-Shot-2021-12-14-at-10.20.35-AM-1024x467.png)

*Screen 093 · [Full size](https://d2908q01vomqb2.cloudfront.net/fe2ef495a1152561572949784c16bf23abb28057/2021/12/16/Screen-Shot-2021-12-14-at-10.20.35-AM-1024x467.png) · [Source](https://aws.amazon.com/blogs/containers/container-scanning-updates-in-amazon-ecr-private-registries-using-amazon-inspector/)*


**Identify the remediation owner**

Inspect package name, installed version, fixed version and affected image. Rebuild through the workflow for UI. For a mirrored service review a corrected upstream digest and update the lock. Recheck before approving.

![Identify the remediation owner](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2022/09/15/img10-1024x609.png)

*Screen 094 · [Full size](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2022/09/15/img10-1024x609.png) · [Source](https://aws.amazon.com/blogs/security/use-amazon-inspector-to-manage-your-build-and-deploy-pipelines-for-containerized-applications/)*


**Worked decision.** An approved UI digest ends in 28ac. The PR references another ending in 51bd. Both scans are clean. Stop promotion and reconcile the artifact and run IDs. A clean vulnerability scan does not prove you are deploying the reviewed build.

### Argo CD bootstrap

```bash
A=argo/argo-cd
helm upgrade --install argocd "$A" --version "$(ver "$A")" -n argocd --create-namespace --wait --timeout 12m
kubectl -n argocd get pods
kubectl -n argocd port-forward svc/argocd-server 8443:443
```

Use a second configured shell for additional commands or run the forward in the background. Open https://localhost:8443 through the local tunnel. Verify you are using the local server. Initial user `admin`. Read the initial password privately using `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`. Change it immediately in User Info, verify login and delete that initial secret. Keep the server private. Production requires organization SSO, tested RBAC and HA replicas. The bootstrap chart defaults are a lab simplification.

1. Generate a dedicated deploy key with `ssh-keygen -t ed25519 -N '' -f ~/.ssh/meridian-read` in a protected directory using a new filename. GitHub → repo Settings → Deploy keys → Add → paste only the .pub contents. Leave write access off. If deploy keys are disabled use a read-only GitHub App installation.
2. Argo CD → Settings → Repositories → Connect Repo → SSH. Use `git@github.com:OWNER/meridian-platform.git`, project default for a globally available credential or the dedicated project once created, and the private deploy key. Verify GitHub's published host key fingerprint against Argo’s known hosts. Never skip host verification. Require Successful before continuing. Protect and remove the local private key after secure escrow.
3. Verify the two OWNER substitutions made before the baseline commit. Project allows only this repository and namespace. Cluster resources are deliberately excluded. Keep this bootstrap file outside the chart. Do not let the application own its own project. Use one dedicated Argo installation for this lab.

**File** `bootstrap/argo.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata: {name: meridian, namespace: argocd}
spec:
  sourceRepos: ["git@github.com:OWNER/meridian-platform.git"]
  destinations:
    - {namespace: shop, server: "https://kubernetes.default.svc"}
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - {group: "", kind: Service}
    - {group: "", kind: ServiceAccount}
    - {group: "", kind: ConfigMap}
    - {group: apps, kind: Deployment}
    - {group: policy, kind: PodDisruptionBudget}
    - {group: autoscaling, kind: HorizontalPodAutoscaler}
    - {group: networking.k8s.io, kind: Ingress}
    - {group: secrets-store.csi.x-k8s.io, kind: SecretProviderClass}
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop
  namespace: argocd
  finalizers: [resources-finalizer.argocd.argoproj.io]
spec:
  project: meridian
  source:
    repoURL: git@github.com:OWNER/meridian-platform.git
    targetRevision: main
    path: gitops/shop
    helm:
      releaseName: shop
      valueFiles: [images.yaml]
  destination: {namespace: shop, server: "https://kubernetes.default.svc"}
  syncPolicy:
    automated: {prune: true, selfHeal: true, allowEmpty: false}
    retry:
      limit: 4
      backoff: {duration: 10s, factor: 2, maxDuration: 3m}
```

```bash
bash scripts/guard.sh cluster
if grep -q 'OWNER/' bootstrap/argo.yaml; then echo "Replace both repository references"; exit 1; fi
kubectl apply -f bootstrap/argo.yaml
kubectl -n argocd get application shop -w
```

Stop the watch with Ctrl+C once both states are green. Keep port-forwards running in separate terminals. Do not put a long-running foreground process in front of the next command you need to execute.

```bash
kubectl -n shop get deployment,pod,svc,ingress,pdb,hpa -o wide
kubectl -n shop get secretproviderclasspodstatus
kubectl -n shop get secret orders-db -o json | jq '.data|keys'
kubectl -n shop exec deploy/orders -- ls /mnt/orders
kubectl -n shop get events --sort-by=.lastTimestamp | tail -25
kubectl -n shop port-forward svc/ui 8080:80
```

Open http://localhost:8080. Add an item, change quantity, complete a synthetic checkout and record the order ID. Check DynamoDB items **before** checkout, since checkout can clear the cart. Verify the orders database using the temporary tunnel and the application secret from section 5, `psql` then `\dt` and `SELECT table_name FROM information_schema.tables WHERE table_schema='public';`. Identify the order table, inspect its columns with `\d` and compare its latest IDs with your recorded order. Recreate one orders pod and confirm the row remains. Remove the temporary DB access immediately. Run the section 4 carts identity check.

**Debug in order**. ComparisonError → inspect Repo URL, main, path, deploy key, Helm rendering. SyncFailed → check project allowlist and CSI CRDs. FailedMount → describe orders pod and read provider logs, association, secret version, JSON keys and token audiences. CreateContainerConfigError → check synchronized Secret keys. CrashLoopBackOff → previous logs, DB grants, DNS, network rules and schema migration. ImagePullBackOff → ECR Region, tag/digest, node role and NAT. Unhealthy ALB → check target health, security groups and UI readiness.

### 6B • Interpret Argo CD instead of guessing from the badge


**Establish a baseline**

Argo CD → Applications. An empty page before applying bootstrap/argo.yaml is normal. After applying, clear the project filter and verify that the shop application belongs to meridian.

![Establish a baseline](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui.webp)

*Screen 095 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/gitops/argocd/argocd-ui.webp)*


**Read sync separately from health**

OutOfSync means the live manifests differ from Git. Healthy describes workload condition. A running old version can be Healthy and OutOfSync simultaneously. Open App Details and compare the target SHA with main.

![Read sync separately from health](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync.webp)

*Screen 096 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync.webp)*


**Follow the resource tree**

Choose the affected Deployment → Diff. Read the desired and live image, service account and volume changes. Then open Events and the failing pod. The example tree has a different resource count.

![Follow the resource tree](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync-apps.webp)

*Screen 097 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync-apps.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/gitops/argocd/argocd-ui-outofsync-apps.webp)*


**Verify convergence**

Expect Synced and Healthy together. Record the short revision, then confirm the full Git SHA with the command below. A new revision appearing in Git while the cluster remains on the old SHA is a reconciliation problem.

![Verify convergence](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync.webp)

*Screen 098 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync.webp)*


```bash
kubectl -n argocd get application shop -o json | jq '{revision:.status.sync.revision,sync:.status.sync.status,health:.status.health.status}'
kubectl -n shop get deployments -o custom-columns='WORKLOAD:.metadata.name,READY:.status.readyReplicas,IMAGE:.spec.template.spec.containers[0].image'
kubectl -n shop get pods -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName,IMAGE_ID:.status.containerStatuses[0].imageID'
```

**Lab answer.** Synced plus Degraded means Git has been applied but something is failing at runtime. For orders check FailedMount, then database connection and migration logs. If a rollout remains Progressing, check available replicas and readiness. Do not repeatedly click Sync when the revision already matches.

### 6C • Verify the merged revision against the running cluster

Save this file with the other extracted scripts. Run from main after `git pull --ff-only` and wait for Argo to observe that commit. Use the same shell exports as Terminal B. The script performs read-only Kubernetes and AWS checks. The optional edge test makes three HTTPS requests. It stops on the first failed condition. No console action is automated by these checks.

**File** `scripts/accept.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
bash scripts/guard.sh cluster
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
helm template shop gitops/shop -n shop -f gitops/shop/images.yaml > "$tmp/expected.yaml"
python3 scripts/contract.py "$tmp/expected.yaml"
kubectl -n argocd get application shop -o json |
  jq -e --arg rev "$(git rev-parse HEAD)" '.status.sync.status=="Synced" and .status.health.status=="Healthy" and .status.sync.revision==$rev' >/dev/null
floor=3
if [[ -f infra/profile.auto.tfvars.json ]] && jq -e '.profile=="learning"' infra/profile.auto.tfvars.json >/dev/null; then floor=2; fi
kubectl get nodes -o json | jq -e --argjson floor "$floor" '[.items[]|select(any(.status.conditions[];.type=="Ready" and .status=="True"))]|length>=$floor' >/dev/null
for n in ui catalog carts checkout orders; do
  kubectl -n shop rollout status "deployment/$n" --timeout=180s
  kubectl -n shop get deploy "$n" -o json > "$tmp/$n.json"
  kubectl -n shop get endpointslice -l "kubernetes.io/service-name=$n" -o json |
    jq -e '[.items[].endpoints[]?|select(.conditions.ready==true)]|length>=1' >/dev/null
done
python3 - "$tmp" <<'PY'
import sys,yaml,json
from pathlib import Path
root=Path(sys.argv[1])
for o in yaml.safe_load_all((root/'expected.yaml').read_text()):
    if not o or o["kind"]!="Deployment": continue
    n=o["metadata"]["name"]
    live=json.loads((root/(n+".json")).read_text())
    a=live["spec"]["template"]["spec"]
    b=o["spec"]["template"]["spec"]
    if a["serviceAccountName"]!=n or a["containers"][0]["image"]!=b["containers"][0]["image"] or live["status"].get("availableReplicas",0)<2:
        raise SystemExit("STOP: deployment mismatch or too few replicas: "+n)
PY
kubectl -n shop get secretproviderclasspodstatus -o json |
 jq -e '[.items[]|select(.status.secretProviderClassName=="orders-db" and .status.mounted==true)]|length>=2' >/dev/null
kubectl -n shop get hpa ui -o json | jq -e 'any(.status.conditions[];.type=="ScalingActive" and .status=="True")' >/dev/null
kubectl -n shop get ingress storefront -o json | jq -e '.status.loadBalancer.ingress[0].hostname|length>0' >/dev/null
echo "PASS: deployment revision, availability, routing, identity bindings, CSI and HPA"
if [[ ${1:-} == edge ]]; then
  zone=$(jq -er .zone infra/lab.auto.tfvars.json)
  base="https://shop.$zone"
  curl -fsS --max-time 25 --proto '=https' "$base/" -o "$tmp/page"
  grep -Eiq '<html|<!doctype html' "$tmp/page"
  for path in actuator/health metrics; do
    code=$(curl -sS --max-time 20 -o /dev/null -w '%{http_code}' "$base/$path")
    [[ "$code" == 403 ]] || { echo "STOP: $path returned $code instead of 403"; exit 1; }
  done
  echo "PASS: storefront HTML and two expected WAF denials"
fi
```

```bash
export ACCOUNT=$(jq -er .account infra/lab.auto.tfvars.json)
bash scripts/accept.sh
```

**Expected** • five completed rollouts, a Ready endpoint for every service, two mounted order volumes and an active HPA. If the script exits before the last PASS, inspect `kubectl -n argocd get app shop -o yaml`, then `kubectl -n shop get deployments,hpa,ingress,endpointslices` and `kubectl -n shop get secretproviderclasspodstatus`. Do not hide errors with `|| true`. A green result does not test real checkout data. Repeat the SQL evidence check and IAM test separately.

## 7 Edge

### Route 53, ACM, CloudFront, WAF and Shield

1. In Mumbai EC2 → Load Balancers locate the ingress ALB by its Kubernetes tags. Note its DNS name and ARN. Listeners → HTTPS 443 → certificate `origin.$ZONE`. Target Groups → Targets should show healthy UI pod IPs on 8080. Compare with `kubectl -n shop get pods -o wide`. An ALB absence usually means a controller error. Run `kubectl -n shop describe ingress storefront` and `kubectl -n kube-system logs deploy/aws-load-balancer-controller --tail=80`.
2. Route 53 → public lab hosted zone → Create record → name `origin` → A → Alias → Application and Classic Load Balancer → Mumbai → select ALB → Create. Wait for DNS. A curl from your laptop should time out because only the CloudFront managed prefix list can enter. Keep the Terraform-managed ACM validation CNAME.
3. Generate a random origin-only value privately with `openssl rand -hex 32`. Store it in a password manager. In WAF → Mumbai → create a Regional web ACL for the ALB. Default Block. Add a regular rule **AllowDistribution** inspecting single header `x-meridian-origin`, exactly matches the value, transformation None, action Allow. Associate the ALB. Disable request sampling on this rule and ACL, redact the header from logs and restrict readers of WAF and CloudFront configuration. A leaked value can be reused through another distribution. Rotate with an overlap rule. Confirm association after every ALB recreation. Never put this header in Git.
4. Switch to **us-east-1** → ACM → Request public certificate → `shop.$ZONE` → DNS validation → Create records in Route 53. Wait for Issued. CloudFront uses this viewer certificate. The ALB uses the separate regional certificate.
5. WAF → Global (CloudFront) → IP sets → create IPv4 set with your own public egress /32. Create a global ACL with default Block. Add AWS managed Common Rule Set in Count initially, a rate-based rule blocking above your measured test rate, a URI-path Block for /actuator and /metrics prefixes, then Allow for that IP set last. Select a five-minute evaluation window and start with 1,000 requests per IP for the lab. Inspect false positives before moving managed rules to Block. If using IPv6 create an equivalent /128 set and OR the conditions or disable IPv6 for the lab.
6. CloudFront → Distributions → Create → single website, custom origin `origin.$ZONE`. Origin protocol HTTPS only, port 443, TLS 1.2. Add the origin-only header from step 3. Viewer protocol Redirect HTTP to HTTPS. Allow all seven HTTP methods, use managed **CachingDisabled** and **AllViewerExceptHostHeader** so cookies and query strings reach the service and the origin Host matches the Ingress. Do not cache checkout or personalized responses. Set alternate domain `shop.$ZONE`, select the N. Virginia ACM certificate and a modern TLS policy. Choose the global ACL. Check applicable plan costs and wait for Deployed.
7. Route 53 → create `shop` A alias to the distribution. Add AAAA only when IPv6 is enabled with appropriate WAF access. Validate from your permitted public IP. WAF → global ACL → sampled requests or privacy-filtered logs. Confirm the intended allow rule. Verify a second authorized test client outside the IP set receives 403. Shield Standard supplies baseline protection automatically for eligible endpoints. No Shield Advanced subscription is needed here.

```bash
dig +short "shop.$ZONE"
curl -sSI "http://shop.$ZONE/"
curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' "https://shop.$ZONE/"
openssl s_client -connect "shop.$ZONE:443" -servername "shop.$ZONE" </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates
```

Expect an HTTPS redirect then a successful page or valid application redirect. Repeat checkout over HTTPS. A 403 at the edge can be the IP set or the origin ACL. Compare both WAF metrics. A 502 suggests DNS, certificate mismatch or a closed origin. A 503 suggests no healthy targets. Use origin request IDs and ALB logs to separate these cases. Check user redirects for the correct public hostname before acceptance.


### 7A • Verify each TLS hop and both firewalls

Use these pictures while performing section 7. They show the location of key controls in different console generations. Complete the regional origin first. The viewer hostname and the origin hostname must resolve to different targets.


**Identify the controller-owned ALB**

EC2 → Load Balancers. Match the DNS name to the Ingress address. Under Tags look for the Kubernetes cluster and ingress stack. Confirm scheme Internet-facing and the profile’s edge subnet IDs. Never create a second ALB here.

![Identify the controller-owned ALB](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-lb.webp)

*Screen 099 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-lb.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-lb.webp)*


**Check the listener**

Listeners and rules → HTTPS:443. The older example shows HTTP:80. Meridian permits only HTTPS from CloudFront. Confirm the default certificate covers the origin name and the security group references the managed origin-facing prefix list.

![Check the listener](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-listener.webp)

*Screen 100 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-listener.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-listener.webp)*


**Inspect rule priority**

Choose View rules. Expect host origin.YOUR_ZONE and path prefix / → UI target group. Follow the target group → Targets. Compare pod IPs with the endpoint slices. Default fixed 404 can be normal for a host that does not match.

![Inspect rule priority](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-rules.webp)

*Screen 101 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-rules.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/fundamentals/exposing/ingress/multiple-ingress-rules.webp)*


**Check the origin DNS row**

Route 53 → Hosted zones → your delegated zone → origin. A alias should target the Mumbai ALB. Do not use the distribution hostname for origin or you may create a loop.

![Check the origin DNS row](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2024/11/18/figure-6-Screenshot-Route-53-Selection-1.png)

*Screen 102 · [Full size](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2024/11/18/figure-6-Screenshot-Route-53-Selection-1.png) · [Source](https://aws.amazon.com/blogs/networking-and-content-delivery/migrate-amazon-ecs-service-communication-to-amazon-vpc-lattice/)*


**Request the viewer certificate**

In N. Virginia choose ACM → Request public certificate. Enter shop followed by the actual delegated zone. Use DNS validation. The Mumbai certificate exists separately in Terraform.

![Request the viewer certificate](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2024/05/02/ML-16059_image010.png)

*Screen 103 · [Full size](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2024/05/02/ML-16059_image010.png) · [Source](https://aws.amazon.com/blogs/machine-learning/build-a-serverless-exam-generator-application-from-your-own-lecture-content-using-amazon-bedrock/)*


**Confirm ownership**

Open certificate → Domains. Create the offered validation CNAME in the authoritative zone. A CNAME proving ownership does not carry website traffic. Wait for Issued and leave the validation record for renewal.

![Confirm ownership](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2017/11/20/SNAG-11-17-2017-7-a.png)

*Screen 104 · [Full size](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2017/11/20/SNAG-11-17-2017-7-a.png) · [Source](https://aws.amazon.com/blogs/security/easier-certificate-validation-using-dns-with-aws-certificate-manager/)*


**Configure the distribution origin**

Choose a custom origin or the corresponding load balancer workflow. Use the origin hostname covered by ACM, HTTPS only, 443, and the private origin header. Do not point directly at the AWS-generated ALB hostname if that name does not match the certificate.

![Configure the distribution origin](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2025/08/29/Picture2-7-1024x512.png)

*Screen 105 · [Full size](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2025/08/29/Picture2-7-1024x512.png) · [Source](https://aws.amazon.com/blogs/networking-and-content-delivery/amazon-cloudfront-now-supports-ipv6-origins-for-end-to-end-ipv6-delivery/)*


**Locate protocol and ports**

Open Distribution → Origins → select the custom origin → Edit. Check Minimum origin SSL protocol TLS 1.2. Under Behaviors confirm CachingDisabled and forwarding of cookies and query strings. Do not copy cleartext options shown in an illustration.

![Locate protocol and ports](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/what-you-need-to-know-about-amazon-ses-tracking-part-one29.jpg)

*Screen 106 · [Full size](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/what-you-need-to-know-about-amazon-ses-tracking-part-one29.jpg) · [Source](https://aws.amazon.com/cn/blogs/china/what-you-need-to-know-about-amazon-ses-tracking-part-one/)*


**Distinguish the two WAF scopes**

Regional in Mumbai protects the ALB and checks the private header. Global protects CloudFront and limits viewer IPs. Confirm the protected resource ARN before associating. A global IP set cannot be directly reused by a regional ACL.

![Distinguish the two WAF scopes](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2023/09/21/image-13.png)

*Screen 107 · [Full size](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2023/09/21/image-13.png) · [Source](https://aws.amazon.com/blogs/compute/integrating-aws-waf-with-your-amazon-lightsail-instance/)*


**Build explicit viewer rules**

Open Rules → Add rules → Add my own rules. Put protective block rules before any terminating allow. Block paths starting /actuator or /metrics and validate from the permitted client. Allow only your approved test IP, then default Block.

![Build explicit viewer rules](https://d2908q01vomqb2.cloudfront.net/2a459380709e2fe4ac2dae5733c73225ff6cfee1/2023/06/26/image8-2.png)

*Screen 108 · [Full size](https://d2908q01vomqb2.cloudfront.net/2a459380709e2fe4ac2dae5733c73225ff6cfee1/2023/06/26/image8-2.png) · [Source](https://aws.amazon.com/ko/blogs/tech/three-most-important-aws-waf-rate-based-rules/)*


**Read the final priority order**

Top priority runs first. Review Count versus Block, managed rule exclusions and the final Allow. Test both a permitted GET and a denied path. Check both ACLs for the matching rule before debugging Kubernetes.

![Read the final priority order](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2023/09/25/NetCDNBlog-834-7.-1.png)

*Screen 109 · [Full size](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2023/09/25/NetCDNBlog-834-7.-1.png) · [Source](https://aws.amazon.com/blogs/networking-and-content-delivery/cost-effective-ways-for-securing-your-web-applications-using-aws-waf/)*


**Point the viewer at CloudFront**

Create record → name shop → A → Alias on → Alias to CloudFront distribution. Select the distribution containing the shop alternate name. Do not use a wildcard for this lab. Confirm with dig and the TLS test.

![Point the viewer at CloudFront](https://d2908q01vomqb2.cloudfront.net/b7eb6c689c037217079766fdb77c3bac3e51cb4c/2021/07/08/defining-a-quick-record.png)

*Screen 110 · [Full size](https://d2908q01vomqb2.cloudfront.net/b7eb6c689c037217079766fdb77c3bac3e51cb4c/2021/07/08/defining-a-quick-record.png) · [Source](https://aws.amazon.com/blogs/infrastructure-and-automation/deploy-spa-with-personalized-subdomains-using-aws-cdk/)*


| Browser symptom | Question to answer first | Decisive evidence |
|---|---|---|
| DNS NXDOMAIN | Is the zone delegated? | Parent NS response matches the hosted zone. |
| Certificate warning | Which endpoint terminated TLS? | Compare SAN and issuer with the viewer certificate. |
| 403 | Was this the viewer ACL or origin ACL? | Global and regional rule metrics for the same minute. |
| 404 at the ALB | Which Host reached the listener? | Compare origin domain, Host forwarding and listener condition. |
| 502 | Can CloudFront establish origin TLS? | Origin hostname, issued Mumbai certificate and TLS policy. |
| 503 | Are healthy targets available? | Target health reason plus UI readiness and endpoint slices. |
| Cart shared between users | Is a personalized page cached? | Stop exposure immediately. Inspect behavior, cookies, cache headers and invalidate affected content. |

### 7B • Finish public verification

Run from the permitted IP. This test expects the root to return HTML directly. If your version redirects, inspect the Location header and verify the destination is the approved viewer hostname before adjusting the test. Both diagnostics paths must be blocked at the viewer edge.

```bash
bash scripts/accept.sh edge
```

Run the browser checkout in two separate private profiles. Verify the second profile never sees the first profile’s cart. From a second authorized client outside the allowlist, verify that even the root returns 403. If any isolation test fails, stop traffic at the viewer ACL, preserve access logs and resolve it before continuing.

## 8 Operations

### A working backup-event pipeline

Terraform created a rule, queue, DLQ, encrypted bucket, KMS key, two queue alarms and an SNS topic. Finish the consumer below. The only Python handler in this section is an **infrastructure operations function**. No storefront business logic is included. The backup event log is evidence, separate from actual recovery points. EventBridge delivery can be best effort. Always reconcile with AWS Backup Jobs.

1. In AWS Backup → Settings confirm service opt-ins. Vaults → meridian-daily. Plans → meridian → daily → note 01:00 UTC, 14-day retention. Verify resource assignments. In SNS → Subscriptions confirm email status Confirmed. Publish a test message to meridian-oncall and verify delivery. This email channel is for the exercise. A real on-call system needs acknowledgements and escalation.
2. Lambda → Create function → Author from scratch → `meridian-archive` → supported Python 3.13 runtime, x86_64 → new role with basic Lambda permissions. Leave VPC off because this function uses AWS APIs only. Configuration → General → timeout 25 seconds, memory 256 MB. Under Environment variables add BUCKET and TOPIC using `terraform -chdir=infra output -raw archive` and `terraform -chdir=infra output -raw topic`. Set ACCOUNT to your 12-digit ID.
3. Configuration → Permissions → execution role → Add permissions → Create inline policy → JSON. Substitute ACCOUNT_ID everywhere and KEY_ARN with the actual KMS key ARN from bucket encryption properties. The default key policy must allow account IAM delegation. Save as meridian-events. Use this role only for this function.

```json
{
  "Version":"2012-10-17",
  "Statement":[
    {"Effect":"Allow","Action":["sqs:ReceiveMessage","sqs:DeleteMessage","sqs:GetQueueAttributes"],"Resource":"arn:aws:sqs:ap-south-1:ACCOUNT_ID:meridian-events"},
    {"Effect":"Allow","Action":"s3:PutObject","Resource":"arn:aws:s3:::meridian-events-ACCOUNT_ID/backup/*"},
    {"Effect":"Allow","Action":["kms:GenerateDataKey","kms:Decrypt"],"Resource":"KEY_ARN","Condition":{"StringEquals":{"kms:ViaService":"s3.ap-south-1.amazonaws.com"}}},
    {"Effect":"Allow","Action":"sns:Publish","Resource":"arn:aws:sns:ap-south-1:ACCOUNT_ID:meridian-oncall"}
  ]
}
```

4. Code → lambda_function.py → replace editor content with this hook → Deploy. Runtime handler `lambda_function.lambda_handler`. The stable key groups retries by event ID. With versioning, retries can still create extra versions and duplicate pages. Deduplicate downstream by job ID and state.

**File** `operations/lambda_function.py`

```python
import json, os, uuid, boto3
s3 = boto3.client("s3")
sns = boto3.client("sns")

def lambda_handler(event, context):
    for record in event["Records"]:
        ev = json.loads(record["body"])
        if ev["account"] != os.environ["ACCOUNT"] or ev["source"] != "aws.backup":
            raise ValueError("unexpected event")
        key = "backup/" + str(uuid.UUID(ev["id"])) + ".json"
        detail = ev["detail"]
        state = detail.get("state") or detail.get("status") or "UNKNOWN"
        s3.put_object(Bucket=os.environ["BUCKET"], Key=key,
                      Body=json.dumps(ev).encode(), ContentType="application/json")
        if state in {"FAILED","ABORTED","EXPIRED","PARTIAL","UNKNOWN"}:
            sns.publish(TopicArn=os.environ["TOPIC"], Subject="Check AWS Backup",
                        Message=f"{state} job={detail.get('backupJobId')} event={key}")
        print(json.dumps({"state":state,"key":key}))
```

5. Lambda → Add trigger → SQS → meridian-events, batch size 1, batch window 0, enabled. The queue visibility timeout of 180s exceeds six function timeouts. Open SQS → meridian-events → Send and receive → Send this synthetic event after replacing the account. Confirm a new object under backup/, KMS encryption on its Properties tab, one function log and a test email.

```json
{"id":"f6666019-d711-4908-bcdb-efbbbdf0c234","account":"ACCOUNT_ID","source":"aws.backup","detail-type":"Backup Job State Change","detail":{"state":"FAILED","backupJobId":"LAB-TEST"}}
```

6. Verify the actual producer too. AWS Backup → Protected resources → Create on-demand backup → RDS → meridian-orders → meridian-daily → IAM role meridian-backup → retention 2 days → Create. Follow job state. EventBridge → Rules → meridian-backup-events → Monitoring → matched events and failed invocations. Search archive objects for the actual job ID. Check both the completed recovery point and the event.
7. To test the DLQ, send one invalid synthetic message in this isolated queue. Watch Lambda Errors and receive attempts across multiple visibility intervals. After the redrive threshold the DLQ alarm should fire. Inspect only the synthetic item and delete it after the drill. For valid failed records repair the consumer before starting a controlled DLQ redrive. Configure a separate EventBridge target DLQ in production to catch failures before SQS acceptance.

### 8A • Trace one backup event

**Inspect the Terraform plan and perform one on-demand test.** Use the backup job ID as your correlation key. Capture the resource ARN, event timestamp, archive object key and function request ID. The Backup service’s recovery point is the restore source. The JSON file is an audit record.


**Enter AWS Backup**

Open AWS Backup in Mumbai. Choose Settings → Service opt-in. Verify Amazon RDS and DynamoDB. Avoid changing unrelated settings in an organization that centrally manages backup policies.

![Enter AWS Backup](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/2.png)

*Screen 111 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/2.png)*


**Understand plan creation**

Backup plans → meridian. The comparable wizard choice would be Build a new plan. Terraform has already created it. Do not click Create plan again.

![Understand plan creation](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/3.png)

*Screen 112 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/3.png)*


**Check the daily rule**

Open daily. Verify the target vault meridian-daily, daily schedule at 01:00 UTC, equivalent to 06:30 IST, and 14-day retention. Check the actual date and time zone shown by the console.

![Check the daily rule](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/4.png)

*Screen 113 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/4.png)*


**Verify the vault**

Vaults → meridian-daily → Details. Record the vault ARN and encryption key. Do not infer the recovery point key solely from the vault key. Check the recovery point itself when a backup finishes.

![Verify the vault](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/5.png)

*Screen 114 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/5.png)*


**Inspect the saved plan**

Return to the plan overview. Find the backup rules and resource assignments sections. A backup plan without an assignment protects nothing.

![Inspect the saved plan](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/7.png)

*Screen 115 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/7.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/7.png)*


**Identify the selection**

Open orders-cart. Check the IAM role and both exact ARNs. This deployment uses explicit resource ARNs. A tag-based example in the screenshot is an alternative, not an instruction to include other databases.

![Identify the selection](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/8.png)

*Screen 116 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/8.png)*


**Verify what is protected**

Open the plan’s resource assignment details. Check that the RDS identifier and DynamoDB table belong to the workload account. For a newly created plan the Protected resources list can be empty until the first completed job.

![Verify what is protected](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/10.png)

*Screen 117 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/3-backupplan/10.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/3-backupplan/10.png)*


**Run an on-demand job**

Select the RDS resource and the lab vault. Choose the lab role and approved short retention. Submit only once for this exercise. Record the job ID. Example resource types may differ.

![Run an on-demand job](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/2.png)

*Screen 118 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/2.png)*


**Follow job state**

Jobs → Backup jobs. Filter the time range and match the ID. Wait for Completed and open the recovery point. A failed job should expose a reason. Compare IAM, key permissions and the rule window.

![Follow job state](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/3.png)

*Screen 119 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/3.png)*


**Check EventBridge delivery**

EventBridge → Rules → default bus → meridian-backup-events → Targets. Confirm the SQS ARN ends meridian-events. Example rule names differ. Monitoring should show matched events without failed invocations.

![Check EventBridge delivery](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AqAfzHPXhY1ZXI4-2uN2EbQ.png)

*Screen 120 · [Full size](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AqAfzHPXhY1ZXI4-2uN2EbQ.png) · [Source](https://medium.com/%40anuj.garg31/assess-macies-capabilities-for-pii-data-and-send-results-to-grafana-for-visualization-f0373b179a95)*


**Configure the Lambda trigger**

Lambda → meridian-archive → Add trigger → SQS. Select the standard source queue, batch size 1, zero batch window. Leave optional maximum concurrency unset initially. Check the execution role has polling permissions.

![Configure the Lambda trigger](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2023/01/11/Configuring-the-maximum-concurrency-for-an-SQS-trigger-in-the-console..png)

*Screen 121 · [Full size](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2023/01/11/Configuring-the-maximum-concurrency-for-an-SQS-trigger-in-the-console..png) · [Source](https://aws.amazon.com/blogs/compute/introducing-maximum-concurrency-of-aws-lambda-functions-when-using-amazon-sqs-as-an-event-source/)*


**Confirm polling settings**

Choose the ordinary on-demand polling mode for this small workload. Do not enable paid provisioned pollers from the example. Check the mapping is Enabled and view Last processing result.

![Confirm polling settings](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2025/07/07/sqs-provision-01-1024x541.png)

*Screen 122 · [Full size](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2025/07/07/sqs-provision-01-1024x541.png) · [Source](https://aws.amazon.com/blogs/aws/aws-lambda-enhances-sqs-processing-with-new-provisioned-mode-3x-faster-scaling-16x-higher-capacity/)*


**Verify SNS independently**

SNS → Topics → meridian-oncall → Subscriptions. Check endpoint and Confirmed. Publish a harmless test with no customer information. A confirmed subscription does not prove that Lambda can publish to this ARN.

![Verify SNS independently](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/4-notification/2.png)

*Screen 123 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/4-notification/2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/4-notification/2.png)*


**Find the missing hop.** A completed backup and no archive object means compare MatchedEvents → Invocations → SQS NumberOfMessagesSent → Lambda Invocations → Lambda Errors → S3 object versions. Visible count can be zero when the consumer is fast. If Invocations increases and Errors rises, open the function log stream. A KMS denial on PutObject points to the archiver role and key policy. Changing the backup role would not repair that failure.

### API Gateway • signed operational probe without another application

Use a REST API with an AWS service integration to return queue backlog to an authorized operator. No application credentials or public unauthenticated method are required.

1. IAM → Roles → Create role → AWS service → API Gateway. Verify the trust principal is `apigateway.amazonaws.com` with sts:AssumeRole. Name `meridian-api-queue`. Remove unrelated managed grants from this dedicated role. Add a single inline Allow for `sqs:GetQueueAttributes` on `arn:aws:sqs:ap-south-1:ACCOUNT_ID:meridian-events`.
2. API Gateway → Create API → REST API → Build → Regional → `meridian-ops`. Resources → Create resource `/backlog` → Create method GET → Integration type AWS service → Mumbai → Simple Queue Service (SQS) → HTTP method POST → Use path override → `ACCOUNT_ID/meridian-events` without leading slash → execution role ARN from step 1. Save. Set Method request → Authorization **AWS_IAM**.
3. Integration request → HTTP headers → add `Content-Type` mapped from static value `'application/x-www-form-urlencoded'` including single quotes. Mapping templates → passthrough Never → application/json → template `Action=GetQueueAttributes&AttributeName.1=ApproximateNumberOfMessages&Version=2012-11-05`. Save. Method response add 200 and 400. Integration responses map default success to 200 and `4\d{2}` to 400. Keep raw SQS payload for this lab. Confirm the body contains the attribute, since a misconfigured default response can hide integration errors.
4. Test tab → GET → test. Deploy API → new stage `lab`. In stage settings enable detailed metrics and throttling at 2 requests/sec with burst 5. For access logs create a CloudWatch log group and set a minimal format with request ID, status and integration latency. Configure the account’s API Gateway CloudWatch role if required. Avoid data tracing and request bodies. Invoke the URL without signing and expect 403.
5. Grant the intended reader `execute-api:Invoke` only on `arn:aws:execute-api:ap-south-1:ACCOUNT_ID:API_ID/lab/GET/backlog`. Test with a signed request. In a temporary Python environment install boto3. Use the operator SSO profile, then repeat with a restricted reader. No access keys need to be copied.

```bash
export API_ID=replace_me
python3 - <<'PY'
import os,boto3,urllib.request
from botocore.awsrequest import AWSRequest
from botocore.auth import SigV4Auth
url="https://"+os.environ["API_ID"]+".execute-api.ap-south-1.amazonaws.com/lab/backlog"
r=AWSRequest(method="GET",url=url,headers={"Content-Type":"application/json"})
SigV4Auth(boto3.Session().get_credentials().get_frozen_credentials(),"execute-api","ap-south-1").add_auth(r)
print(urllib.request.urlopen(urllib.request.Request(url,headers=dict(r.headers)),timeout=10).read().decode())
PY
```

### 8B • Check the API Gateway request path


**Read left to right**

API Gateway → REST APIs → meridian-ops → Resources → /backlog → GET. The method request authorizes the caller. The integration request invokes SQS with an execution role. The two response panels govern what the caller receives. The example resource path differs.

![Read left to right](https://d2908q01vomqb2.cloudfront.net/0716d9708d321ffb6a00818614779e779925365c/2016/12/26/Screen-Shot-2016-12-26-at-11.23.56-AM.png)

*Screen 124 · [Full size](https://d2908q01vomqb2.cloudfront.net/0716d9708d321ffb6a00818614779e779925365c/2016/12/26/Screen-Shot-2016-12-26-at-11.23.56-AM.png) · [Source](https://aws.amazon.com/blogs/developer/api-gateway-java-sdk/)*


**Locate mapping templates**

Open Integration request → Edit → Mapping templates. Use the SQS service integration from section 8. Do not use the Lambda backend shown in this example. Pass the form-encoded action and inspect the test log for the actual endpoint request body.

![Locate mapping templates](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2022/06/09/5-API-gateway-open-mapping-templates.png)

*Screen 125 · [Full size](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2022/06/09/5-API-gateway-open-mapping-templates.png) · [Source](https://aws.amazon.com/blogs/compute/using-api-gateway-mapping-templates-to-handle-changes-in-your-back-end-apis/)*


| Test | Expected | Failure usually indicates |
|---|---|---|
| Console method test | Queue attributes in response | Mapping or service role if SQS rejects the request |
| Unsigned stage GET | HTTP 403 | If 200, inspect method authorization and redeploy immediately |
| Signed approved role | HTTP 200 with the named attribute | If 403, check execute-api ARN including stage, verb and path |
| Change without deployment | Existing stage keeps the previous behavior | Deploy the reviewed method configuration to lab and retest |

Use **Stages → lab → Deployment history** to verify the stage points to the intended deployment. When reading access logs, distinguish API Gateway status from upstream integration status.

## 9 Observability

### Build a signal map before a dashboard

| Symptom | First signal | Follow-up | Owner |
|---|---|---|---|
| Browser 403 | CloudFront 4xx, WAF BlockedRequests | Global versus regional ACL | Edge |
| 502/503 | ALB ELB versus Target 5xx | HealthyHostCount, endpoint slices | Platform |
| Checkout slow | TargetResponseTime p95 | UI trace, Redis latency, DB waits | Service |
| Pod restarts | kube-state-metrics | Previous log and termination reason | Service |
| Pods Pending | Scheduler events | ASG limit, subnet IPs, CSI topology | Platform |
| Missing backup | Jobs and last recovery point | EventBridge, SQS age, Lambda errors | Data |
| Missing telemetry | Agent readiness and scrape up | IAM, targets, retention | Platform |

```mermaid
flowchart LR
  E[EKS control plane] --> CL[CloudWatch Logs]
  P[Pods stdout] --> FB[Fluent Bit] --> CL
  J[UI and Orders JVM] --> OT[OTel instrumentation] --> AS[Application Signals and X-Ray]
  N[Nodes and pods] --> CW[CloudWatch agent] --> CI[Container Insights]
  KM[kube-state-metrics and kubelet] --> PM[Prometheus on gp3] --> GF[Grafana]
  AL[ALB and RDS metrics] --> CA[CloudWatch alarms] --> SN[SNS email]
  PM --> AM[Alertmanager • local inspection]
```

CloudWatch is the durable paging path here. Prometheus is local to this cluster. It can go down with the cluster. The supplied Grafana and Prometheus setup is single-instance and has no independent long-term metrics store. Local Alertmanager is for learning and has no external receiver configured. For a critical system use a redundant remote metrics backend, tested deduplication and external synthetic probes.

### A. CloudWatch agents, control-plane logs and retention

1. EKS → meridian → Observability / Add-ons → amazon-cloudwatch-observability. Check version, health, configuration and the meridian-pod-cw association. CloudWatchAgentServerPolicy should be attached to the role for `amazon-cloudwatch/cloudwatch-agent`. Check the actual service accounts in use. If the installed version creates an independent log-forwarder account requiring AWS access, add a separate Pod Identity association and scoped log permissions for that exact account. Never give every node administrative access.
2. Confirm the collector and forwarder exist on every expected node. Inspect events and recent logs. Check the add-on schema for your pinned version before switching between classic and OTel Container Insights, since metric names and dimensions can differ. Avoid installing a second Fluent Bit agent reading the same files.

```bash
kubectl -n amazon-cloudwatch get ds,deploy,pod,sa
kubectl -n amazon-cloudwatch get pods -o custom-columns='POD:.metadata.name,SA:.spec.serviceAccountName,NODE:.spec.nodeName'
kubectl -n amazon-cloudwatch get events --sort-by=.lastTimestamp | tail -20
aws eks describe-addon --cluster-name meridian --addon-name amazon-cloudwatch-observability --query 'addon.[status,health.issues,addonVersion]'
aws logs describe-log-groups --log-group-name-prefix /aws/containerinsights/meridian --query 'logGroups[].logGroupName'
aws logs describe-log-groups --log-group-name-prefix /aws/eks/meridian --query 'logGroups[].logGroupName'
```

3. CloudWatch → Logs → Log groups → `/aws/eks/meridian/cluster`. Inspect audit streams for a recent `kubectl get pods`. Select application, host and dataplane groups under `/aws/containerinsights/meridian/` where present. For this exercise set app logs 14 days, host and dataplane 7 days, Lambda logs 14 days, RDS PostgreSQL logs 14 days. The EKS API group is managed for 30 days in Terraform. Central trail retention is independent. Exclude payment data, addresses, authorization headers and secret values before ingestion.
4. Logs Insights → select application group → time Last 15 minutes → run the first query after browsing the site. Expand an event to verify field names. Save as `Meridian / recent errors`. Empty output can mean healthy traffic. Remove the last filter to prove ingestion first.

```text
fields @timestamp, kubernetes.pod_name, kubernetes.container_name, log
| filter kubernetes.namespace_name = "shop"
| filter log like /(?i)(error|exception|timeout|refused)/
| sort @timestamp desc
| limit 100
```

5. Select the EKS control-plane group instead. Search for authorization failures. Correlate username, verb and target namespace with the IAM session. Kubernetes audit data records Kubernetes requests. CloudTrail records AWS API requests.

```text
fields @timestamp, user.username, verb, objectRef.resource, objectRef.namespace, responseStatus.code
| filter @logStream like /kube-apiserver-audit/
| filter responseStatus.code in [401,403]
| stats count(*) as denied by user.username, verb, objectRef.resource, bin(5m)
| sort denied desc
```

6. CloudTrail → Event history → filter Event name `CreatePodIdentityAssociation` or `UpdateClusterConfig`. Open event JSON and compare account, event source, request parameters and userIdentity. Event history is regional and management-focused. Enable selected S3 data events on the evidence bucket through the governance owner if object-level auditing is required. Assess ingestion costs first.
7. CloudWatch → Insights → Container Insights → EKS → choose meridian → namespace shop → workloads → orders → pod → node. Compare requested versus actual memory, node utilization, network and restarts. Use a five-minute period for a daily view and one minute during a fault. Missing data is an instrumentation issue until proven otherwise. Check agent logs, outbound 443, DNS, role assumptions and Region.

### 9A • From a Kubernetes action to a searchable event

**Inspect first.** In Terminal B run `date -u`, then `kubectl -n shop get deployments`. Write down that UTC time. In the console set a recent 15-minute window and select Mumbai. Keep this window fixed while comparing the EKS log group and the application group.


**Find the five control-plane categories**

EKS → meridian → Observability → Control plane logging. API, Audit, Authenticator, Controller manager and Scheduler should all be enabled. Expand logging settings only for comparison.

![Find the five control-plane categories](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-control-plane-logging-tab.webp)

*Screen 126 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-control-plane-logging-tab.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-control-plane-logging-tab.webp)*


**Compare the switches**

API covers server activity. Audit records who requested a change. Authenticator records identity decisions. Controller manager reconciles desired state. Scheduler explains placement. Terraform owns the selected categories. Cancel the form.

![Compare the switches](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-enable-control-plane-logging.webp)

*Screen 127 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-enable-control-plane-logging.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-enable-control-plane-logging.webp)*


**Follow a log link**

Select the audit or scheduler log link to reach CloudWatch. New streams may take several minutes. A disabled category cannot provide retroactive history.

![Follow a log link](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-logging-tab.webp)

*Screen 128 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-logging-tab.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-logging-tab.webp)*


**Choose the correct group**

CloudWatch → Logs → Log groups. Search `/aws/eks/meridian/cluster`. Confirm retention 30 days. Check the group’s most recent ingestion before assuming a query is broken.

![Choose the correct group](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-loggroup.webp)

*Screen 129 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-loggroup.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-loggroup.webp)*


**Pick the stream**

Filter by kube-apiserver-audit, sort by latest event and inspect timestamps. Streams can rotate across control-plane instances. Run group-level queries for the full picture.

![Pick the stream](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-logstream.webp)

*Screen 130 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-logstream.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/logging-cluster-cw-logstream.webp)*


**Open Logs Insights**

Choose Logs Insights QL. Clear the previous query. Set Last 15 minutes or select an absolute interval around your recorded UTC time.

![Open Logs Insights](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-initial.webp)

*Screen 131 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-initial.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/log-insights-initial.webp)*


**Select only the audit group**

Use the group selector to include the EKS cluster group. Avoid all-account searches. Run the query below and inspect scanned bytes as well as result count.

![Select only the audit group](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-group.webp)

*Screen 132 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-group.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/log-insights-group.webp)*


```text
fields @timestamp, user.username, verb, objectRef.resource, objectRef.namespace, responseStatus.code
| filter @logStream like /kube-apiserver-audit/
| filter objectRef.namespace = "shop" and objectRef.resource = "deployments"
| filter verb = "list"
| sort @timestamp desc
| limit 20
```


**Read the result**

The illustration shows an aggregated query. For the list query first use the results table. Match your principal and time. If no record, widen to 30 minutes, check the selected group and remove the namespace filter. A query returning zero rows is not evidence of zero requests.

![Read the result](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-query.webp)

*Screen 133 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/cluster-logging/log-insights-query.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/cluster-logging/log-insights-query.webp)*


**Switch to application logs**

Choose `/aws/containerinsights/meridian/application` when present. The log group names depend on the installed collection mode. Look for the container log group created by the installed agent.

![Switch to application logs](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/log-group.webp)

*Screen 134 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/log-group.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/pod-logging/log-group.webp)*


**Drill into a pod stream**

Filter by orders or ui and sort by last event. Select the stream closest to your checkout timestamp. A restarted pod may write to another stream.

![Drill into a pod stream](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/log-streams.webp)

*Screen 135 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/log-streams.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/pod-logging/log-streams.webp)*


**Inspect one raw event**

Expand an event. Locate the namespace, pod, container, timestamp and message. Adapt the section 9 query to the fields present. If JSON is nested in the log string, start with a search of @message. Keep sensitive data out of incident screenshots.

![Inspect one raw event](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/logs.webp)

*Screen 136 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/logging/pod-logging/logs.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/logging/pod-logging/logs.webp)*


**Solved exercise.** Audit events appear but the application group is absent. The EKS API logging path is working independently. Check the log-forwarding DaemonSet, its service account, IAM, DNS and outbound path. Changing the EKS audit switch cannot restore missing container stdout.

#### From namespace overview to an actionable chart


**Start at Container Insights**

Insights → Container Insights → EKS. Choose cluster meridian, then namespace shop. Select the orders workload, a pod and its worker. Compare CPU and memory with requests. Check node pressure before increasing pod limits.

![Start at Container Insights](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/container-insights-metrics-console.webp)

*Screen 137 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/container-insights-metrics-console.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/container-insights-metrics-console.webp)*


**Group the evidence**

In Logs Insights select the application group. Use the aggregation below. Choose Visualization → Bar. Look for a workload dominating error volume. This measures log lines, not failed business transactions.

![Group the evidence](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/query1.webp)

*Screen 138 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/query1.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/query1.webp)*


```text
fields kubernetes.container_name, @message
| filter kubernetes.namespace_name = "shop"
| filter @message like /(?i)(error|timeout|exception)/
| stats count(*) as errorLines by kubernetes.container_name
| sort errorLines desc
| limit 10
```


**Locate Dashboards**

CloudWatch → Dashboards → Create dashboard. If Meridian-Ops already exists, open it instead. Use Add widget for your saved query and label the unit as error lines.

![Locate Dashboards](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/cw-dashboard.webp)

*Screen 139 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/cw-dashboard.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/cw-dashboard.webp)*


**Edit a widget**

Use a time series for errors over time, and a bar chart for the grouped query above. Select the period deliberately and set a descriptive title including the namespace. Save the widget, then save the dashboard.

![Edit a widget](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/dashboard-edit-metrics.webp)

*Screen 140 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/dashboard-edit-metrics.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/dashboard-edit-metrics.webp)*


**Compare panels**

Use one time range across panels. A high latest value can hide a declining trend. Pair a number panel with a recent time series. Confirm account and Region before sharing a dashboard link.

![Compare panels](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/dashboard-metrics.webp)

*Screen 141 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/dashboard-metrics.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/dashboard-metrics.webp)*

### B. Application traces

1. CloudWatch → Application Signals → Services → start discovery in Mumbai. Allow the service-linked role if required. Select EKS and the existing observability add-on. Check automatic instrumentation configuration and the add-on operator’s webhook. Use only one injection method per workload.
2. In a branch add the following inside the existing `ui:` and `orders:` blocks in gitops/shop/values.yaml. Preserve their siblings and place the same change in vendor.sh when regenerating. Do not annotate Go catalog with the Java agent.

```yaml
  podAnnotations:
    instrumentation.opentelemetry.io/inject-java: "true"
```

3. Render the chart, verify both pod-template annotations, merge and wait for new pods. Check `kubectl -n shop describe pod POD_NAME` for injected init container and instrumentation settings. If missing verify `kubectl get mutatingwebhookconfigurations` and `kubectl get instrumentation -A` where the CRD exists. The injected Java agent consumes memory. Compare pod RSS, startup time and readiness before and after.
4. Perform repeated synthetic checkouts. In Application Signals → Services choose the UI service → Operations → sort by fault rate or latency → open a trace → inspect the timeline. Check whether calls reach catalog/checkout and whether DB segments appear for orders. Cross-language trace continuity requires propagation through each intermediary. Uninstrumented services can split traces. Never infer full tracing from a single UI span. If absent check sampling, add-on settings, agent export errors, IAM and X-Ray Region.
5. Compare span start time with the log time window. Search a trace ID only if the service emits it. Otherwise correlate by pod and timestamp and report uncertainty. Use synthetic data since SQL, URLs and headers can contain identifiers. To undo injection revert the PR and verify pods roll back.

#### Reading a trace during a slow checkout


**Choose a service**

Application Signals → Services. Locate the instrumented UI by environment and cluster. Verify request volume after the rollout. A blank list calls for an instrumentation check before any performance conclusion.

![Choose a service](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/11/28/Figure5-3.png)

*Screen 142 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/11/28/Figure5-3.png) · [Source](https://aws.amazon.com/blogs/mt/four-apm-features-to-elevate-your-observability-experience/)*


**Narrow by operation**

Select an operation with enough recent requests. Compare latency, errors and faults against the preceding interval. Drill into the time when the symptom occurred.

![Narrow by operation](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2025/10/02/Investigate-1024x516.png)

*Screen 143 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2025/10/02/Investigate-1024x516.png) · [Source](https://aws.amazon.com/blogs/mt/amazon-cloudwatch-application-signals-new-enhancements-for-application-monitoring/)*


**Compare normal and slow traces**

Look at the distribution rather than the average. Choose one slow trace and one normal trace on the same route. Note sample times, status and downstream calls.

![Compare normal and slow traces](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2024/05/02/ServiceOperations_Latest.png)

*Screen 144 · [Full size](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2024/05/02/ServiceOperations_Latest.png) · [Source](https://aws.amazon.com/blogs/mt/monitoring-python-apps-using-amazon-cloudwatch-application-signals/)*


**Read the timeline**

Trace details → expand the service segments and spans. A long child on the critical path can explain parent latency. Do not add overlapping parallel spans or count the child’s full duration twice. The source example uses another application.

![Read the timeline](https://d2908q01vomqb2.cloudfront.net/8effee409c625e1a2d8f5033631840e6ce1dcb64/2024/11/28/dotnet-observability-cloudwatch-application-signals-figure6-distributed-trace-details.png)

*Screen 145 · [Full size](https://d2908q01vomqb2.cloudfront.net/8effee409c625e1a2d8f5033631840e6ce1dcb64/2024/11/28/dotnet-observability-cloudwatch-application-signals-figure6-distributed-trace-details.png) · [Source](https://aws.amazon.com/blogs/modernizing-with-aws/dotnet-observability-cloudwatch-application-signals/)*


**Worked example.** A 1,200 ms UI span contains a 950 ms checkout call. A 750 ms database span is nested inside checkout. Their durations are not additive. About 250 ms is outside the checkout call. Inspect database wait time and connection acquisition before changing UI CPU. If no checkout span exists, mark that boundary as unobserved.

### C. Prometheus, kube-state-metrics and Grafana

The Prometheus Operator converts ServiceMonitor and PrometheusRule objects into scrape and rule configuration. kube-state-metrics reports desired and observed Kubernetes object state. Kubelet exposes actual container usage. Metrics Server serves kubectl top and HPA separately.

**File** `operations/monitoring.yaml`

```yaml
grafana:
  enabled: true
  service: {type: ClusterIP}
  persistence:
    enabled: true
    storageClassName: meridian-gp3
    size: 5Gi
  admin:
    existingSecret: grafana-login
    userKey: admin-user
    passwordKey: admin-password
prometheus:
  prometheusSpec:
    retention: 7d
    retentionSize: 15GB
    scrapeInterval: 30s
    evaluationInterval: 30s
    resources:
      requests: {cpu: 500m, memory: 2Gi}
      limits: {memory: 4Gi}
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: meridian-gp3
          accessModes: [ReadWriteOnce]
          resources:
            requests: {storage: 25Gi}
kubeControllerManager: {enabled: false}
kubeScheduler: {enabled: false}
kubeEtcd: {enabled: false}
kubeProxy: {enabled: false}
```

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
# First installation only. Store the generated password securely.
openssl rand -hex 24 | tr -d '\n' | kubectl -n monitoring create secret generic grafana-login --from-literal=admin-user=admin --from-file=admin-password=/dev/stdin
M=prometheus-community/kube-prometheus-stack
helm show chart "$M" --version "$(ver "$M")"
helm upgrade --install mon "$M" --version "$(ver "$M")" -n monitoring -f operations/monitoring.yaml --wait --timeout 15m
kubectl -n monitoring get pods,pvc,svc
kubectl -n monitoring get prometheus -o yaml | grep -A5 -E '(serviceMonitorSelector|ruleSelector):'
kubectl -n monitoring get secret grafana-login -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl -n monitoring port-forward svc/mon-grafana 3000:80
```

In another configured terminal run `kubectl -n monitoring port-forward svc/mon-kube-prometheus-stack-prometheus 9090:9090`. If service names changed use the list above. Open localhost:9090 → Status → Targets. Verify kubelet and kube-state-metrics UP. Managed EKS does not expose direct etcd or scheduler scrape targets. Use EKS control-plane logs instead. Check PVCs Bound. In Grafana localhost:3000 → Connections → Data sources → Prometheus → Save & test. Explore → select Prometheus → run `up`. Do not expose either service publicly.

**Application scraping**. First port-forward UI and check `curl -i localhost:8080/actuator/prometheus`. Expect text exposition with metric names. If 404 or 401, check the selected release’s actuator exposure and use Application Signals until a supported endpoint exists. Do not expose management endpoints through the public edge. Add a WAF URI-path block for `/actuator` and `/metrics` before the viewer allow rule. Check `kubectl -n shop get svc ui --show-labels` and the Service port **name** http. If the endpoint responds correctly, apply this file.

**File** `operations/rules.yaml`

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: shop-ui, namespace: monitoring, labels: {release: mon}}
spec:
  namespaceSelector: {matchNames: [shop]}
  selector:
    matchLabels: {app.kubernetes.io/name: ui}
  endpoints:
    - {port: http, path: /actuator/prometheus, interval: 30s, scrapeTimeout: 10s}
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: {name: shop-health, namespace: monitoring, labels: {release: mon}}
spec:
  groups:
    - name: shop
      rules:
        - alert: MeridianUnavailable
          expr: kube_deployment_status_replicas_available{namespace="shop"} < 1
          for: 2m
          labels: {severity: critical}
          annotations:
            summary: "No available replicas for {{ $labels.deployment }}"
            description: "Inspect events, rollout, readiness and downstream dependencies."
        - alert: MeridianRestarts
          expr: sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace="shop"}[10m])) >= 3
          for: 2m
          labels: {severity: warning}
          annotations: {summary: "Repeated pod restarts in shop"}
```

```bash
kubectl apply -f operations/rules.yaml
kubectl -n monitoring get servicemonitor shop-ui
kubectl -n monitoring get prometheusrule shop-health
kubectl -n shop get endpointslice -l kubernetes.io/service-name=ui
```

Prometheus → Status → Targets → filter shop-ui. If absent check the release label on the monitor, Prometheus selector and namespace, then the Service selector and endpoint port name. If Down inspect the actual response and network access. Prometheus → Alerts → search Meridian. A rule goes from inactive through pending for its entire `for` interval before firing. Missing series do not necessarily fire a threshold. Add a separate telemetry freshness alert.

**Build the dashboard**. Grafana → Dashboards → New → New dashboard → Add visualization → Prometheus → Code. Set time range Last 1 hour, refresh 30s. Create the following panels. Use the exact labels from Explore if your collectors rename a field. Keep dashboards in Git via Export JSON with credentials removed.

| Panel | PromQL | Display |
|---|---|---|
| Available pods | `sum by (deployment) (kube_deployment_status_replicas_available{namespace="shop"})` | Stat, red below 1 |
| CPU per pod | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="shop",container!="",container!="POD"}[5m]))` | Time series, cores |
| Working set | `sum by (pod) (container_memory_working_set_bytes{namespace="shop",container!="",container!="POD"})` | Bytes IEC |
| Restarts | `sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace="shop"}[15m]))` | Bar gauge |
| Pending | `sum(kube_pod_status_phase{namespace="shop",phase="Pending"})` | Stat |
| JVM throughput | `sum(rate(http_server_requests_seconds_count{namespace="shop"}[5m]))` | Requests/sec if exported |
| JVM p95 | `histogram_quantile(0.95,sum by (le) (rate(http_server_requests_seconds_bucket{namespace="shop"}[5m])))` | Seconds, only with histogram buckets |
| HPA | `kube_horizontalpodautoscaler_status_current_replicas{namespace="shop"}` | Overlay desired replicas |

If histograms are absent use ALB TargetResponseTime p95. Averages cannot reconstruct percentiles. Do not use user IDs, raw URLs or request IDs as metric labels. During upgrades check the chart's CRD instructions separately, because Helm upgrade does not universally update CRDs.

#### Grafana screen practice


**Identify the login method**

This workshop example shows managed Grafana login. Meridian uses a private Helm service. Keep the port-forward open, visit localhost:3000 and use the lab admin secret. Do not create a managed workspace for this exercise.

![Identify the login method](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/grafana-login.webp)

*Screen 146 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/grafana-login.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/grafana-login.webp)*


**Start from Home**

Open the navigation panel. Choose Dashboards to inspect bundled Kubernetes dashboards first. Compare namespace, cluster and interval variables with the deployment you just created.

![Start from Home](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/dashboard.webp)

*Screen 147 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/dashboard.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/dashboard.webp)*


**Verify the data source**

Depending on Grafana version, use Connections → Data sources or the older Configuration menu. Select the provisioned Prometheus source. Use Save & test if editable, otherwise run `up` in Explore.

![Verify the data source](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/datasource.webp)

*Screen 148 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/datasource.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/datasource.webp)*


**Use code mode**

Enter the available-replicas expression from the table. Run query. Verify the result labels show all five deployments. Missing deployments are different from series whose numeric value is zero.

![Use code mode](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/promqlQuery.webp)

*Screen 149 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/promqlQuery.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/promqlQuery.webp)*


**Edit the display**

Open a panel menu → Edit. Choose a time series or stat panel for availability. Set threshold 1, red below the threshold, and a deployment legend. Save the dashboard and reload to check persistence.

![Edit the display](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/editPanel.webp)

*Screen 150 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/editPanel.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/editPanel.webp)*


**Interpret missing values**

N/A means the panel has no usable value. Check Explore, time range, Prometheus target health and selector labels. Do not replace missing values with zero until you know why they are missing.

![Interpret missing values](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/totalusage.webp)

*Screen 151 · [Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/totalusage.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/totalusage.webp)*

### D. Alarms and response

1. CloudWatch → Metrics → All metrics → ApplicationELB → Per AppELB metrics → select the exact load balancer. Add RequestCount and HTTPCode_Target_5XX_Count, statistic Sum, period 1 minute. Under Graphed metrics set IDs `req` and `err`. Add math `IF(req>=20,100*FILL(err,0)/req,0)`. Give it label Target5xxPercent. Graph it alone. Missing traffic must have a separate check.
2. Select expression → Create alarm → static greater than or equal 2 → Additional configuration → 3 out of 5 datapoints → missing data not breaching. Notification → In alarm → existing meridian-oncall. Add OK notification. Name `meridian-target-5xx`. This is a starting threshold, tune with traffic. Target errors exclude ALB-generated errors.
3. Create the following additional alarms using the same wizard. Use the exact load balancer and target group pair, database identifier or replication node. Alarm thresholds are training examples. Correlate with normal demand.

| Namespace and metric | Statistic and trigger | Initial response |
|---|---|---|
| AWS/ApplicationELB HealthyHostCount | Minimum < 1, 2 of 2 × 1m, missing breaching after rollout | Check ingress, targets, readiness |
| AWS/ApplicationELB HTTPCode_ELB_5XX_Count | Sum ≥ 5, 2 of 3 × 1m | Check ALB, protocol and backend resets |
| AWS/ApplicationELB TargetResponseTime | p95 > 1s, 3 of 5 × 1m | Traces, DB waits and CPU |
| AWS/RDS FreeStorageSpace | Minimum < 5 GiB in bytes, 2 × 5m | Check growth, logs and storage cap |
| AWS/RDS CPUUtilization | Average > 80%, 3 × 5m | Top SQL and connection count |
| AWS/ElastiCache Evictions | Sum > 0, 3 × 5m | Memory budget and expiry policy |
| AWS/DynamoDB ThrottledRequests | Sum > 0, 2 of 5 × 1m per operation | Key distribution and retries |
| AWS/Lambda Errors | Sum ≥ 1, 2 of 5 × 1m | Logs, KMS permissions, poison message |
| AWS/Events FailedInvocations | Sum ≥ 1, 1 × 5m | Rule target and queue policy |

4. CloudWatch → Dashboards → Create `Meridian-Ops`. Add row 1 traffic, error percent and p95. Row 2 healthy targets, DB connections and Redis memory. Row 3 SQS age, DLQ visible and Lambda errors. Row 4 alarm status widget and Logs Insights recent errors. In us-east-1 inspect CloudFront global metrics and WAF BlockedRequests. Avoid treating a blocked unauthorized visitor as an application outage.
5. For an end-to-end probe use a controlled runner with a stable approved egress IP. Schedule HTTPS GET once a minute, verify status and a known storefront marker, and send failures to a channel independent of the cluster. If using CloudWatch Synthetics → Create canary → heartbeat blueprint, place it in private subnets with NAT and a dedicated egress SG, allow the specific NAT EIPs in global WAF, set URL, 1-minute interval, encryption and short evidence retention. Inspect the generated role, create an alarm for SuccessPercent below 100 twice in 3 minutes. Verify a successful run before fault injection. Remove the extra WAF allowance and canary during cleanup.
6. Safe paging drill. In CloudWatch → Alarms create a temporary alarm on RequestCount Sum ≥ 1 in one minute with missing not breaching. Browse the site until ALARM. Verify email and timestamp, stop requests and pause probes long enough to observe OK, then delete the temporary alarm and resume probes. Verify SNS subscription state and alarm history if email fails.

#### Walk the alarm wizard with a safe test

**Perform once.** This sequence expands the temporary RequestCount drill in step 6 above. The example pictures use a different service metric. Select AWS/ApplicationELB and the actual load balancer. The condition is deliberately easy to trigger. Delete it after the exercise.


**Begin the alarm**

CloudWatch → Alarms → All alarms → Create alarm. Keep the working SNS subscription in Mumbai.

![Begin the alarm](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.1.png)

*Screen 152 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.1.png)*


**Select metric**

Choose Select metric → ApplicationELB → Per AppELB Metrics. If no metrics appear, first send one permitted request through the distribution and wait for publication.

![Select metric](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.2.png)

*Screen 153 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.2.png)*


**Filter the dimensions**

Search the ALB name. The LoadBalancer dimension looks like app/name/id. Select the row for your actual ALB. A row with target group and AZ has a different scope.

![Filter the dimensions](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.3.png)

*Screen 154 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.3.png)*


**Select one row**

Choose RequestCount and verify Graphed metrics shows only this selection. Avoid a graph that mixes multiple load balancers.

![Select one row](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.4.png)

*Screen 155 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.4.png)*


**Set statistic and period**

Statistic Sum, period 1 minute. A sum answers how many requests arrived in the minute. Average can represent a different question. Confirm the graph changes when you load the page.

![Set statistic and period](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.5.png)

*Screen 156 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.5.png)*


**Specify the threshold**

Choose Static, Greater than or equal, value 1. For this disposable test only, one request should breach the threshold.

![Specify the threshold](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.6.png)

*Screen 157 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.6.png)*


**Check period and missing data**

Verify the highlighted period first, then scroll below the chart and open Additional configuration. Use 1 out of 1 and treat missing as not breaching for the drill. For loss of healthy targets apply the separate section 9D threshold. Missing telemetry can otherwise conceal an outage.

![Check period and missing data](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.7.png)

*Screen 158 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.7.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.7.png)*


**Choose an action**

When In alarm → select existing SNS topic → meridian-oncall. Do not create a duplicate topic. Add a second notification for OK. Do not configure EC2 stop or scaling actions here.

![Choose an action](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.8.png)

*Screen 159 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.8.png)*


**Make the alarm recognizable**

Name it `meridian-drill-requestcount`. Description should identify this as a deliberate notification test with a named owner and removal time. Review and create.

![Make the alarm recognizable](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.11.png)

*Screen 160 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.11.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.11.png)*


**Read the alarm state**

Expect Insufficient data initially, then OK or ALARM. Send one approved browser request. Check History for the transition and the SNS action result. Record receipt time separately. Stop requests and allow the alarm to recover. Remove only this test alarm.

![Read the alarm state](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.14.png)

*Screen 161 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.14.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.14.png)*


**Add a permanent alarm to a dashboard**

Select the actual production-style target alarm, not the temporary drill. Choose Actions → Add to dashboard if available. Otherwise create an alarm status widget from Dashboards.

![Add a permanent alarm to a dashboard](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.1.png)

*Screen 162 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.1.png)*


**Select the dashboard**

Select Meridian-Ops. Choose a useful label such as ALB target errors. Confirm the widget is associated with the correct Region.

![Select the dashboard](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.3.png)

*Screen 163 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.3.png)*


**Check the operational view**

Save and reopen. A responder should see request rate, error percentage and healthy targets before opening individual logs. Put the runbook link and escalation owner in a small text widget.

![Check the operational view](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.5.png)

*Screen 164 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.5.png)*


**Worked alarm math.** For 200 requests and six target 5xx responses the expression returns 3%. That minute breaches 2%. A five-minute sequence of 3%, 0%, 2.5%, 0.5% and 2% breaches three times. With complete data the 3-of-5 alarm enters ALARM. Six requests and one error fall below the 20-request traffic gate. This is why the independent synthetic check matters.

### E. Decide whether to release

Use a rolling 30-day objective of 99.9% successful eligible requests for the exercise. Define eligible requests at the viewer boundary and exclude explicit policy denials. Document whether timeouts count. With 1,000,000 eligible requests, 1,000 failures exhaust the error budget. For a **time-based** 99.9% objective the equivalent is 43 minutes 12 seconds over 30 days. Those are different measurements. Treat ALB and JVM metrics as diagnostic subsets. A low-volume site needs probes too. Fast burn example: 1.44% error rate consumes budget at 14.4× the intended pace. Compare a one-hour window with a five-minute window before paging. Freeze routine releases when the agreed budget is exhausted and record an owner for recovery.


## 10 Recovery

### Release, break and repair

Run drills only on this isolated environment. Record start and end UTC timestamps, deployment commit, customer symptom, alarm arrival and who decided to roll back. Keep the initial working commit, image digests and a verified backup.

| Drill | Controlled change | Expected observation | Recovery test |
|---|---|---|---|
| Pod death | Delete one UI pod by exact name | Replacement schedules, another serves the page | Ready count returns and checkout succeeds |
| Git drift | Scale catalog to 3 manually | Argo sees 3 vs 2 and self-heals | Git remains 2 and live returns to 2 |
| Bad release | In a sandbox PR change UI readiness path in the vendored Deployment to a nonexistent path | New pods fail readiness, rollout stalls | Revert the merge, verify targets and synthetic order |
| DB failover | RDS → Actions → Reboot with failover during an approved drill | Connections reset, endpoint DNS changes | Verify reconnect, existing order and one new order |
| Queue failure | One invalid lab message | Retries, DLQ visible, alarm | Remove only test record and verify OK |
| Node pressure | Run the bounded workload below | HPA or ASG evidence depending on demand | Remove load and observe scale-down |

```bash
kubectl -n shop get pods -l app.kubernetes.io/name=ui -o wide
kubectl -n shop scale deploy/catalog --replicas=3
kubectl -n argocd get app shop -w
# Stop the watch with Ctrl+C. For capacity testing, review the cost limit first.
kubectl -n shop create deployment capacity-check --image=registry.k8s.io/pause:3.10 --replicas=1
kubectl -n shop set resources deployment/capacity-check --requests=cpu=1500m,memory=256Mi
kubectl -n shop scale deployment/capacity-check --replicas=7
kubectl -n shop get pods -o wide
kubectl -n kube-system logs -l app.kubernetes.io/instance=autoscaler --tail=50
kubectl get nodes
# After recording Pending -> scale-out -> Running
kubectl -n shop delete deployment capacity-check
```

This requests CPU reservations without generating checkout traffic. For a separate HPA check watch `kubectl -n shop get hpa ui -w` while generating a few minutes of bounded UI requests from an internal client. Use `kubectl -n shop run smoke --image=busybox:1.37 --restart=Never --command -- sh -c 'for i in $(seq 1 120); do wget -qO /dev/null http://ui/; sleep 1; done'`. Low traffic may never cross 65%. Document the observed utilization rather than forcing a large spike. Delete smoke afterwards.

**Rollback procedure**. Pause promotions, open the last successful PR, verify its digest remains in ECR, and use GitHub’s Revert button to create a new PR. For a merge commit use `git revert -m 1 MERGE_SHA` on a new branch. For a squash commit omit -m. Verify rendered values, merge, then watch Argo history, pods, healthy targets and checkout. Avoid a lasting manual kubectl rollout undo because self-heal reapplies main. A rollback cannot reverse destructive database changes. Use expand-and-contract schema changes with backwards-compatible clients. For emergency manual changes first control automated sync under the incident procedure, record the diff, commit it or revert it and re-enable reconciliation.

### Restore both persistent stores

**Proposed exercise targets**. Restore orders within 60 minutes with at most 15 minutes of loss for an incident covered by RDS point-in-time recovery. Recover carts within 60 minutes using DynamoDB PITR. These are objectives until measured. A daily vault backup alone cannot meet a 15-minute RPO. The same-Region stack does not cover complete Region loss.

1. Create synthetic orders A and B at recorded times. Capture primary keys and counts. Check RDS → Automated backups → Latest restorable time. Pick a point between A and B inside the actual restore window. Start a timer. RDS → Databases → meridian-orders → Actions → Restore to point in time. Choose custom UTC time, new identifier `meridian-orders-recovery`, original VPC, isolated DB subnet group, no public access, encrypted storage and a new recovery SG permitting only the authorized tunnel on 5432. Never overwrite the primary.
2. Restore credentials can differ after rotation. Obtain the restored instance’s admin credential through its own credential management settings or reset it on the recovery copy. Add the temporary tunnel egress rule scoped to the recovery SG. Repeat section 5 port forwarding using the restored endpoint and a different local port. Connect read-only, check tables, confirm A present and B absent, count rows and inspect a sample. Record actual elapsed time including access setup. Do not direct customer traffic at an unverified restore.
3. For a separate vault drill open AWS Backup → Vaults → meridian-daily → Completed recovery point → Restore. Choose new identifier, approved restore role, original network and private SG. Verify Restore jobs → Completed and perform the same SQL checks. Missing iam:PassRole, KMS access or a disabled service opt-in must be fixed through the designated owner. AWS Backup can restore data without recreating every parameter, alarm or secret.
4. DynamoDB → meridian-cart → Backups → Restore to point in time → new table `meridian-cart-recovery`. Select a UTC point with a known cart. Verify key type, GSI, item totals and a known customer key in Explore items. Recheck PITR, TTL, tags, alarms and access policies. The live Pod Identity role intentionally cannot access this new ARN. Restore does not automatically switch the service.
5. For actual cutover freeze writes, reconcile records after the chosen point, approve the new endpoints, secret and table IAM resources through Terraform and Git, deploy one controlled release, validate then resume writes. Keep old resources until the rollback window expires. During the lab leave live endpoints untouched. Delete isolated restore copies, recovery SG, temporary rules and extra snapshots when evidence is no longer needed.

#### Verify a restore before declaring success


**Select the recovery source**

Start at the AWS Backup dashboard. Choose Protected resources. Match the resource ARN and backup timestamp. A list entry proves protection history, not successful recovery.

![Select the recovery source](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/1.png)

*Screen 165 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/1.png)*


**Read the recovery details**

Open the completed backup job and follow its recovery point ARN to the vault. Record its ARN, timestamp, encryption and status. Verify source Region and account before choosing Restore. Keep the actual rules in section 10 for RDS and DynamoDB even if the example uses another resource.

![Read the recovery details](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/4.png)

*Screen 166 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/4.png)*


**Track the restore job**

AWS Backup → Jobs → Restore jobs. Record the new identifier, job ID, elapsed time and result. Do not reuse the original DB identifier. A completed infrastructure job still needs a data-level test.

![Track the restore job](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/7.png)

*Screen 167 · [Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/7.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/7.png)*


| Recovery worksheet | Example entry for a training drill |
|---|---|
| Incident time | 10:20 UTC |
| Latest verified order in restored copy | 10:12 UTC |
| Validated service ready | 11:04 UTC |
| Observed recovery time | 44 minutes including verification |
| Observed data gap | 8 minutes if the expected writes continued up to the incident |
| Decision | Meets the 60-minute and 15-minute exercise objectives for this run only |

For a real test record the last committed transaction known to exist before failure. A quiet period with no writes cannot establish an eight-minute loss. Preserve test evidence outside the environment being dismantled.

### Optional Aurora comparison

Keep the reference configuration on RDS unless deliberately running this separate billable comparison. Aurora PostgreSQL is an alternative orders backend, not a second writer. For an empty test dataset proceed as follows.

1. RDS → Create database → Standard create → Aurora (PostgreSQL Compatible) → supported PostgreSQL-compatible 16.x version. Choose provisioned instances supported in Mumbai, one writer plus reader in another AZ. Set cluster ID `meridian-aurora-trial`, admin `dbowner`, master managed in Secrets Manager, initial database `orders`, encrypted storage, retention 7 days and no public access.
2. Select the same VPC, DB subnet group and meridian-data SG. Verify cluster endpoints and use the **writer cluster endpoint** for migrations. Create a new trial secret and trial IAM permission for an isolated test workload. Never overwrite the live orders secret. Repeat the section 5 tunnel against the writer with a separate secret and user. For the comparison run `SELECT pg_is_in_recovery();` on both endpoints. Expect false on the writer and true on a reader after it is available.
3. RDS → cluster → Actions → Failover. Measure client interruption and writer endpoint recovery. Compare result with RDS Multi-AZ. Delete trial instances and cluster with appropriate final snapshot handling. Remove the trial secret and temporary permissions. Migrating real orders would additionally require data transfer, consistency checks and a planned write cutover.

### Production handover checklist

- [ ] Account owner, break-glass process, identity review and audit archive verified.
- [ ] Restore evidence shows timestamps, actual RPO/RTO and a named owner for missed targets.
- [ ] Every chart version and upstream image digest reviewed. Restrict supply-chain dependencies, sign artifacts and verify admission before broader use.
- [ ] Make the demo stateless where required. Replace sample session assumptions, authenticate cache clients, scope pod network access, use verified database TLS and split migration privileges.
- [ ] Implement namespace access boundaries, resource quotas, Pod Security Admission after compatibility testing, egress review, image admission, private controller access and tested backups of configuration.
- [ ] Move manual edge, operations and observability settings into reviewed infrastructure modules before cloning environments. Import existing resources once. Do not let two tools own the same resource.
- [ ] Separate staging and production accounts. Promote tested digests through protected PRs. Use separate state, secrets and approvals. Test a Kubernetes upgrade in staging, check deprecated APIs and EKS upgrade insights, then upgrade one minor at a time, add-ons, autoscaler, node AMI and clients. Review PDBs before draining.
- [ ] For Region failure add approved cross-Region backups, KMS keys, replicated ECR artifacts, recovery infrastructure and tested DNS failover. One multi-AZ cluster is a regional design.

### Teardown in dependency order

**Pause for V4.** Finish the selected extensions and chapter 30 first. Remove optional resources through their own procedures before starting this section.

**Stop before this section if the environment must be retained.** Deletion can destroy data and evidence. Check the account ID and backup obligations. Keep SSM connectivity, EKS controllers and Terraform state until their dependent resources are gone.

1. Stop traffic and promotions. Remove probe schedules, canaries and the viewer DNS records. Disable CloudFront and wait for deployment before deleting it. Detach regional WAF association while the ALB exists. Remove only lab ACLs, IP sets and origin record. Delete viewer ACM after CloudFront releases it. Leave origin validation and regional certificate for Terraform.
2. Delete the Argo Application **with Argo running**. Its finalizer prunes the shop. Verify ALB and target groups disappear in EC2 before removing the controller. If deletion hangs inspect controller logs and AWS dependencies. Never strip finalizers to hide a live load balancer.

```bash
kubectl -n argocd delete application shop --timeout=10m
kubectl -n shop get ingress,pods,pvc
kubectl -n argocd delete appproject meridian
helm uninstall mon -n monitoring
kubectl -n monitoring get pvc
kubectl get pv
```

**Stop here.** Record PV volume handles now. For each disposable claim with approved deletion, use `kubectl -n monitoring delete pvc EXACT_CLAIM_NAME`. Confirm the EBS volumes disappear. Retained volumes and snapshots must be inventoried separately. Verify the ALB and its controller-owned groups disappeared before removing the controller. Keep the EKS-managed CSI add-on until all disks are accounted for.

```bash
bash scripts/guard.sh cluster
helm uninstall argocd -n argocd
helm uninstall autoscaler -n kube-system
helm uninstall ascp -n kube-system
helm uninstall csi -n kube-system
helm uninstall aws-load-balancer-controller -n kube-system
```

3. Delete API Gateway REST API and dedicated execution role. Disable Lambda event source mapping and wait for it to stop, then delete mapping, function and dedicated execution role. Remove lab-only access log groups, manual alarms and dashboards. Revoke the read-only GitHub deploy key and disable release workflows. Stop SSM sessions after all cluster checks.
4. Check Backup vault recovery points and legal retention. A nonempty vault blocks destruction. Preserve required points and defer vault deletion if necessary. For disposable lab copies use Backup → vault → recovery points → select lab only → Delete. Never bypass Vault Lock. In S3 → events bucket → Empty, confirm all object versions and delete markers after approved retention. Leave the state bucket alone. Check ECR for images needed elsewhere before enabling force deletion.
5. Ensure the final snapshot identifier `meridian-final-ACCOUNT_ID` is free. A prior snapshot with that name requires a new suffix in infra/modules/data/main.tf. Review the temporary change to disable protection, then perform a separate destroy plan. Check for residual security group references from restores, canaries and tunnel rules.

```bash
aws sts get-caller-identity
terraform -chdir=infra plan -var=destroy_ok=true -out=unlock.tfplan
terraform -chdir=infra show unlock.tfplan
```

**First approval.** Only protection flags on the DB, table and ECR repositories should change. Do not approve unrelated edits. If the unlock plan is empty because protection was already disabled, verify those settings and continue to the destroy preview.

```bash
bash scripts/approve.sh unlock
```

**Destruction preview.** Confirm the actual protection flags before planning deletion. If an update is still pending, wait. Stop if either flag is true or the API check fails.

```bash
set -euo pipefail
bash scripts/guard.sh
aws rds describe-db-instances --db-instance-identifier meridian-orders | jq -e '.DBInstances[0].DeletionProtection==false'
aws dynamodb describe-table --table-name meridian-cart | jq -e '.Table.DeletionProtectionEnabled==false'
terraform -chdir=infra plan -destroy -var=destroy_ok=true -out=remove.tfplan
terraform -chdir=infra show remove.tfplan
```

**Final irreversible decision.** Check that every displayed address belongs to this sandbox. Verify that backups required for retention are safe and the event bucket has no outstanding versions. Do not continue with an unfamiliar VPC, zone or IAM resource.

```bash
bash scripts/approve.sh destroy
terraform -chdir=infra state list
```

6. Check EC2 instances, EBS, NAT gateways, unattached EIPs, ALBs, RDS snapshots, ElastiCache, EKS, backup vaults, WAF, CloudFront, CloudWatch log groups, Secrets Manager pending deletion and KMS scheduled deletion. A retained final snapshot still costs money. Retain state versions per policy and delete the bootstrap bucket only after empty state is verified and retention approved. Remove lab DNS zone and parent delegation only if exclusively created for this lab. Delete local kubeconfig and sensitive plan files. Check Cost Explorer by service and linked account after billing data catches up.
7. Control Tower and organization resources remain. Removing the workload stack does not close the account. Use the governance owner’s account retirement process. Do not delete organization service roles, central log buckets, StackSets or the landing zone as workload cleanup.

### If cleanup is interrupted

| First failure | Inspect | Recovery |
|---|---|---|
| Stack was only partly created | Run state list and compare with the member console. | Do not create missing resources just to satisfy full-stack cleanup checks. Inventory what exists and check protection only on surviving resources. Review a destroy plan for this state. If surviving protected resources cannot be unlocked without new creation, stop for a targeted review with the account owner. |
| Kubernetes deletion hangs | Check application finalizers, ingress events and controller logs. | Restore controller access first. Wait for the external load balancer to disappear. Do not bypass finalizers. |
| Vault or bucket is nonempty | Review protected copies, legal retention, object versions and delete markers. | Preserve obligated data. Track remaining cost and schedule authorized removal later. |
| VPC dependency violation | Filter EC2 network interfaces by VPC and inspect owner and description. | Remove the owning service attachment, wait for its interface to disappear and replan. Never delete unrelated shared interfaces. |
| Final snapshot already exists | Compare name, Region, owner and creation date. | Preserve the old copy. Use a unique approved identifier and review its change before another deletion. |
| Terraform apply stopped | Check lock owner, current AWS operations and backend key. | Do not rerun a previously saved plan. Reauthenticate, inspect state and produce a fresh plan. |
| You cancel after unlocking | Check the protection settings and remove stale local plans. | Plan again with the normal defaults. Restore protection before leaving resources unattended. |

**Evidence to retain.** Record account, Region, date, release SHA, image digests, checkout evidence without personal information, alarm and recovery timestamps, restore record counts, teardown status and every retained cost item with its owner. Do not mark the exercise complete solely because Terraform reports empty state.

### Console references and image credits

The numbered source links lead to individual files or publishing articles. Most illustrations come from [Amazon EKS Workshop](https://github.com/aws-samples/eks-workshop-v2), [AWS First Cloud Journey](https://github.com/AWS-First-Cloud-Journey) and AWS technical blogs. Additional published examples are attributed beneath their respective screens. The original authors retain their rights. The architecture diagrams describe the Meridian implementation.

For a changed console, check the current service guide before making a change.

- [Control Tower review and launch](https://docs.aws.amazon.com/controltower/latest/userguide/review-and-set-up.html) · [Account provisioning methods](https://docs.aws.amazon.com/controltower/latest/userguide/methods-of-provisioning.html)
- [Pod Identity console walkthrough](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html) · [AWS illustrated Pod Identity introduction](https://aws.amazon.com/blogs/aws/amazon-eks-pod-identity-simplifies-iam-permissions-for-applications-on-amazon-eks-clusters/)
- [Distribution setup](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating-console.html) · [Restoring RDS through AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-rds.html)

### Reference desk

- [Control Tower setup](https://docs.aws.amazon.com/controltower/latest/userguide/step-two.html) · [Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html) · [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [Terraform S3 locking](https://developer.hashicorp.com/terraform/language/backend/s3) · [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs) · [SSM remote port forwarding](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
- [Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) · [Trust and tags](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html) · [Add-on permissions](https://docs.aws.amazon.com/eks/latest/userguide/workloads-add-ons-available-eks.html) · [EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- [AWS provider for Secrets Store CSI](https://github.com/aws/secrets-store-csi-driver-provider-aws) · [Secret synchronization](https://secrets-store-csi-driver.sigs.k8s.io/topics/sync-as-kubernetes-secret) · [ALB installation](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html) · [Autoscaling](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html)
- [Source charts](https://github.com/aws-containers/retail-store-sample-app/tree/v1.6.3/src) · [GitHub OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [Argo automation](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) · [CloudFront origin restrictions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [CloudWatch on EKS](https://docs.aws.amazon.com/eks/latest/userguide/cloudwatch.html) · [Prometheus stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) · [AWS Backup events](https://docs.aws.amazon.com/aws-backup/latest/devguide/eventbridge.html) · [RDS recovery](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)

## 11 Account boundaries

```mermaid
flowchart TD
  N0["Management payer"]
  N1["Security OU"]
  N2["Audit and Log Archive"]
  N3["Infrastructure OU"]
  N4["Network and Shared Services"]
  N5["Nonproduction OU"]
  N6["Dev and Stage"]
  N7["Production OU"]
  N8["Prod and Recovery"]
  N0 --> N1
  N1 --> N2
  N0 --> N3
  N3 --> N4
  N0 --> N5
  N5 --> N6
  N0 --> N7
  N7 --> N8
```


**Decide before chapter 1.** This path requires an organization administrator. For a personal sandbox keep only the existing Control Tower foundation and one workload member. Audit and Log Archive are shared foundation accounts. Never deploy the shop there. An organizational unit (OU) groups accounts for policy. Moving an account changes which controls apply to it.

1. Sign in to the management account with an authorized Identity Center session. Select the Control Tower home Region. Open **Organization → Create organizational unit**. Under Root create Infrastructure, Nonproduction and Production. Verify the status of each OU is registered. If created from Organizations, register in Control Tower after reviewing the baseline changes. Leave the existing Security OU intact.
2. Open **Account Factory → Enroll account** or **Organization → Create account**. Use one unused monitored email per account. Enter Network and Shared Services under Infrastructure, Dev and Stage under Nonproduction, Prod and Recovery under Production. Follow the chapter 1 identity option. Provision one first, wait for success, open its details and compare the 12 digits with Organizations. Record the home Region, account ID and owner. Check quotas before repeating. Failed enrollment can leave an existing account. Search by email before retrying.
3. In IAM Identity Center → Groups create PlatformReaders and a separate named deployer group per member. Add a test operator only to PlatformReaders. Permission sets → Create permission set → predefined → ReadOnlyAccess for the isolated demonstration. Limit the session to one hour. For enterprise use a scoped custom set. This broad demonstration policy can expose business data. AWS accounts → Dev → Assign users or groups → Groups → PlatformReaders → select that set → Submit. Test in a fresh portal session. Confirm Dev appears and Prod does not. Record the permanent IAM role ARN under IAM → Roles, including its path. Never use an STS session ARN for an EKS access entry.

**Screen 168** • Compare the selected account with the full OU path before assigning anyone.

![Compare the selected account with the full OU path before assigning anyone.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image05.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image05.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image05.png)


**Screen 169** • Confirm the reader group was created in the intended identity directory.

![Confirm the reader group was created in the intended identity directory.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image08.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image08.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image08.png)


**Screen 170** • Review the session duration and attached permissions before submitting.

![Review the session duration and attached permissions before submitting.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image17.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image17.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image17.png)


**Screen 171** • Confirm creation of the permission set. Assignment is a separate operation.

![Confirm creation of the permission set. Assignment is a separate operation.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image18.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image18.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image18.png)


**Screen 172** • Find the reader set in the list and verify its exact name.

![Find the reader set in the list and verify its exact name.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image211.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image211.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image211.png)


**Screen 173** • Select the group rather than an individual temporary tester.

![Select the group rather than an individual temporary tester.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image27.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image27.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image27.png)


**Screen 174** • Select only the intended permission set for Dev.

![Select only the intended permission set for Dev.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image28.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image28.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image28.png)


**Screen 175** • Compare the member ID, group and permission set in the review page.

![Compare the member ID, group and permission set in the review page.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image29.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image29.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image29.png)


**Screen 176** • Wait for the assignment to finish before opening a new portal session.

![Wait for the assignment to finish before opening a new portal session.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image30.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image30.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image30.png)


**Screen 177** • Check the resulting assignment against the account access matrix.

![Check the resulting assignment against the account access matrix.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image26.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000012-AWSSSO/master/static/images/0001/image26.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000012-AWSSSO/blob/master/static/images/0001/image26.png)


4. Organizations → Policies → Service control policies. Review existing inherited policies. If authorized, enable the policy type, preserve FullAWSAccess, create `MeridianTrailProtection` using the policy below and attach **only to Dev** first. Inspect the Targets tab. An SCP limits permissions. It grants none. Use CloudTrail → Trails to confirm continued recording. Do not try to stop an actual trail as a test. Check the effective policy chain and run a routine non-destructive deployment in Dev. If blocked, capture the denied action and caller, remove only this new attachment from Dev and review the conflict. Do not detach Control Tower controls.
**File** `enterprise/scp.json`

```json
{
  "Version":"2012-10-17",
  "Statement":[{
    "Sid":"ProtectTrailRecording",
    "Effect":"Deny",
    "Action":["cloudtrail:StopLogging","cloudtrail:DeleteTrail"],
    "Resource":"*"
  }]
}
```

### Crossing an account boundary

For human Terraform administration, create a source role in Shared Services via your identity team. In Dev → IAM → Roles → Create role → Custom trust policy, trust that role's full ARN for `sts:AssumeRole`. Use an organization ID condition as an extra check. Grant the source role `sts:AssumeRole` on only the destination role. Start with `ReadOnlyAccess` in the isolated lab for discovery. Add scoped state prefix access including lock creation and deletion and reviewed provisioning permissions before any apply. Restrict PassRole to the service roles and constrain role creation with your organization's permissions boundary. Bootstrap these rights separately from the workload. Never assign the release publisher this role.

```ini
[profile dev-execution]
role_arn = arn:aws:iam::DEV_ID:role/MeridianExecution
source_profile = shared-services
region = ap-south-1
role_session_name = meridian-review
```

Put that stanza in your local AWS config after substituting the ID. Sign in to the source profile, then run `aws sts get-caller-identity --profile dev-execution`. Expect the Dev account and assumed MeridianExecution role. Use `AWS_PROFILE=dev-execution` for that clone. Choose the designated EKS administrator separately. Short chained sessions can expire during long plans. Reauthenticate and inspect state before resuming. See [policy evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html).

## 12 Network hub and routes

```mermaid
flowchart LR
  N0["Dev workers"]
  N1["Dev attachment"]
  N2["Spoke route table"]
  N3["Shared attachment"]
  N4["Private tools"]
  N5["Hub table"]
  N6["Stage attachment"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N1
  N6 --> N2
```


**Goal** • Reach a private shared service from Dev while denying direct Dev-to-Stage connectivity. Keep existing local NAT egress and isolated database subnets. The optional Transit Gateway (TGW) costs money for attachments and processing. Use distinct CIDRs. Reserve 10.70.0.0/16 for Shared Services. Check for collision with office VPN and Kubernetes service ranges.

1. In Shared Services → VPC → Create VPC → VPC only, set the reserved block and enable DNS support. Create two private subnets, 10.70.1.0/24 and 10.70.2.0/24 in distinct supported AZs. Give each its own route table and explicit association. Map AZ **IDs** across accounts. Letter names can differ.
2. Network account → VPC → Transit gateways → Create. Give it a distinct ASN, enable DNS support, disable automatic acceptance of shared attachments, default association and default propagation. Wait for Available. Create two TGW route tables, `spokes` and `hub`. In RAM → Create resource share → Transit Gateways choose its ID, allow only named organization accounts, exclude external principals and review. Organization sharing must be enabled by the appropriate administrator.
3. In each participating member open VPC → Transit gateway attachments → Create. Select the shared gateway, VPC attachment and local VPC. Select one subnet per participating AZ. For a production design reserve small dedicated attachment subnets. In this lab select the existing work subnets and the two shared subnets respectively. Accept each pending request in Network after matching VPC owner and ID.
4. Associate Dev and Stage attachments with spokes. Associate Shared Services with hub. In spokes add a static 10.70.0.0/16 route to Shared Services. In hub add 10.61.0.0/16 to Dev and 10.62.0.0/16 to Stage. Do not propagate spokes into each other. Open **Search routes** for a Stage IP in spokes. Expect no matching route.
5. In Shared Services subnet route tables add both spoke CIDRs targeting TGW. In Terraform-managed work tables add the following nested block **inside** `aws_route_table.work`. Add a required string variable `tgw_id` in both root and network module, pass `tgw_id = var.tgw_id` in the module call, and set it in a private auto variables file. This customized path needs matching test variables and workflow input changes. Use local approved plans until then. Mixing inline routes with standalone route resources in the same table causes conflicting ownership.

```hcl
route {
  cidr_block         = "10.70.0.0/16"
  transit_gateway_id = var.tgw_id
}
```

6. Choose a controlled private HTTPS endpoint in Shared Services. Permit TCP 443 only from Dev work CIDRs on the destination security group. From a Dev SSM shell run `curl --connect-timeout 5 --resolve tools.internal:443:10.70.1.20 https://tools.internal/health` using the real host, trusted CA and IP. A TLS error proves different progress from a TCP timeout. Check forward route, return route, security groups and stateless NACL ephemeral ports in that order. Repeat from Stage with no SG grant. Expect failure. Remove the temporary allow and confirm denial.
7. For private DNS open Route 53 → Hosted zones → Create hosted zone → Private → associate Shared VPC. Create the tools A record. For a spoke use cross-account VPC association authorization in the zone account then associate from the VPC account. Delete the unused authorization afterward. Verify with `getent hosts tools.internal` in the spoke. TGW reachability alone does not associate a private hosted zone.

### Inspect without duplicating Terraform resources

These reference forms show where to read or compare values. Cancel any create wizard for resources already owned by the network module. Trace one subnet from its ID to its associated table and every destination. Repeat for an isolated data subnet. Its effective table must lack an internet default route.

**Screen 178** • Find VPC and verify Mumbai in the Region selector.

![Find VPC and verify Mumbai in the Region selector.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-1.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-1.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-1.png)


**Screen 179** • Inspect the Name and Project tags before choosing a VPC.

![Inspect the Name and Project tags before choosing a VPC.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/1-Create-VPC/VPC-4.png)


**Screen 180** • Locate the add-subnet control for a new shared network only.

![Locate the add-subnet control for a new shared network only.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-5.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-5.png)


**Screen 181** • Compare the selected AZ and CIDR with your allocation register.

![Compare the selected AZ and CIDR with your allocation register.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-6.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-6.png)


**Screen 182** • Copy the resulting subnet ID and check its VPC owner.

![Copy the resulting subnet ID and check its VPC owner.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/2-Create-Subnet/Subnet-4.png)


**Screen 183** • Identify the gateway name field. Terraform already creates the workload gateway.

![Identify the gateway name field. Terraform already creates the workload gateway.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-2.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-2.png)


**Screen 184** • A detached gateway cannot supply the public subnet default path.

![A detached gateway cannot supply the public subnet default path.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-3.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-3.png)


**Screen 185** • Compare VPC IDs before any attachment. Cancel the wizard for managed resources.

![Compare VPC IDs before any attachment. Cancel the wizard for managed resources.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/3-Internet-Gateway/IG-4.png)


**Screen 186** • Check the VPC selected for a new shared route table.

![Check the VPC selected for a new shared route table.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-2.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-2.png)


**Screen 187** • Inspect effective routes before editing associations.

![Inspect effective routes before editing associations.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-4.png)


**Screen 188** • Confirm a public default targets the internet gateway.

![Confirm a public default targets the internet gateway.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-8.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/3-Preparation-steps-update/4-Route-Table/RTB-8.png)


**Screen 189** • Compare NAT naming with the location of its public subnet.

![Compare NAT naming with the location of its public subnet.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-6.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-6.png)


**Screen 190** • Confirm Available and record the NAT ID and AZ.

![Confirm Available and record the NAT ID and AZ.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-3.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-3.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-3.png)


**Screen 191** • The private internet route selects NAT. The narrower shared route selects TGW.

![The private internet route selects NAT. The narrower shared route selects TGW.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img10.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img10.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img10.png)


**Screen 192** • Compare explicit subnet associations with the actual work subnet IDs.

![Compare explicit subnet associations with the actual work subnet IDs.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img11.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img11.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img11.png)


**Screen 193** • Verify the final route status is active and check for a blackhole.

![Verify the final route status is active and check for a blackhole.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img13.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img13.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000003-WorkingwithVPC/blob/master/static/images/4-CreateEc2Server-update/3-Create-NAT-Gateway/Nat-img13.png)



**Undo** • Remove spoke and hub VPC routes first, private DNS associations and temporary service access next, then TGW routes, associations and attachments. Remove the share, empty route tables and dedicated gateway. Verify no fee-bearing attachment remains. [Transit Gateway routing](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html).

## 13 Terraform profiles and recovery

```mermaid
flowchart TD
  N0["Reviewed Git revision"]
  N1["Root module"]
  N2["Network"]
  N3["Data"]
  N4["Registry"]
  N5["Events"]
  N6["Origin"]
  N7["Private EKS"]
  N8["Account state bucket"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N1 --> N4
  N1 --> N5
  N2 --> N6
  N1 --> N7
  N1 --> N8
```


Choose one profile in a **new** clone after chapter 2 extraction and before chapter 3 planning. Use a unique workload account and state bucket per clone. The object key is identical within separate buckets. The lab default without an override remains standard. All stages keep the same cluster name so the guard must check the account and endpoint every time. Use a different delegated zone for each, for example dev.example.org and stage.example.org under a domain you own.

| File | Account | CIDR | Expected plan |
|---|---|---|---|
| lab.json | Temporary lab | 10.60.0.0/16 | 6 subnets, 1 NAT, 2 initial workers |
| dev.json | Development | 10.61.0.0/16 | Learning capacity |
| stage.json | Staging | 10.62.0.0/16 | 9 subnets, 3 NAT, 3 initial workers |
| prod.json | Production simulation | 10.63.0.0/16 | Standard, separate approval |

```bash
# Choose exactly one. The example selects the reduced lab.
test ! -e infra/profile.auto.tfvars.json && cp profiles/lab.json infra/profile.auto.tfvars.json
cat infra/profile.auto.tfvars.json
git check-ignore infra/profile.auto.tfvars.json
```

Learning uses two m6i.large workers initially, a single-AZ PostgreSQL db.t4g.small instance and one TLS cache node. Loss of AZ a can take out both zones' NAT path. Keep Redis because checkout depends on it. Skip HA monitoring, AZ disruption and heavy optional controllers. Check `kubectl describe nodes` for allocated requests before each install. Two nodes can require scaling to fit. Standard uses m6i.xlarge workers, Multi-AZ db.t4g.medium and two cache nodes. Reprice each account. Never switch an existing environment by overwriting the profile. The CIDR change can replace an entire VPC.

**File** `profiles/lab.json`

```json
{
  "stage": "lab",
  "profile": "learning",
  "cidr": "10.60.0.0/16"
}
```
**File** `profiles/dev.json`

```json
{
  "stage": "dev",
  "profile": "learning",
  "cidr": "10.61.0.0/16"
}
```
**File** `profiles/stage.json`

```json
{
  "stage": "stage",
  "profile": "standard",
  "cidr": "10.62.0.0/16"
}
```
**File** `profiles/prod.json`

```json
{
  "stage": "prod",
  "profile": "standard",
  "cidr": "10.63.0.0/16"
}
```

### Rehearse changes without spending

Install the exact Terraform version used by CI. Run in an extracted clone. The mocked tests still need the AWS provider schema. Successful tests assert the number of egress paths and subnets, not reachability.

```bash
terraform -chdir=infra/modules/network init -backend=false
terraform -chdir=infra/modules/network test
terraform -chdir=infra fmt -recursive -check
```

**File** `infra/modules/network/tests/layout.tftest.hcl`

```hcl
mock_provider "aws" {}
variables {
  name  = "check"
  cidr  = "10.60.0.0/16"
  az    = ["ap-south-1a", "ap-south-1b"]
  small = true
}
run "learning" {
  command = plan
  assert {
    condition     = output.nat_count == 1 && length(output.work) == 2 && length(output.data) == 2
    error_message = "Learning needs one NAT and two complete subnet tiers across two zones."
  }
}
run "standard" {
  command = plan
  variables {
    small = false
    az    = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  }
  assert {
    condition     = output.nat_count == 3 && length(output.routes) == 3 && length(output.edge) == 3
    error_message = "A standard network needs three complete egress paths."
  }
}
```

Keep modules in the same repository for atomic reviews. Tag the tested commit, protect the tag and record its SHA. If publishing separately replace the relative source with a Git source pinned to the full commit and initialize again. The lock file pins providers. Record module revisions separately.

**Drift exercise** • In Dev schedule a read-only `terraform -chdir=infra plan -detailed-exitcode` from the correct backend. Exit 0 means no proposed changes, 1 means an error and 2 requires review. Use a separate `plan -refresh-only` to see remote changes. Match CloudTrail actor and UTC time. Decide whether to codify an approved change in Git or restore desired settings through a normal plan. A refresh-only apply updates state and cannot repair an incorrectly opened port.

**Import exercise** • Only for a known, untracked Dev repository with no other state owner. Check `terraform -chdir=infra state list` first. Add this temporary file under infra, plan and demand exactly one import with no deletion or replacement. Do not run it on an already tracked registry. After approved apply remove the import block and expect an empty plan.

```hcl
import {
  to = module.registry.aws_ecr_repository.app["ui"]
  id = "meridian/ui"
}
```

**Recover state** • Freeze every writer including Actions. Capture backend bucket, key, last run, Terraform version, state lineage and serial in a private incident record. In S3 → bucket → Show versions find the last known good object and current object. Preserve both encrypted. Inspect the older version in an offline restricted location with `jq '{lineage,serial,terraform_version}'`. A different lineage is a stop. Compare real resource IDs to older state, especially resources created since that version. Have a second operator approve copying the verified object version over the same key as a new version. Reinitialize in a clean clone, inspect a refresh-only plan, import missing objects and review a normal plan. Resume only after every proposed replacement has an explanation. Do not use force-push or remove a live lock. Roll back infrastructure by reverting the Git change and reviewing the new plan. Recover lost data through chapter 26.

## 14 Review and apply automation

```mermaid
flowchart TD
  N0["Protected main"]
  N1["OIDC environment"]
  N2["Member role"]
  N3["Locked plan"]
  N4["Review fingerprint"]
  N5["New approved run"]
  N6["Replan and compare"]
  N7["Apply saved plan"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
```


**Bootstrap locally first.** Chapter 3 creates the GitHub OIDC provider and resolves account settings. Chapter 6 creates the publish environment. Create a different protected environment named `infra-dev` for the Dev repository under GitHub → Settings → Environments. Restrict deployment to protected main, require an independent reviewer and disallow self-review. If your plan lacks these controls, leave automated apply disabled. Prevent bypass and require code-owner review for workflows, modules, profiles and scripts. Never run this workflow on unreviewed PR code.

1. In GitHub add the environment variable AWS_ACCOUNT and environment secret TF_SETTINGS containing only the complete chapter 3 `lab.auto.tfvars.json`. It must have exactly the eight expected keys. Never add a password, token or access key. Keep profile data in the matching versioned JSON file. Standard lab without an override must stay on local approval because the workflow selects learning for lab.
2. In IAM create `meridian-infra` with the existing GitHub provider. Copy the trust structure from `aws_iam_role.ci` but replace the subject with the **actual** infrastructure environment subject. For conventional subjects this is `repo:OWNER/meridian-platform:environment:infra-dev`. For customized or immutable subject formats repeat the chapter 2 identity diagnostic in this protected environment and use the exact claim. Require audience `sts.amazonaws.com`. Do not reuse the publish subject. Allow the reviewed workload actions, state object access and lock access from chapter 11. A security administrator must tailor that policy and boundary. Start with read permissions for preview. Keep this role and its trust outside its own write scope.
3. Commit the root lock and policy JSON. Actions → infrastructure → Run workflow → main → dev → approved empty. Review the pending deployment and approve preview. Compare the resulting addresses with a private full local plan from the same commit and inputs. Inspect actual changed values there, including permissions, CIDRs and replacement reasons. The Actions summary omits those values.
4. Record fingerprint and Git SHA in the change request. Run again, same branch and stage, paste the 64-character fingerprint. Independent reviewer checks revision and inputs before approving. The script regenerates the plan, checks the fingerprint and rejects deletions. A changed data source or repository revision can invalidate it. Repeat review in that case. Run a final preview and require no managed changes. No saved plan is published.
5. The environment gates **both** invocations. The hash is a consistency check, not an authorization mechanism. Use a separate plan-only role if reviewers must never approve credential issuance for preview. Never permit arbitrary workflow ref selection by production operators without protected branches.

**File** `.github/workflows/infra.yml`

```yaml
name: infrastructure
on:
  workflow_dispatch:
    inputs:
      stage:
        type: choice
        options: [lab, dev, stage, prod]
        required: true
      approved:
        description: Reviewed fingerprint or leave empty for preview
        required: false
        type: string
permissions: {contents: read, id-token: write}
concurrency:
  group: infra-${{ inputs.stage }}
  cancel-in-progress: false
jobs:
  infrastructure:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    environment: infra-${{ inputs.stage }}
    timeout-minutes: 100
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262
        with: {persist-credentials: false}
      - uses: hashicorp/setup-terraform@b9cd54a3c349d3f38e8881555d616ced269862dd
        with: {terraform_version: 1.13.5, terraform_wrapper: false}
      - uses: aws-actions/configure-aws-credentials@61815dcd50bd041e203e49132bacad1fd04d2708
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT }}:role/meridian-infra
          aws-region: ap-south-1
          allowed-account-ids: ${{ vars.AWS_ACCOUNT }}
      - name: Prepare and check plan
        env:
          SETTINGS: ${{ secrets.TF_SETTINGS }}
          ACCOUNT: ${{ vars.AWS_ACCOUNT }}
          STAGE: ${{ inputs.stage }}
          APPROVED: ${{ inputs.approved }}
        run: bash scripts/review-plan.sh
```
**File** `scripts/review-plan.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
[[ $ACCOUNT =~ ^[0-9]{12}$ && $(aws sts get-caller-identity --query Account --output text) == "$ACCOUNT" ]]
[[ $STAGE =~ ^(lab|dev|stage|prod)$ ]]
jq -e --arg id "$ACCOUNT" '.account==$id and (keys==["account","addons","admin","email","k8s","release","subject","zone"])' <<<"$SETTINGS" >/dev/null
cd infra
[[ -z $(find . -maxdepth 1 \( -name '*.tfvars*' -o -name '*.tfplan' \) -print -quit) ]]
trap 'rm -f review.tfplan lab.auto.tfvars.json profile.auto.tfvars.json' EXIT
printf '%s' "$SETTINGS" > lab.auto.tfvars.json
cp "../profiles/$STAGE.json" profile.auto.tfvars.json
jq -e --arg s "$STAGE" '.stage==$s' profile.auto.tfvars.json >/dev/null
terraform init -input=false -lockfile=readonly -backend-config="bucket=meridian-state-$ACCOUNT-ap-south-1" -backend-config=key=lab/meridian.tfstate -backend-config=region=ap-south-1 -backend-config=encrypt=true -backend-config=use_lockfile=true
terraform validate
terraform plan -input=false -lock-timeout=3m -out=review.tfplan >/dev/null
terraform show -json review.tfplan | jq -r '.resource_changes[]?|select(.change.actions!=["no-op"])|[.address,(.change.actions|join(","))]|@tsv'
terraform show -json review.tfplan | jq -e 'all(.resource_changes[]?; (.change.actions|index("delete"))==null)' >/dev/null
fp=$({ echo "$GITHUB_SHA"; terraform show -json review.tfplan | jq -Sc '{variables,resource_changes,output_changes}'; } | sha256sum | cut -d' ' -f1)
echo "Revision $GITHUB_SHA fingerprint $fp"
[[ -n ${APPROVED:-} ]] || exit 0
[[ $APPROVED == "$fp" ]] || { echo "Plan changed. Review again."; exit 1; }
terraform apply -input=false review.tfplan >/dev/null
```

**Failure drill** • Change only a descriptive Git file in a Dev branch, merge through review and attempt a preview comparison with the old SHA. The fingerprint should change. If the old run is still active, wait for completion. For a lock failure use incident 17. For a denial inspect the job's environment, exact subject, audience, target account, SCP and permissions boundary before policy changes. [Terraform testing](https://developer.hashicorp.com/terraform/language/tests) · [GitHub environment protection](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

## 15 Inside EKS

```mermaid
flowchart TD
  N0["kubectl"]
  N1["EKS authentication"]
  N2["Access entry and RBAC"]
  N3["Admission"]
  N4["API storage"]
  N5["Deployment controller"]
  N6["ReplicaSet"]
  N7["Scheduler"]
  N8["Kubelet"]
  N9["CNI and CSI"]
  N10["Ready endpoint"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
  N8 --> N9
  N9 --> N10
```


### Follow an apply

In terminal B run the following after chapter 4. A server-side dry run still needs permission. Review the namespace, quota, binding and policy before creating them. Use only a new practice namespace. If it already exists, inspect ownership and stop.

```bash
bash scripts/guard.sh cluster
kubectl get ns practice --ignore-not-found
```

**File** `platform/boundary.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: practice
  labels: {pod-security.kubernetes.io/enforce: restricted, pod-security.kubernetes.io/warn: restricted}
---
apiVersion: v1
kind: ResourceQuota
metadata: {name: team, namespace: practice}
spec:
  hard: {pods: "30", requests.cpu: "2", requests.memory: 3Gi, limits.cpu: "6", limits.memory: 6Gi}
---
apiVersion: v1
kind: LimitRange
metadata: {name: defaults, namespace: practice}
spec:
  limits:
    - type: Container
      default: {cpu: 200m, memory: 192Mi}
      defaultRequest: {cpu: 50m, memory: 64Mi}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: inspect, namespace: practice}
rules:
  - apiGroups: [""]
    resources: [pods, events, services]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: developers, namespace: practice}
subjects:
  - {kind: Group, name: meridian-readers, apiGroup: rbac.authorization.k8s.io}
roleRef: {kind: Role, name: inspect, apiGroup: rbac.authorization.k8s.io}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: ingress, namespace: practice}
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {}
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: monitoring}}
      ports: [{protocol: TCP, port: 8080}]
```

```bash
kubectl apply --server-side -f platform/boundary.yaml
kubectl -n practice describe quota
kubectl -n practice get rolebinding developers -o yaml
kubectl auth can-i list pods --as=student --as-group=meridian-readers -n practice
kubectl auth can-i get secrets --as=student --as-group=meridian-readers -n practice
```

The last result must be **no** and can return a nonzero exit code. Impersonation requires permission. For a real reader, EKS → meridian → Access → Create access entry → choose the distinct IAM reader role, type Standard, Kubernetes group `meridian-readers`, no extra cluster policy. Give that role EKS DescribeCluster and a permitted private network path. Retest from its own session. The namespace binding allows listing pods but excludes Secret values, exec and logs. Another broad access policy could override the intended restriction. Remove the test entry after the exercise.

When you later submit the worker in chapter 17, kubectl uses the kubeconfig credential plugin to obtain a token. The forwarded TLS session still checks the real API hostname. EKS authenticates the principal. Authorization considers RBAC and EKS policies. Admission can add defaults and reject unsafe settings. Server-side apply records field ownership. A successful response means the desired resource was stored. The Deployment controller maintains a ReplicaSet, which requests pods. The scheduler filters nodes using requests, taints and topology. Kubelet prepares volumes, sandbox networking and containers. Readiness determines eligibility for normal Service traffic. To locate a delay compare creation, scheduled, initialized, ready and EndpointSlice timestamps. Look for the matching verb and username in the EKS audit log.

### Packets and addresses


```mermaid
flowchart TD
  N0["Pod IP"]
  N1["Service DNS"]
  N2["CoreDNS"]
  N3["Service virtual IP"]
  N4["Service rules"]
  N5["Ready endpoint IP"]
  N6["Peer pod"]
  N7["Node SNAT"]
  N8["NAT gateway"]
  N9["Internet"]
  N0 --> N1
  N1 --> N2
  N0 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N0 --> N7
  N7 --> N8
  N8 --> N9
```


```bash
kubectl -n kube-system get ds aws-node kube-proxy
kubectl -n kube-system get deploy coredns
kubectl -n shop get pods -o wide
kubectl -n shop get svc ui -o yaml
kubectl -n shop get endpointslice -l kubernetes.io/service-name=ui -o wide
aws ec2 describe-subnets --subnet-ids $(terraform -chdir=infra output -json workers | jq -r '.[]') --query 'Subnets[].[AvailabilityZone,SubnetId,AvailableIpAddressCount]'
```

If only names fail, inspect `kubectl -n kube-system logs deploy/coredns --tail=80` and resolver options in a diagnostic pod. If IPs fail too, follow EndpointSlice → pod port → policy → security group. ALB reconciliation watches Ingress and Services, resolves subnets, creates target groups and registers IP targets. Compare `kubectl -n shop describe ingress storefront`, `kubectl -n shop get targetgroupbindings` and EC2 → Target groups → Targets. A listener rule can be wrong even when all targets are green.

For prefix delegation first inspect the CNI version's schema with `aws eks describe-addon-configuration --addon-name vpc-cni --addon-version "$(jq -r '.addons["vpc-cni"]' infra/lab.auto.tfvars.json)"`. Confirm compatible Nitro instances and contiguous /28 blocks. Plan fresh subnets or subnet CIDR reservations before fragmentation. For a compatible schema set `configuration_values` on the base add-on **only for vpc-cni** to `jsonencode({env={ENABLE_PREFIX_DELEGATION="true",WARM_PREFIX_TARGET="1"},enableNetworkPolicy="true"})` and null for the others. Merge existing settings first. Test in Dev with a fresh node group and correct max-pods configuration. Inspect the node ENIs under EC2 → Network interfaces → IPv4 prefixes. Compare allocatable pods with available addresses. Move workloads gradually. Reverse by replacing nodes with the previous configuration. A free address count alone cannot prove a contiguous prefix exists.

### Upgrade rehearsal

1. EKS → Cluster → Upgrade insights. Resolve deprecated APIs, webhook compatibility and policy failures. Record `kubectl version`, `helm list -A`, `kubectl get pdb -A` and `kubectl get nodes -o wide`. Verify a restorable backup and working administrator access. Check subnet headroom and node surge quota.
2. Review [version updates](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html). Select the next supported minor only. Find compatible add-ons for both versions before moving. Update prerequisites first. In the root separate the node group version from `var.k8s` with a temporary variable set to the current minor. Hold the AMI release and compatible add-ons steady. Review a plan that updates only the control plane. Apply in Dev. Wait for Active. Check API readiness, DNS and a real checkout.
3. Resolve a new AMI release using chapter 3, then update node version and release together. Keep max unavailable one. Watch EKS → Compute → general → Update history, PDB allowed disruptions and the pending queue. Fix a blocking budget by restoring capacity. Never use forced eviction as the first response. Update compatible add-ons and the autoscaler version in separate reviewed changes. Remove the temporary node pin when both versions match.
4. Repeat disk, identity, checkout, edge and alert tests. Record final versions and soak through a traffic window. A control-plane downgrade is unavailable. For an incompatible upgrade stop promotion and restore into a separately planned compatible cluster. Never assume reverting a version string will recover it.

## 16 Persistent storage and credential rotation

```mermaid
flowchart TD
  N0["Claim"]
  N1["Scheduler selects zone"]
  N2["EBS controller"]
  N3["Encrypted volume"]
  N4["Node mount"]
  N5["Snapshot"]
  N6["New claim"]
  N7["Read only verification"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N3 --> N5
  N5 --> N6
  N6 --> N7
```


### Restore a single block volume

Pause chapter 4 after reading the remounted file. If already deleted, rerun the disposable disk test through the second read. EKS → cluster → Add-ons → Get more add-ons → Amazon EBS CSI snapshot controller where available (look for `snapshot-controller`). Select a compatible version, review permissions and wait for Active. Check `kubectl api-resources | grep -i volumesnapshot`. If unavailable, follow the supported [EKS snapshot procedure](https://docs.aws.amazon.com/eks/latest/userguide/csi-snapshot-controller.html). The EBS driver alone is insufficient. Use a quiesced writer for application consistency.

**File** `platform/snapshot.yaml`

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata: {name: meridian-snap}
driver: ebs.csi.aws.com
deletionPolicy: Delete
---
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata: {name: disk-copy, namespace: shop}
spec:
  volumeSnapshotClassName: meridian-snap
  source: {persistentVolumeClaimName: disk-check}
```
**File** `platform/restore.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: recovered, namespace: shop}
spec:
  storageClassName: meridian-gp3
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 4Gi}}
  dataSource: {name: disk-copy, kind: VolumeSnapshot, apiGroup: snapshot.storage.k8s.io}
---
apiVersion: v1
kind: Pod
metadata: {name: check-copy, namespace: shop}
spec:
  restartPolicy: Never
  containers:
    - name: read
      image: busybox:1.37
      command: [sh, -c, "grep -r -x meridian-ok /data"]
      volumeMounts: [{name: volume, mountPath: /data, readOnly: true}]
  volumes:
    - name: volume
      persistentVolumeClaim: {claimName: recovered}
```

```bash
kubectl -n shop exec disk-check -- sync
kubectl -n shop delete pod disk-check
kubectl apply -f platform/snapshot.yaml
kubectl -n shop wait --for=jsonpath='{.status.readyToUse}'=true volumesnapshot/disk-copy --timeout=12m
kubectl -n shop describe volumesnapshot disk-copy
kubectl apply -f platform/restore.yaml
kubectl -n shop wait --for=jsonpath='{.status.phase}'=Succeeded pod/check-copy --timeout=10m
kubectl -n shop logs check-copy
kubectl -n shop get pvc disk-check recovered -o wide
```

Require `/data/probe:meridian-ok` and distinct PV IDs. In EC2 → Snapshots compare source volume, start time and completed state. Only then delete the recovered pod and claim with `kubectl delete -f platform/restore.yaml`. Delete the disposable snapshot, wait for its content and EC2 snapshot to disappear, then delete the dedicated class. Delete the original test PVC and run the volume waiter from chapter 4. Skip its already completed pod deletion. Remove a lab-only snapshot controller after ruling out other consumers.

### Share files across zones with EFS

1. In EFS → Create file system → Customize select Regional, encryption enabled, General Purpose and Elastic throughput in the Meridian VPC. In VPC create a dedicated mount-target security group with inbound TCP 2049 only from the actual worker SG. Select one mount target per worker AZ in private subnets. Wait until all are available and note the fs ID. EFS storage and backups are separately billable.
2. EKS → Add-ons → Get more add-ons → Amazon EFS CSI driver. Choose Pod Identity for `kube-system/efs-csi-controller-sa`. Use the chapter 4 trust pattern with this service account and `AmazonEFSCSIDriverPolicy`. Verify the role, association, controller and node daemon set. Check `kubectl get csidriver efs.csi.aws.com`.
3. Apply the claim below using the actual ID. Reuse only the pod portion of the disk example to create two clients. The requested capacity is a binding value, not a per-directory limit.

**File** `platform/efs.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: {name: team-efs}
provisioner: efs.csi.aws.com
parameters: {provisioningMode: efs-ap, fileSystemId: FILESYSTEM_ID, directoryPerms: "750"}
mountOptions: [tls]
reclaimPolicy: Delete
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: shared, namespace: shop}
spec:
  storageClassName: team-efs
  accessModes: [ReadWriteMany]
  resources: {requests: {storage: 5Gi}}
```

```bash
: "${FS:?set the actual EFS ID}"
[[ $FS =~ ^fs-[a-f0-9]+$ ]]
sed "s/FILESYSTEM_ID/$FS/" platform/efs.yaml | kubectl apply -f -
for client in writer reader; do
  yq 'select(.kind=="Pod")' tests/disk.yaml | sed "s/disk-check/$client/g;s/claimName: $client/claimName: shared/" | kubectl apply -f -
  kubectl -n shop wait --for=condition=Ready pod/"$client" --timeout=6m
done
kubectl -n shop exec writer -- sh -c 'echo shared-ok >/data/marker'
kubectl -n shop exec reader -- cat /data/marker
kubectl -n shop get pod writer reader -o wide
```

Use Mike Farah yq v4. If both land on one node the test proves sharing only. For cross-AZ evidence recreate the reader with a nodeSelector for another available topology.kubernetes.io/zone. Timeouts suggest DNS, TCP 2049 or missing mount targets. Access denied suggests access point UID, directory permissions or role policy. Capture both node zones and the marker. Remove marker, clients, claim and class. Confirm the access point and remaining files in EFS. Remove only the dedicated file system, mount targets, SG, add-on and role after checking dependencies.


```mermaid
flowchart TD
  N0["Orders pod"]
  N1["Pod Identity agent"]
  N2["EKS Auth"]
  N3["Scoped role"]
  N4["Secrets Manager"]
  N5["CSI provider"]
  N6["Mounted files"]
  N7["Synced Secret"]
  N8["New process environment"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
```


### Rotate without printing a credential

Create an alternate PostgreSQL login with the chapter 5 application grants and a new generated password in a secure session. Check schema ownership, sequence access and default privileges. Keep the old user active. Authenticate as the alternate through the tunnel and perform a rolled-back transaction. In Secrets Manager → meridian/orders-app → Retrieve secret value → Edit, replace both fields together from the approved password manager. Do not capture this screen. Record only version IDs. Wait at least one configured CSI poll and inspect the mounted versions and Secret metadata.

```bash
kubectl -n shop get secretproviderclasspodstatus -o json | jq '.items[].status.objects'
kubectl -n shop get secret orders-db -o custom-columns=VERSION:.metadata.resourceVersion
kubectl -n shop rollout status deployment/orders
```

The last command only checks an existing rollout. Trigger a new one through a reviewed annotation under the orders Deployment pod template, e.g. `meridian.example/rotation: "change-014"`. Confirm new pod UIDs and an order persisted with the alternate DB login. A fully automated alternative is a namespace-restricted Reloader controller watching `orders-db` with Deployment metadata annotation `secret.reloader.stakater.com/reload: orders-db`. Test its patch against Argo self-healing and confirm one rollout per change. Leave manual Git rotation enabled until that test passes. For rollback restore the known-good version, wait for CSI sync and roll again. Disable the previous login only after drain and reconciliation. External Secrets Operator can instead reconcile the same AWS secret through a scoped SecretStore. Give it a different target name during migration. Never let two controllers own `orders-db`.

## 17 Capacity and scheduling

```mermaid
flowchart TD
  N0["Load"]
  N1["HPA"]
  N2["Replicas"]
  N3["Unschedulable pods"]
  N4["NodePool"]
  N5["Spot node"]
  N6["Cron"]
  N7["KEDA"]
  N8["Generated HPA"]
  N9["Historical usage"]
  N10["VPA recommendation"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N6 --> N7
  N7 --> N8
  N9 --> N10
```


### Burst capacity in a separate pool

Keep the chapter 4 managed group for controllers. Cluster Autoscaler manages its ASG. Karpenter owns only its NodeClaims. Do not run both as competing owners of the same capacity. This extension requires a reviewed Karpenter installation and extra EC2 permissions.

1. From [Karpenter getting started](https://karpenter.sh/docs/getting-started/getting-started-with-karpenter/) select a compatible stable release and its matching CloudFormation template. Review IAM, EventBridge and SQS resources. In CloudFormation → Create stack → With new resources upload that exact template, set ClusterName to meridian and name the stack meridian-capacity. Review named IAM resources with the administrator. Wait for CREATE_COMPLETE. Verify the actual node role and interruption queue names. Do not run the guide's create-cluster command.
2. Create the EKS access entry for the new node role using type EC2_LINUX. Use the release's recommended controller policies and the Pod Identity trust from chapter 4 for `kube-system/karpenter`. Associate the controller role, not the node role. Confirm the controller can pass only the selected node role. If the template defines several controller policies attach all required components. Record the chart version, digest and AMI alias from the release. Keep controllers on existing on-demand nodes.
3. Check EC2 subnet tags match only this cluster. Confirm the cluster SG and a pinned AL2023 alias. Run the following after exporting KV, QUEUE and AMI_ALIAS. Never use latest on long-running infrastructure.

**File** `platform/burst.yaml`

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata: {name: burst}
spec:
  role: KarpenterNodeRole-meridian
  amiSelectorTerms:
    - alias: ALIAS_HERE
  subnetSelectorTerms:
    - tags: {Name: "work-*", Project: meridian}
  securityGroupSelectorTerms:
    - id: SG_HERE
  metadataOptions:
    httpTokens: required
    httpPutResponseHopLimit: 1
  tags: {Project: meridian, Owner: platform}
---
apiVersion: karpenter.sh/v1
kind: NodePool
metadata: {name: burst}
spec:
  limits: {cpu: "16"}
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
    budgets: [{nodes: "1"}]
  template:
    metadata: {labels: {capacity: burst}}
    spec:
      nodeClassRef: {group: karpenter.k8s.aws, kind: EC2NodeClass, name: burst}
      taints: [{key: capacity, value: burst, effect: NoSchedule}]
      requirements:
        - {key: kubernetes.io/arch, operator: In, values: [amd64]}
        - {key: karpenter.sh/capacity-type, operator: In, values: [spot]}
        - {key: karpenter.k8s.aws/instance-category, operator: In, values: [c, m, r]}
        - {key: karpenter.k8s.aws/instance-generation, operator: Gt, values: ["5"]}
        - {key: karpenter.k8s.aws/instance-cpu, operator: In, values: ["2", "4"]}
```

```bash
: "${KV:?chart version}" "${QUEUE:?interruption queue name}" "${AMI_ALIAS:?pinned alias}"
SG=$(aws eks describe-cluster --name meridian --query cluster.resourcesVpcConfig.clusterSecurityGroupId --output text)
[[ $SG =~ ^sg-[0-9a-f]+$ && $AMI_ALIAS =~ ^al2023@v[0-9]{8}$ ]]
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter --version "$KV" -n kube-system --set settings.clusterName=meridian --set settings.interruptionQueue="$QUEUE" --wait
sed -e "s/SG_HERE/$SG/" -e "s/ALIAS_HERE/$AMI_ALIAS/" platform/burst.yaml | kubectl apply -f -
kubectl describe ec2nodeclass burst
kubectl get nodepool burst
```

Wait for Ready and inspect the resolved AMI, subnets and SGs. If the node IAM role differs change the manifest before applying. Multiple matches outside this VPC are a stop. Spot availability is variable. Allow fallback only by a reviewed change to capacity types. The queue should receive interruption events from EventBridge. Check IAM ReceiveMessage and DeleteMessage, controller logs, new NodeClaim and PDB events during a controlled nonproduction interruption. A two-minute warning is not a guaranteed graceful drain.

### Time-driven scaling and recommendations

First apply chapter 15. Install a pinned [VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) release from the reviewed checkout using its installation procedure. Check the recommender and CRD. Add the KEDA chart repository and install your selected compatible version. Verify metrics-server is healthy. KEDA owns the worker HPA. VPA is deliberately recommendation-only.

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update kedacore
helm search repo kedacore/keda --versions | head
```

**File** `platform/scale.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: worker, namespace: practice}
spec:
  replicas: 1
  selector: {matchLabels: {app: worker}}
  template:
    metadata: {labels: {app: worker}}
    spec:
      automountServiceAccountToken: false
      nodeSelector: {capacity: burst}
      tolerations: [{key: capacity, value: burst, operator: Equal, effect: NoSchedule}]
      securityContext: {runAsNonRoot: true, runAsUser: 10001, seccompProfile: {type: RuntimeDefault}}
      containers:
        - name: delay
          image: busybox:1.37
          command: [sleep, "86400"]
          securityContext: {allowPrivilegeEscalation: false, capabilities: {drop: [ALL]}}
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: {name: worker, namespace: practice}
spec:
  targetRef: {apiVersion: apps/v1, kind: Deployment, name: worker}
  updatePolicy: {updateMode: "Off"}
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: {name: shift, namespace: practice}
spec:
  scaleTargetRef: {name: worker}
  pollingInterval: 30
  cooldownPeriod: 60
  minReplicaCount: 0
  maxReplicaCount: 4
  triggers:
    - type: cron
      metadata: {timezone: Asia/Kolkata, start: "0 9 * * 1-5", end: "0 18 * * 1-5", desiredReplicas: "3"}
```

```bash
helm upgrade --install keda kedacore/keda -n keda --create-namespace --version "${KEDA_VERSION:?select version}" --wait
kubectl apply -f platform/scale.yaml
kubectl -n practice get scaledobject,hpa,vpa,deploy,pod
kubectl get nodeclaims
kubectl -n practice describe vpa worker
```

During weekday working hours in Kolkata expect three requested pods. Outside the window expect zero after cooldown. To observe both, adjust start and end to a near future interval on today's weekday, reapply and observe. Empty VPA recommendations initially are normal. Compare the lower, target and upper recommendations after sustained usage with actual requests. For an always-on service prefer a minimum of two, spread replicas by zone and hostname, budget one disruption at a time and allow the process to stop accepting work before SIGTERM completes. Hard anti-affinity can strand pods when there are too few nodes. Do not apply the practice quota to the store.

**Undo before chapter 21** • Delete `platform/scale.yaml` and wait for workers to terminate. Delete nodepool burst, wait until its NodeClaims and EC2 instances are gone and then delete the node class. Only now uninstall the controller, remove dedicated associations, node entry, release-specific IAM and CloudFormation stack. Remove VPA or KEDA only when unused. Verify ordinary managed workers remain Ready.

## 18 Admission and isolation


A namespace label can reject a pod even when the Deployment is accepted. Check events at the ReplicaSet too. In practice, verify restricted admission by server-side dry run. The intentionally incomplete pod below must be rejected for security settings. No resource should be created.

```bash
kubectl -n practice run invalid --image=busybox:1.37 --dry-run=server -- sleep 30
```

Install a version-compatible Kyverno release from its official Helm repository. Wait for admission and background controllers and their webhook certificates. Apply this audit policy. Examine `kubectl -n practice get policyreport` after running a tagged test workload. Review failures before considering enforcement and exempt no system namespace globally.

**File** `security/audit.yaml`

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: {name: practice-digests}
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: immutable
      match:
        any:
          - resources: {kinds: [Pod], namespaces: [practice]}
      validate:
        message: Pin each container image by digest
        pattern:
          spec:
            containers:
              - image: "*@sha256:*"
```

NetworkPolicy requires an enforcing data plane. Confirm CNI policy support as described in chapter 15 and the policy agent on nodes. With the chapter 21 stable Service running, test `http://stable.practice.svc:8080/` from a controlled monitoring pod. Compare a pod in a different untrusted namespace using the same image. Require a successful response from monitoring and a timeout from the untrusted source. A name resolution error does not establish isolation. Confirm the destination IP is identical. This sample restricts inbound only. Build egress allow rules for DNS, dependencies, Pod Identity and telemetry before enabling egress isolation.

For Falco use a dedicated Dev node and the matching supported driver, review the privileged DaemonSet with the security administrator, then install the pinned official chart in a dedicated namespace. Run `kubectl -n shop exec -it deploy/ui -- sh` only if the image contains a shell and the exercise is authorized. Exit immediately. Look up the UTC event in Falco logs using the pod name and rule for an interactive terminal. Record user, container, command and approved exercise ID. Missing events require checking the target node, driver and loaded rules. Uninstall the demo sensor after preserving evidence. Delete the audit policy before uninstalling Kyverno.

## 19 Software supply chain

```mermaid
flowchart TD
  N0["Pinned source"]
  N1["UI unit tests"]
  N2["Build"]
  N3["OCI digest"]
  N4["Four upstream digests"]
  N5["Scan"]
  N6["SBOM"]
  N7["Signature"]
  N8["Admission review"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N4 --> N3
  N3 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
```


**Where this fits** • Chapter 6 builds the UI and mirrors four pinned upstream images. Only the UI gets local Java unit tests. For the other services retain upstream revision, provenance where available, source checksum, dependency findings and integration results. Do not claim five source builds. Build provenance and a signed inventory answer different questions.

1. Require the chapter 6 review workflow on protected branch PRs. For an isolated quality scan use a fresh checkout with the verified policy JSON and provider lock. Install reviewed, pinned binaries of Gitleaks v8, TFLint, Checkov, Trivy, Terraform 1.13.5 and optionally SonarScanner CLI and Infracost. Verify vendor checksums and record versions. Run `bash security/check.sh`. The script stops on the first failing gate. For Sonar create an infrastructure project named meridian-platform and a project-scoped token. Set SONAR_HOST_URL and SONAR_TOKEN privately. For cost comparison supply both auto variable files locally and an approved Infracost API key. Review outgoing data before enabling external services.
2. A failed check is a finding to investigate. For a secret match revoke the credential, review access logs, rotate consumers and remove the leak from tracked history using your incident process. A history scan can continue failing after deletion. For a vulnerability compare the package, affected version, exploitability and fixed version. Rebuild the image or upgrade the upstream release. Record any exception with owner, justification, expiry and compensating control. Never disable the entire scanner to get a green run.
3. For the optional signing exercise use a separate disposable runner with the tools above, AWS CLI v2, Docker CLI, Mike Farah yq v4 and a compatible Cosign 2.x binary supporting KMS. In KMS → Customer managed keys → Create key choose asymmetric, Sign and verify, ECC_NIST_P256. Choose separate administrators and signing users. Record the ARN and trusted public key fingerprint. Restrict Sign to the signing role. Give verification operators only GetPublicKey, DescribeKey and Verify as needed. Allow ECR pull and artifact push only in the five repositories. Confirm how your chosen Cosign release stores signatures on immutable repositories. Repeated writes to legacy signature tags can fail. Never disable repository immutability to work around that.
4. GitHub → repository settings → Actions → Runners. Use an ephemeral organization runner group restricted to this workflow, label disposable-security, no pre-existing AWS keys or persistent caches. Create protected environment assurance, deploy only main. Give meridian-assurance an exact environment-bound OIDC trust as in chapter 14. Set AWS_ACCOUNT and SIGNING_URI (Cosign AWS KMS URI such as `awskms:///arn:aws:kms:ap-south-1:ACCOUNT:key/KEY_ID`). Export AWS_REGION for local use. This lab uses private KMS verification without an external transparency log. Trust rests on the independently recorded public key. Review organizational transparency requirements before adoption.
5. Run assurance from the approved **Dev** revision. A failed scan blocks promotion to Stage. The optional workflow runs after the Dev merge and does not gate that initial Dev sync. Require an independent check of all five signatures against the trusted key before allowing the next PR. The temporary evidence directory is private to the runner. Preserve only approved redacted results before destroying it. The downstream team can pull the attestations from the source repository. SBOMs describe contents. They do not establish who built an image.

**File** `security/check.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
gitleaks git . --redact
terraform -chdir=infra fmt -recursive -check
terraform -chdir=infra init -backend=false -lockfile=readonly
terraform -chdir=infra validate
tflint --chdir=infra --recursive
checkov -d infra --framework terraform --quiet
trivy fs --scanners vuln,secret --severity HIGH,CRITICAL --exit-code 1 .
if [[ -n ${SONAR_TOKEN:-} ]]; then
  sonar-scanner -Dsonar.projectKey=meridian-platform -Dsonar.sources=infra,scripts -Dsonar.qualitygate.wait=true
fi
if [[ -n ${INFRACOST_API_KEY:-} ]]; then
  infracost breakdown --path infra --terraform-var-file lab.auto.tfvars.json --terraform-var-file profile.auto.tfvars.json
fi
```
**File** `security/sign.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
: "${KEY:?awskms URI for the asymmetric signing key}"
: "${ACCOUNT:?expected registry}"
[[ $(aws sts get-caller-identity --query Account --output text) == "$ACCOUNT" ]]
reg=$ACCOUNT.dkr.ecr.ap-south-1.amazonaws.com
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin "$reg"
out=$(mktemp -d)
echo "Private evidence in $out"
for a in ui catalog cart checkout orders; do
  repo=$(yq -r ".$a.image.repository" gitops/shop/images.yaml)
  tag=$(yq -r ".$a.image.tag" gitops/shop/images.yaml)
  d=${tag##*@}
  [[ $repo == "$reg/meridian/$a" && $tag == *@* && $d =~ ^sha256:[0-9a-f]{64}$ ]]
  ref="$repo@$d"
  trivy image --severity HIGH,CRITICAL --exit-code 1 "$ref"
  trivy image --format spdx-json --output "$out/$a.json" "$ref"
  cosign sign --yes --tlog-upload=false --key "$KEY" "$ref"
  cosign attest --yes --tlog-upload=false --key "$KEY" --type spdxjson --predicate "$out/$a.json" "$ref"
  cosign verify --insecure-ignore-tlog --key "$KEY" "$ref" >"$out/$a.signature"
  cosign verify-attestation --insecure-ignore-tlog --key "$KEY" --type spdxjson "$ref" >"$out/$a.attestation"
done
```
**File** `.github/workflows/assurance.yml`

```yaml
name: assurance
on: workflow_dispatch
permissions: {contents: read, id-token: write}
jobs:
  inspect:
    if: github.ref == 'refs/heads/main'
    environment: assurance
    runs-on: [self-hosted, linux, x64, disposable-security]
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262
        with: {fetch-depth: 0, persist-credentials: false}
      - run: bash security/check.sh
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
      - uses: aws-actions/configure-aws-credentials@61815dcd50bd041e203e49132bacad1fd04d2708
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT }}:role/meridian-assurance
          aws-region: ap-south-1
          allowed-account-ids: ${{ vars.AWS_ACCOUNT }}
      - run: bash security/sign.sh
        env:
          KEY: ${{ vars.SIGNING_URI }}
          ACCOUNT: ${{ vars.AWS_ACCOUNT }}
```

**Provenance exercise** • For the built UI, produce an artifact attestation in the publishing job using [GitHub's build provenance procedure](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations), a reviewed action pinned to its full commit, attestations write permission, subject name equal to the full untagged ECR repository and subject digest from that run. Verify with `gh attestation verify "oci://$UI_REPOSITORY@$UI_DIGEST" --repo "$OWNER/meridian-platform"` after registry login. Record build workflow, source commit, runner and digest. If your plan or registry does not support this integration, retain the signed SBOM and build evidence and record missing build provenance as an open release condition. This optional step is not wired into the publisher.

The custom runner label is declared for actionlint below.

**File** `.github/actionlint.yaml`

```yaml
self-hosted-runner:
  labels: [disposable-security]
```

## 20 Promote the same release

```mermaid
flowchart TD
  N0["Dev registry"]
  N1["Verify source"]
  N2["Copy immutable digest"]
  N3["Stage registry"]
  N4["Stage PR"]
  N5["Stage checkout"]
  N6["Production approval"]
  N7["Prod registry"]
  N8["Production PR"]
  N9["Argo reconciliation"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
  N8 --> N9
```


Create a separate clone per account and a distinct private repository per environment. One way to preserve the literal paths in chapter 6 is to use separate GitHub organizations with a meridian-platform repository in each. Alternatively use unique names and replace every repository path in the Argo project, source, deploy key instructions and OIDC subjects with that environment's actual path. Keep the same service keys and chart structure. Each account owns a fresh state bucket, different DNS zone and independent GitHub environment. Separate repositories do not share Secrets, deploy keys or Terraform outputs.

**First deployment sequence**

1. Bootstrap Dev through chapter 9. Record the approved SHA, `sha256sum gitops/shop/images.yaml`, UI build run, four upstream digests and the checkout result. Complete chapter 19. Tag the reviewed commit using your protected release process.
2. In a new Stage clone complete chapters 1–5 using stage.json. Run the vendoring step in chapter 6 against Stage outputs. Keep Stage-specific values, account, origin certificate and secrets. Do not run the publishing workflow there. Disable publish under Actions. Replace its initial images file with the script below before creating the Stage application. Repeat the bootstrap process once for Prod using prod.json.
3. For same-person dual SSO use a read-only source role with ECR authorization, BatchGetImage, BatchCheckLayerAvailability and GetDownloadUrlForLayer. Use a separate destination publisher with layer upload and PutImage on the named repositories, plus pull and inspect. For a single role in a different account, ECR → source repository → Permissions → Edit → add the exact destination role ARN and the three repository read actions. The caller also needs corresponding identity policy and GetAuthorizationToken on *. Avoid organization-wide write permissions.
4. Install Skopeo and yq v4. In the **destination** clone, create a review branch. Use a clean source checkout at the approved SHA. Compare its file checksum with the release record before copying. The script writes remote images and only replaces the destination values file after every digest comparison succeeds. It preserves bytes including multi-platform manifests. It does not copy Cosign attestations. Verify source attestations before copying and sign or replicate destination artifacts separately.

**File** `delivery/promote.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
: "${FROM:?source SSO profile}" "${TO:?destination SSO profile}" "${SOURCE:?approved images.yaml outside this clone}"
: "${SRC_ID:?approved source ID}" "${DST_ID:?approved destination ID}"
[[ $SRC_ID != "$DST_ID" && $SRC_ID =~ ^[0-9]{12}$ && $DST_ID =~ ^[0-9]{12}$ ]]
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
export REGISTRY_AUTH_FILE=$tmp/auth.json AWS_DEFAULT_REGION=ap-south-1
suffix=dkr.ecr.ap-south-1.amazonaws.com
for profile in "$FROM" "$TO"; do
  id=$(aws --profile "$profile" sts get-caller-identity --query Account --output text)
  if [[ $profile == "$FROM" ]]; then [[ $id == "$SRC_ID" ]]; else [[ $id == "$DST_ID" ]]; fi
  aws --profile "$profile" ecr get-login-password | skopeo login --authfile "$REGISTRY_AUTH_FILE" --username AWS --password-stdin "$id.$suffix"
done
for a in ui catalog cart checkout orders; do
  src=$(yq -r ".$a.image.repository" "$SOURCE")
  tag=$(yq -r ".$a.image.tag" "$SOURCE")
  d=${tag##*@}
  [[ $src == "$SRC_ID.$suffix/meridian/$a" && $tag == *@* && $d =~ ^sha256:[0-9a-f]{64}$ ]]
  dst="$DST_ID.$suffix/meridian/$a"
  t="promoted-${d#sha256:}"
  if ! skopeo inspect --raw "docker://$dst:$t" >"$tmp/raw"; then
    skopeo copy --all --preserve-digests "docker://$src@$d" "docker://$dst:$t"
    skopeo inspect --raw "docker://$dst:$t" >"$tmp/raw"
  fi
  [[ sha256:$(sha256sum "$tmp/raw"|cut -d' ' -f1) == "$d" ]]
  printf '%s:\n  image:\n    repository: %s\n    tag: "%s@%s"\n' "$a" "$dst" "$t" "$d" >>"$tmp/images.yaml"
done
cp "$tmp/images.yaml" gitops/shop/images.yaml
```

```bash
export FROM=dev-reader TO=stage-publisher
export SRC_ID=REPLACE_WITH_DEV_ID DST_ID=REPLACE_WITH_STAGE_ID
export SOURCE=../dev/gitops/shop/images.yaml
aws sso login --profile "$FROM"
aws sso login --profile "$TO"
sha256sum "$SOURCE"
git switch -c promote/release-014
bash delivery/promote.sh
git diff -- gitops/shop/images.yaml
export ACCOUNT="$DST_ID"
helm lint gitops/shop -f gitops/shop/images.yaml
helm template shop gitops/shop -n shop -f gitops/shop/images.yaml >render.yaml
python3 scripts/contract.py render.yaml
```

5. Review all five destination IDs and identical digest suffixes. Commit only intended files, push the branch and open a PR. Require review, successful checks and destination security evidence before merge. For initial bootstrap include the reviewed destination scaffolding. Complete Argo setup from chapter 6. For subsequent releases a merge triggers reconciliation. Verify Argo's revision, health, live image references and chapter 30. Promote Stage → Prod with new profile names, IDs and approved Stage input. Never rebuild at a later stage.
6. On digest mismatch stop. Compare `skopeo inspect --raw` of the exact digest to the destination tag. Check platform filtering, media type conversion and wrong account. Never retag an unverified manifest to simulate success. For rollback revert the destination PR, retain all previous ECR digests and verify Argo has returned to the known version. A partial copy leaves unreferenced images. Inventory before applying lifecycle policies.


**Screen 194** • Read sync and health separately. Compare the revision with the destination merge.

![Read sync and health separately. Compare the revision with the destination merge.](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync-apps.webp)

[Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync-apps.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/automation/gitops/argocd/argocd-ui-insync-apps.webp)



## 21 Progressive delivery

```mermaid
flowchart TD
  N0["Revision"]
  N1["Five percent"]
  N2["Twenty percent"]
  N3["Half"]
  N4["Full traffic"]
  N5["Analysis"]
  N6["Abort on bad probe"]
  N7["Stable"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> N5
  N2 --> N5
  N3 --> N5
  N4 --> N5
  N5 --> N6
  N6 --> N7
```


Use a **standard Dev-sized rehearsal account** with spare capacity. Complete chapters 9, 15 and the blackbox setup below. Remove chapter 17 workers. No change to the shop chart is required. Install a reviewed Argo Rollouts plugin for kubectl and matching chart. Record exact selected versions from Helm search. All exercises here target the private practice namespace. Use a reviewed immutable digest in place of the illustrative nginx tag for repeatable runs. This demo image is independent of the retail application.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo argo/argo-rollouts --versions | head
helm search repo prometheus-community/prometheus-blackbox-exporter --versions | head
```

```bash
helm upgrade --install rollouts argo/argo-rollouts -n argo-rollouts --create-namespace --version "${ROLL_VERSION:?choose reviewed version}" --wait
helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter -n monitoring --version "${BB_VERSION:?choose reviewed version}" --wait
kubectl -n monitoring get svc | grep blackbox
kubectl get crd rollouts.argoproj.io probes.monitoring.coreos.com
```

Check the actual exporter Service name against `spec.prober.url` below. Confirm the Prometheus resource selects Probe objects carrying release mon in monitoring. Constrain access to the exporter since it can initiate network requests. Keep it internal.

**File** `observability/probe.yaml`

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata: {name: candidate-check, namespace: monitoring, labels: {release: mon}}
spec:
  jobName: candidate-check
  interval: 15s
  module: http_2xx
  prober: {url: blackbox-prometheus-blackbox-exporter.monitoring.svc:9115}
  targets:
    staticConfig:
      static: ["http://candidate.practice.svc:8080/"]
```
**File** `delivery/progressive.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: stable
  namespace: practice
spec:
  selector:
    app: progressive
  ports:
  - name: http
    port: 8080
    targetPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: candidate
  namespace: practice
spec:
  selector:
    app: progressive
  ports:
  - name: http
    port: 8080
    targetPort: 8080
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: reachable
  namespace: practice
spec:
  metrics:
  - name: http
    interval: 30s
    count: 4
    failureLimit: 0
    successCondition: len(result) == 1 && result[0] == 1
    provider:
      prometheus:
        address: http://mon-kube-prometheus-stack-prometheus.monitoring.svc:9090
        query: min(probe_success{job="candidate-check"}) or vector(0)
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: progressive
  namespace: practice
spec:
  replicas: 20
  selector:
    matchLabels:
      app: progressive
  strategy:
    canary:
      stableService: stable
      canaryService: candidate
      maxSurge: 1
      maxUnavailable: 0
      steps:
      - setWeight: 5
      - pause:
          duration: 60s
      - analysis:
          templates:
          - templateName: reachable
      - setWeight: 20
      - pause:
          duration: 60s
      - analysis:
          templates:
          - templateName: reachable
      - setWeight: 50
      - pause:
          duration: 60s
      - analysis:
          templates:
          - templateName: reachable
      - setWeight: 100
      - pause:
          duration: 60s
      - analysis:
          templates:
          - templateName: reachable
  template:
    metadata:
      labels:
        app: progressive
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
        runAsUser: 101
      containers:
      - name: web
        image: nginxinc/nginx-unprivileged:stable-alpine
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /
            port: 8080
          periodSeconds: 3
      terminationGracePeriodSeconds: 30
```

### Canary with a failing health gate

```bash
kubectl apply -f delivery/progressive.yaml
kubectl apply -f observability/probe.yaml
kubectl argo rollouts get rollout progressive -n practice
kubectl -n practice get rs,svc,endpointslice
```

The first revision becomes stable directly. Wait for all 20 Ready. Prometheus → Status → Targets → candidate-check. Query `probe_success{job="candidate-check"}`. If missing inspect the Probe selector, prober Service, labels and scrape errors. Check the candidate endpoints during the first pause because the candidate Service can be idle between releases. The query returns zero for missing data. There must be exactly one intended target. The probe checks HTTP success, not payment correctness or real user latency.

```bash
kubectl -n practice patch rollout progressive --type merge -p '{"spec":{"template":{"metadata":{"annotations":{"exercise":"second"}}}}}'
kubectl argo rollouts get rollout progressive -n practice --watch
```

In a second terminal inspect `kubectl -n practice get analysisrun,rs`. A pod-template annotation creates a revision without changing the image. Expect 1, 4, 10 and eventually 20 candidate replicas with steady total capacity, subject to surge. After each minute pause require four successful samples. Without a traffic router these are replica targets. The stable and candidate Services each select a specific revision. To observe approximate pooled traffic use a separate Service selecting app progressive without a hash. Do not assume a 5% request split merely because one replica is new.

**Failure path** • In the isolated namespace start another change by replacing second with third. During the initial pause change only this Probe's target to `http://candidate.practice.svc:8080/missing-meridian-path`, confirm a 404 and wait for the failed analysis. Inspect `kubectl -n practice describe analysisrun NAME`. Require a failed measurement, aborted rollout and healthy stable endpoints. Restore the probe with `kubectl apply -f observability/probe.yaml`. Use `kubectl argo rollouts undo progressive -n practice`, verify Healthy and review the failed revision before retry. A query or authentication error can produce Error instead of Failed. Inspect controller and analysis events. Never force promote a blind gate.

### Actual weighted requests through an optional mesh

This variation requires a working Istio installation with the networking v1 API and an authorized **mesh client**. Skip if absent. The client must route via its proxy and be able to contact port 8080 under the practice ingress rule. Use a test client in monitoring with compatible mesh policy. Avoid injecting a sidecar that conflicts with restricted admission into practice. Review mTLS compatibility for non-mesh targets. Do not change cluster-wide mTLS settings for this exercise.

**File** `delivery/weighted.yaml`

```yaml
apiVersion: v1
kind: Service
metadata: {name: routed, namespace: practice}
spec:
  selector: {app: progressive}
  ports: [{name: http, port: 8080, targetPort: 8080}]
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: {name: split, namespace: practice}
spec:
  hosts: [routed.practice.svc.cluster.local]
  gateways: [mesh]
  http:
    - name: primary
      route:
        - destination: {host: stable, port: {number: 8080}}
          weight: 100
        - destination: {host: candidate, port: {number: 8080}}
          weight: 0
```

```bash
kubectl apply -f delivery/weighted.yaml
kubectl -n practice patch rollout progressive --type merge -p '{"spec":{"strategy":{"canary":{"trafficRouting":{"istio":{"virtualService":{"name":"split","routes":["primary"]}}}}}}}'
kubectl -n practice get virtualservice split -o yaml
```

Trigger another revision. During each pause compare the route weights with the rollout step. Send repeated independent requests from the mesh client to `http://routed.practice.svc.cluster.local:8080/`. Compare proxy access logs by upstream cluster and count candidate requests divided by total. For 1,000 requests at 5% expect around 50, with sampling variation. If all traffic hits one Service inspect proxy route configuration and host matching before continuing. The blackbox probe still directly tests candidate health. Remove weighted routing from the rollout after stable recovery, then delete the test VirtualService and routed Service.

### Blue-green and rolling comparison

Delete the progressive rehearsal and Probe after evidence capture to free quota. Install the following files in practice. On first deployment verify active and preview. On the next revision inspect both selectors before approving active switch.

**File** `delivery/switch.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: active
  namespace: practice
spec:
  selector:
    app: switch
  ports:
  - name: http
    port: 8080
    targetPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: preview
  namespace: practice
spec:
  selector:
    app: switch
  ports:
  - name: http
    port: 8080
    targetPort: 8080
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: switch
  namespace: practice
spec:
  replicas: 4
  selector:
    matchLabels:
      app: switch
  strategy:
    blueGreen:
      activeService: active
      previewService: preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 60
  template:
    metadata:
      labels:
        app: switch
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
        runAsUser: 101
      containers:
      - name: web
        image: nginxinc/nginx-unprivileged:stable-alpine
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /
            port: 8080
          periodSeconds: 3
      terminationGracePeriodSeconds: 30
```

```bash
kubectl apply -f delivery/switch.yaml
kubectl argo rollouts get rollout switch -n practice
```

```bash
kubectl -n practice patch rollout switch --type merge -p '{"spec":{"template":{"metadata":{"annotations":{"exercise":"green"}}}}}'
kubectl -n practice get svc active preview -o custom-columns=SERVICE:.metadata.name,SELECTOR:.spec.selector
kubectl -n practice port-forward svc/preview 18080:8080
```

In a second shell use `curl -fsS http://localhost:18080/`. Compare preview endpoint IPs to the new ReplicaSet. With independent approval run `kubectl argo rollouts promote switch -n practice`. Verify active now targets green and the old set drains after the delay. Abort before promotion with `kubectl argo rollouts abort switch -n practice`. After promotion use undo and verify the active selector again. Delete the switch resources before removing Rollouts. Remove the exporter only after deleting its probes.

For the shop's rolling release inspect `kubectl -n shop get deploy ui -o jsonpath='{.spec.strategy}'`. Merge a reviewed pod annotation in Dev. Watch available replicas and endpoints. For no planned outage use zero unavailable, a positive surge and enough spare capacity. A PDB does not replace Deployment strategy. Compare old and new pod creation timestamps, readiness and graceful termination. A stalled Deployment needs an explicit Git revert. Automatic metric-based abort in this chapter belongs to the separate Rollout.

**Database compatibility** • First add nullable columns or a new table, then deploy readers that accept both shapes and writers that fill both. Backfill in small restartable batches, verify counts and nulls, then switch reads. Remove the old field only after every old client and rollback window has expired. For an emergency stop the migration, preserve backups, revert the compatible application revision and reconcile partially written rows. A rollback of an image cannot reconstruct a dropped column.

## 22 Metrics and dashboards

```mermaid
flowchart LR
  N0["Kubelets"]
  N1["Prometheus A"]
  N2["Grafana"]
  N3["Prometheus B"]
  N4["UI endpoint"]
  N5["Alertmanager peers"]
  N0 --> N1
  N1 --> N2
  N0 --> N3
  N3 --> N2
  N4 --> N1
  N4 --> N3
  N1 --> N5
  N3 --> N5
```


Start on standard capacity with three schedulable workers. Confirm the chapter 9 release name mon. Save prior Helm revision, inspect PVCs and verify available zones. A hard spreading requirement can leave a replica Pending until capacity exists.

**File** `observability/ha.yaml`

```yaml
prometheus:
  prometheusSpec:
    replicas: 2
    podAntiAffinity: hard
    podAntiAffinityTopologyKey: topology.kubernetes.io/zone
alertmanager:
  alertmanagerSpec:
    replicas: 3
    podAntiAffinity: hard
    podAntiAffinityTopologyKey: kubernetes.io/hostname
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: meridian-gp3
          accessModes: [ReadWriteOnce]
          resources: {requests: {storage: 4Gi}}
```

```bash
M=prometheus-community/kube-prometheus-stack
ver(){ awk -v c="$1" '$1==c{print $2}' charts.lock; }
helm history mon -n monitoring
helm upgrade mon "$M" --version "$(ver "$M")" -n monitoring -f operations/monitoring.yaml -f observability/ha.yaml --wait --timeout 15m
kubectl -n monitoring get pod,pvc -o wide
kubectl -n monitoring get prometheus,alertmanager
```

Open both Prometheus pods with separate port-forwards to ports 9090 and 9091 targeting container port 9090. Query `up` on each. Confirm equivalent targets, distinct replica identity, bound volumes and one functional Alertmanager cluster. Compare /api/v1/alerts and Alertmanager status. Ensure replica-specific labels are removed from equivalent alerts before deduplication. Test one replica loss in Dev only after both are ready. Restart one pod by exact name, observe continuous query availability through the Service and verify its recovery. Keep the original Grafana backup. This overlay does not make Grafana HA. It still uses one persistent instance.

**Import** • Apply chapter 24 recording rules first. Port-forward Grafana as in chapter 9. Open Dashboards → New → Import → Upload dashboard JSON. Choose the extracted board file. Map DS_PROMETHEUS to the working data source. Inspect UID for collision and select a dedicated folder. Import. Set last six hours, refresh 30 seconds. Open each panel → Inspect → Query. Confirm real label values before relying on any alert. Canary is blank after chapter 21 cleanup. That is expected.

**File** `observability/board.json`

```json
{
  "__inputs": [
    {
      "name": "DS_PROMETHEUS",
      "label": "Prometheus",
      "type": "datasource",
      "pluginId": "prometheus",
      "pluginName": "Prometheus"
    }
  ],
  "uid": "meridian-v4",
  "schemaVersion": 39,
  "title": "Meridian service health",
  "refresh": "30s",
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "panels": [
    {
      "id": 1,
      "type": "timeseries",
      "title": "Requests per second",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "shop:requests:rate5m"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "reqps"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 0,
        "y": 0,
        "w": 12,
        "h": 8
      }
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "Server errors",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "shop:errors:ratio5m"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "percentunit"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 12,
        "y": 0,
        "w": 12,
        "h": 8
      }
    },
    {
      "id": 3,
      "type": "timeseries",
      "title": "Budget burn",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "shop:errors:ratio1h / 0.001"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 0,
        "y": 8,
        "w": 12,
        "h": 8
      }
    },
    {
      "id": 4,
      "type": "timeseries",
      "title": "Restarts in 10 min",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace=\"shop\"}[10m]))"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 12,
        "y": 8,
        "w": 12,
        "h": 8
      }
    },
    {
      "id": 5,
      "type": "timeseries",
      "title": "Ready replicas",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "kube_deployment_status_replicas_available{namespace=\"shop\"}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 0,
        "y": 16,
        "w": 12,
        "h": 8
      }
    },
    {
      "id": 6,
      "type": "timeseries",
      "title": "Canary probe",
      "datasource": {
        "type": "prometheus",
        "uid": "${DS_PROMETHEUS}"
      },
      "targets": [
        {
          "refId": "A",
          "expr": "probe_success{job=\"candidate-check\"}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "gridPos": {
        "x": 12,
        "y": 16,
        "w": 12,
        "h": 8
      }
    }
  ]
}
```

**Screen 195** • Open the dashboard list and check the destination folder before importing.

![Open the dashboard list and check the destination folder before importing.](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/order-service-metrics-dashboard.webp)

[Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/order-service-metrics-dashboard.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/order-service-metrics-dashboard.webp)


**Screen 196** • Select the correct data source and inspect one raw query before editing a panel.

![Select the correct data source and inspect one raw query before editing a panel.](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/query.webp)

[Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/open-source-metrics/query.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/open-source-metrics/query.webp)



### Long-term metrics option

Amazon Managed Service for Prometheus → Create workspace → choose Mumbai if supported, set a dedicated alias, tags and encryption. Copy its remote-write URL. Identify the real Prometheus ServiceAccount from a running pod. In EKS Pod Identity associate that account to a role permitting only `aps:RemoteWrite` on the workspace ARN. Confirm the Prometheus build supports SigV4 with the chosen credential source. In a private Helm overlay add the following under the existing chart values. Replace the URL and verify the required HA label names in the [AMP deduplication guide](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-ingest-dedupe.html).

```yaml
prometheus:
  prometheusSpec:
    externalLabels: {cluster: meridian-dev-mumbai}
    replicaExternalLabelName: __replica__
    remoteWrite:
      - url: REPLACE_WITH_WORKSPACE_REMOTE_WRITE_URL
        sigv4: {region: ap-south-1}
        queueConfig: {capacity: 10000, maxShards: 10, maxSamplesPerSend: 2000}
```

Apply after base and HA values. Watch `prometheus_remote_storage_samples_pending` and failed samples. Query a known series remotely using a separate read role. Compare one time series against both local copies. A twofold rate suggests duplicated ingestion. Name clusters uniquely across accounts. Disable remote writes and confirm queues drain before deleting the optional workspace and IAM association.

## 23 Logs and traces

```mermaid
flowchart TD
  N0["Instrumented clients"]
  N1["OTLP gateway"]
  N2["Privacy filter"]
  N3["Batch processor"]
  N4["Tempo"]
  N5["Grafana Explore"]
  N6["Loki"]
  N7["Metrics exporter"]
  N8["Prometheus scrape"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N3 --> N6
  N6 --> N5
  N1 --> N7
  N7 --> N8
```


Keep CloudWatch and Application Signals from chapter 9 as the primary track. This extension is a short-lived isolated pipeline. It assumes private single-tenant Loki with native OTLP ingestion and Tempo with OTLP gRPC enabled. Do not expose unauthenticated ingestion. Use synthetic data only. A collector receives only signals actually sent to it. It cannot read all pod stdout via OTLP alone.

1. Install reviewed versions from the official [Loki deployment guide](https://grafana.com/docs/loki/latest/setup/install/helm/) and [Tempo chart guide](https://grafana.com/docs/tempo/latest/setup/helm-chart/) in monitoring. For a temporary single-binary exercise use one replica and dedicated test storage. For production use authenticated gateways, separate encrypted object stores, retention and least-privilege identities. Confirm Loki schema supports structured metadata and OTLP. Check Tempo receiver listens on the pod network. Record actual service names, ports and HTTP health paths.
2. Check `kubectl -n monitoring get svc,endpointslice`. Substitute the actual endpoints below. Use the OpenTelemetry **contrib** distribution with the configured exporters. Run its `validate --config=...` on the file. The private plaintext links in this exercise require an isolated network. Enable trusted TLS and receiver authentication before carrying real data. Attribute deletion is illustrative and does not sanitize arbitrary bodies.

**File** `observability/collector.yaml`

```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: "0.0.0.0:4317"}
      http: {endpoint: "0.0.0.0:4318"}
processors:
  memory_limiter: {check_interval: 1s, limit_mib: 384, spike_limit_mib: 96}
  attributes/privacy:
    actions:
      - {key: http.request.header.authorization, action: delete}
      - {key: db.statement, action: delete}
      - {key: user.email, action: delete}
  batch: {timeout: 5s, send_batch_size: 512}
exporters:
  otlp/tempo:
    endpoint: tempo.monitoring.svc:4317
    tls: {insecure: true}
  otlphttp/loki: {endpoint: "http://loki.monitoring.svc:3100/otlp"}
  prometheus: {endpoint: "0.0.0.0:8889"}
service:
  pipelines:
    traces: {receivers: [otlp], processors: [memory_limiter, attributes/privacy, batch], exporters: [otlp/tempo]}
    logs: {receivers: [otlp], processors: [memory_limiter, attributes/privacy, batch], exporters: [otlphttp/loki]}
    metrics: {receivers: [otlp], processors: [memory_limiter, batch], exporters: [prometheus]}
```

3. Create a ConfigMap and a private collector. Use a reviewed digest in COLLECTOR. Verify that the selected image runs under your namespace policy. Limit ingress to approved telemetry producers with NetworkPolicy before sending anything sensitive.

```bash
: "${COLLECTOR:?reviewed contrib image at sha256 digest}"
[[ $COLLECTOR =~ @sha256:[0-9a-f]{64}$ ]]
kubectl -n monitoring create configmap signals --from-file=config.yaml=observability/collector.yaml --dry-run=client -o yaml | kubectl apply -f -
kubectl -n monitoring create deployment signals --image="$COLLECTOR" --dry-run=client -o json | jq '
 .spec.template.spec.volumes=[{name:"config",configMap:{name:"signals"}}] |
 .spec.template.spec.containers[0] |= (.args=["--config=/etc/signals/config.yaml"] | .volumeMounts=[{name:"config",mountPath:"/etc/signals",readOnly:true}] | .resources={requests:{cpu:"100m",memory:"128Mi"},limits:{memory:"512Mi"}})' | kubectl apply -f -
kubectl -n monitoring rollout status deploy/signals --timeout=3m
kubectl -n monitoring expose deployment signals --port=4317,4318,8889
kubectl -n monitoring logs deploy/signals --tail=30
```

4. From a reviewed telemetrygen installation forward `svc/signals 4317:4317`. Send synthetic traces with `telemetrygen traces --otlp-endpoint localhost:4317 --otlp-insecure --traces 5`. Repeat with `telemetrygen logs --otlp-endpoint localhost:4317 --otlp-insecure --logs 5`. Inspect collector export errors. For metrics send a synthetic metric, forward port 8889 and inspect /metrics. Add a ServiceMonitor matching the actual named metrics port before expecting Prometheus to scrape it.
5. In Grafana → Connections → Data sources add Loki using its query endpoint, then Tempo using its query frontend. Save & test each. In Explore use Loki label browser to identify service_name, then query `{service_name=~".+"} |= "telemetrygen"` or remove the body filter. In Tempo search `{ resource.service.name = "telemetrygen" }`. Open a trace and read its duration. For a real correlation test emit a known shared trace ID in a structured log and compare it to the trace. Independent telemetrygen runs do not share trace IDs.
6. For the shop, choose one SDK or agent per runtime. Set OTLP endpoint to the signals Service and protocol to match the receiver. Avoid overwriting the Application Signals configuration unintentionally. For stdout use a separate node agent with filelog receiver, CRI parsing, checkpoint storage, multiline rules and narrowly scoped host mounts. Avoid exporting the same high-volume stream twice. Never index order IDs as Loki labels. Use structured fields instead. Compare a single request in CloudWatch, Grafana and X-Ray by UTC time and trace ID before claiming complete propagation.

**Cleanup** • Revert producer endpoints, verify the primary pipeline, remove the signals Service, Deployment and ConfigMap and then dedicated charts, claims and test stores. Retain legally required logs.

**Screen 197** • Narrow the log interval to one synthetic request and select the right source.

![Narrow the log interval to one synthetic request and select the right source.](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/query2.webp)

[Full size](https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/main/website/static/docs/observability/container-insights/query2.webp) · [Source](https://github.com/aws-samples/eks-workshop-v2/blob/main/website/static/docs/observability/container-insights/query2.webp)



## 24 SLOs and paging

```mermaid
flowchart LR
  N0["HTTP counters"]
  N1["Recording rules"]
  N2["Fast and slow windows"]
  N3["Alertmanager"]
  N4["Grouped notification"]
  N5["Human acknowledgement"]
  N6["Recovery check"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
```


For a 99.9% successful-request objective over 30 days, 1,000,000 eligible requests allow 1,000 failures. With 400 already failed the remaining budget is 600 at that volume. The time equivalent of 43.2 minutes applies only to a time-based availability objective. A 1.44% failure rate consumes the budget at 14.4 times normal. Sustained for one hour that spends about 2% of a 30-day budget under uniform traffic. The rule requires both long and short windows. Sparse traffic is monitored with probes instead.

Open Prometheus and query `count by (service,status,uri) (http_server_requests_seconds_count{namespace="shop"})`. Confirm a real UI series with numeric HTTP status labels. If your runtime uses different names, change every expression and verify counts against traffic. The example counts business paths and treats 5xx as failures. A missing series must not be interpreted as perfect availability.

**File** `observability/slo.yaml`

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop-budget
  namespace: monitoring
  labels:
    release: mon
spec:
  groups:
  - name: budget
    rules:
    - record: shop:requests:rate5m
      expr: sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*"}[5m]))
    - record: shop:errors:ratio5m
      expr: (sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*",status=~"5.."}[5m]))
        or vector(0)) / clamp_min(shop:requests:rate5m, 0.000001)
    - record: shop:requests:rate1h
      expr: sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*"}[1h]))
    - record: shop:errors:ratio1h
      expr: (sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*",status=~"5.."}[1h]))
        or vector(0)) / clamp_min(shop:requests:rate1h, 0.000001)
    - record: shop:requests:rate30m
      expr: sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*"}[30m]))
    - record: shop:errors:ratio30m
      expr: (sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*",status=~"5.."}[30m]))
        or vector(0)) / clamp_min(shop:requests:rate30m, 0.000001)
    - record: shop:requests:rate6h
      expr: sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*"}[6h]))
    - record: shop:errors:ratio6h
      expr: (sum(rate(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*",uri!~"/actuator.*",status=~"5.."}[6h]))
        or vector(0)) / clamp_min(shop:requests:rate6h, 0.000001)
    - alert: ShopBurnCritical
      expr: (shop:errors:ratio5m > 14.4 * 0.001) and (shop:errors:ratio1h > 14.4 * 0.001) and (shop:requests:rate5m > 0.1)
      for: 2m
      labels:
        severity: critical
        service: shop
      annotations:
        summary: Shop HTTP error budget burning too quickly
    - alert: ShopBurnWarning
      expr: (shop:errors:ratio30m > 6 * 0.001) and (shop:errors:ratio6h > 6 * 0.001) and (shop:requests:rate30m > 0.1)
      for: 2m
      labels:
        severity: warning
        service: shop
      annotations:
        summary: Shop HTTP error budget burning too quickly
    - alert: ShopMetricsAbsent
      expr: absent_over_time(http_server_requests_seconds_count{namespace="shop",service=~".*ui.*"}[10m])
      labels:
        service: shop
        severity: warning
```

```bash
kubectl apply --dry-run=server -f observability/slo.yaml
kubectl apply -f observability/slo.yaml
kubectl -n monitoring describe prometheusrule shop-budget
```

Prometheus → Status → Rules → budget. Require successful evaluation with no error. Query `shop:requests:rate5m`, `shop:errors:ratio5m` and `shop:errors:ratio1h / 0.001`. Compare a raw 5xx count with the recorded ratio. Missing instrumentation triggers the separate absent alert. A UI receiving no requests may need a distinct synthetic availability check.

**File** `observability/routing.yaml`

```yaml
global:
  resolve_timeout: 5m
route:
  receiver: ticket
  group_by: [alertname, service, namespace]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - receiver: pager
      matchers: ['severity="critical"']
      repeat_interval: 30m
inhibit_rules:
  - source_matchers: ['severity="critical"', 'service="shop"']
    target_matchers: ['severity="warning"', 'service="shop"']
    equal: [service]
receivers:
  - name: ticket
    webhook_configs:
      - {url: "https://tickets.example.invalid/events", send_resolved: true}
  - name: pager
    webhook_configs:
      - {url: "https://pager.example.invalid/events", send_resolved: true}
```

**Connect receivers** • These reserved URLs cannot deliver. For a dedicated rehearsal clone replace them with authorized test endpoints outside Git. Put authentication in mounted secrets. Use `amtool check-config` with the same version as Alertmanager. Merge the reviewed route into the existing Helm Alertmanager config rather than discarding the existing watchdog, null receiver and inhibition rules. For an isolated replacement use the chart's `alertmanager.config` and check that no defaults survive unexpectedly in the rendered Secret. Use a private terminal. Restore previous Helm values after testing.

1. Create a temporary PrometheusRule in monitoring with release mon, expression `vector(1)`, name MeridianTest, severity warning, service shop and no production destination. Confirm Pending or Firing and one ticket after group wait. Record the delivery timestamp.
2. Add a second synthetic alert with severity critical and service shop. Confirm one test page and inhibition of the warning. Examine Alertmanager → Alerts → Inhibited. The example suppresses all warning alerts for the same service during a critical alert. Narrow it by environment and cluster for a shared manager.
3. Create a silence matching only the synthetic alert name with an owner, reason and a five-minute expiry. Confirm the alert remains firing but notifications pause. End silence, remove test rules and confirm resolved notifications. A silence is not a repair.
4. CloudWatch → Settings → Cross-account observability → configure the monitoring account in Shared Services. Select metrics, log groups and traces, restrict allowed sources to named members, then follow the generated linking procedure in each source Region. Open a source metric using its account selector and compare the same UTC interval with its local chart. Remove links before deleting a sink. For an external probe use a controlled independent location already allowed by WAF. Compare a valid HTTPS response with a separate denied path. Do not open the storefront to the world for a health check.


**Screen 198** • Compare alarm threshold, period and missing-data treatment on the review page.

![Compare alarm threshold, period and missing-data treatment on the review page.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.12.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.12.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.12.png)


**Screen 199** • Confirm optional EC2 actions are absent from simple notification alarms.

![Confirm optional EC2 actions are absent from simple notification alarms.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.13.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.13.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.13.png)


**Screen 200** • Select the monitored SNS topic and verify the subscription separately.

![Select the monitored SNS topic and verify the subscription separately.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.9.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/5-cloud-watch-alarm/5.9.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/5-cloud-watch-alarm/5.9.png)


**Screen 201** • Select the correct dashboard in the monitoring account.

![Select the correct dashboard in the monitoring account.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.2.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.2.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.2.png)


**Screen 202** • Compare the alarm widget state with the underlying time series.

![Compare the alarm widget state with the underlying time series.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.4.png)


**Screen 203** • Add a widget for the same Region and account as the alarm.

![Add a widget for the same Region and account as the alarm.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.6.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000008-CloudWatch/master/static/images/6-cloud-watch-dashboard/6.6.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000008-CloudWatch/blob/master/static/images/6-cloud-watch-dashboard/6.6.png)



## 25 Security operations

```mermaid
flowchart TD
  N0["CloudTrail and network activity"]
  N1["GuardDuty"]
  N2["Security Hub"]
  N3["Audit triage"]
  N4["ECR findings"]
  N5["Inspector"]
  N6["Configuration history"]
  N7["Config"]
  N8["Owner and evidence"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N4 --> N5
  N5 --> N2
  N6 --> N7
  N7 --> N2
  N3 --> N8
```


**Enable one member first.** In the organization review existing delegated administrators, Control Tower controls, Config recorders and log delivery destinations. Record per-Region scope, trial end dates and the responder. Avoid organization-wide auto-enable during a learning exercise.

| Console route | Perform in Dev | Verify and undo |
|---|---|---|
| GuardDuty → Settings | Enable the detector if absent. Choose Generate sample findings. Filter Findings by sample prefix and resource type. | Open a finding, compare Region, IAM identity and severity. Mark as exercise in your ticket. Archive only the samples. |
| Security Hub → Settings → Regions and integrations | Enable authorized posture checks and GuardDuty or Inspector integration. Choose a delegated admin centrally if needed. | Filter by member and product. A sample may not propagate. Confirm the integration and a supported finding independently. Record workflow status after remediation. |
| Inspector → Account management → ECR scanning | Review registry scope and cost before switching to enhanced scanning. Avoid competing Terraform repository scan settings. | Open Findings → Container images, compare the exact digest and fixed package. Rebuild and rescan, retaining evidence of the old digest. |
| Config → Resources → security group | Select the data SG and open its timeline. Use the existing recorder when governed. | Compare a change to CloudTrail. Correct the source configuration and wait for reassessment. Do not stop the organization recorder. |
| IAM → Access Analyzer → External access | Set the intended account or organization zone of trust. Review external S3, key and role access. | Check principal and conditions. Narrow the policy and rescan. Archive only a documented intentional share. |
| Macie → S3 buckets → Create job | Choose a temporary private bucket containing approved fictitious sample data only. Set a one-time scope and cost ceiling. | Check job status, object eligibility and findings. Review sample handling before deleting test objects. |
| Firewall Manager → Security policies | In the delegated security administrator choose a WAF policy limited to a Dev resource tag with automatic remediation off. | Review noncompliance and ownership. Avoid replacing the chapter 7 ACL. Delete the lab policy without removing shared protections. |
| Systems Manager → Fleet Manager → Patch Manager | Confirm the ops host is online, scope by exact instance ID, run Scan first. Review missing updates before scheduling Install in a maintenance window. | Verify SSM access and reboot outcome. For EKS nodes replace the pinned AMI via chapter 15. |

### Confirm database isolation

Open RDS → meridian-orders → Connectivity & security. Follow the SG hyperlink. The database listener must accept its port only from the approved group plus any time-limited maintenance exception. The cache rule has its own port. Verify the absence of temporary rules after the session. Use these forms for inspection only. Some examples show wider access than the Meridian design.


**Screen 204** • Check the VPC and name on the database security group form.

![Check the VPC and name on the database security group form.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0001.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0001.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0001.png)


**Screen 205** • Compare inbound source type with the required worker security group.

![Compare inbound source type with the required worker security group.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0002.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0002.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0002.png)


**Screen 206** • Confirm the group ID from the RDS link matches the VPC details.

![Confirm the group ID from the RDS link matches the VPC details.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0004.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/2/0004.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/2/0004.png)


**Screen 207** • Check authentication mode against the managed administrator setting.

![Check authentication mode against the managed administrator setting.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00012.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00012.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00012.png)


**Screen 208** • Review monitoring options, their role and costs before enabling extra metrics.

![Review monitoring options, their role and costs before enabling extra metrics.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00013.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00013.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00013.png)


**Screen 209** • Choose the correct database identifier and confirm its status.

![Choose the correct database identifier and confirm its status.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00014.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00014.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00014.png)


**Screen 210** • Verify the effective inbound rules after removing the temporary tunnel exception.

![Verify the effective inbound rules after removing the temporary tunnel exception.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00019.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/master/static/images/4/00019.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000005-WorkingwithRDS/blob/master/static/images/4/00019.png)



### Network evidence

Use a separately approved private same-account S3 log bucket with Block Public Access, encryption, retention, delivery policy and a distinct log prefix. This optional independent Terraform root owns only the flow log. Have the bucket owner approve the [delivery permissions](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-s3-permissions.html) first. Never point this root at the workload state.

**File** `enterprise/flow.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "= 6.75.0" }
  }
  backend "s3" {}
}
variable "account" { type = string }
variable "vpc" { type = string }
variable "bucket" { type = string }
provider "aws" {
  region              = "ap-south-1"
  allowed_account_ids = [var.account]
}
resource "aws_flow_log" "audit" {
  vpc_id                   = var.vpc
  traffic_type             = "ALL"
  log_destination_type     = "s3"
  log_destination          = "arn:aws:s3:::${var.bucket}/meridian/"
  max_aggregation_interval = 60
  tags                     = { Project = "meridian" }
}
```

```bash
bash scripts/guard.sh
: "${LOG_BUCKET:?approved dedicated flow log bucket}"
sed 's|lab/meridian.tfstate|audit/flows.tfstate|' infra/lab.backend >enterprise/flows.backend
grep '^key' enterprise/flows.backend
grep -q 'audit/flows.tfstate' enterprise/flows.backend
terraform -chdir=enterprise init -backend-config=flows.backend
terraform -chdir=enterprise validate
terraform -chdir=enterprise plan -var="account=$ACCOUNT" -var="vpc=$(terraform -chdir=infra output -raw vpc)" -var="bucket=$LOG_BUCKET" -out=flows.tfplan
terraform -chdir=enterprise show flows.tfplan
```

Approve only one flow log. Apply the reviewed plan with `terraform -chdir=enterprise apply flows.tfplan`. VPC → Your VPCs → Flow logs → verify Active and delivery success. Use a controlled permitted request and a known blocked connection to your own test destination. Compare interface, source, destination, protocol, ports, action and timestamps. REJECT alone cannot identify which firewall rule applied. In the log archive confirm the organization trail already includes the member's management events. Correlate a test Describe operation by source account and time. Restrict delegated log readers and protect the destination from workload deletion.

For a separate Network Firewall exercise reserve endpoint subnets per AZ, create a firewall policy with logging, and deploy endpoints before changing routes. First use a test subnet and alert-only rules. Trace the forward and return route via the same stateful endpoint and NAT. For inspection before NAT the workload default targets the AZ firewall endpoint, its subnet default targets NAT and the NAT subnet has a more specific return route for that workload CIDR through the endpoint. Keep the NAT subnet internet default via IGW. Check both directions and log delivery. Revert routes **before** deleting endpoints. This is a design exercise. Existing inline work routes must be changed through their owner, never via ad hoc console edits.

For cleanup run the flow plan command again with `-destroy` and the same variable values, inspect exactly one deletion and apply that saved plan before VPC destruction. Keep retained log data per policy. Disable only optional member subscriptions that you personally enabled and have permission to remove.

## 26 Recovery across accounts

```mermaid
flowchart TD
  N0["Primary writer"]
  N1["Multi AZ standby"]
  N2["Encrypted recovery point"]
  N3["Recovery vault"]
  N4["Isolated restore"]
  N5["Data reconciliation"]
  N6["Approved cutover"]
  N7["Immutable image copy"]
  N8["Recovery cluster"]
  N0 --> N1
  N0 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N7 --> N8
  N8 --> N6
```


**Two different drills** • A Multi-AZ failover exercises the existing database endpoint. A regional recovery creates new resources, new endpoints and a new write boundary. The supplied workload root is Mumbai-specific. Do not attempt to create a second Region by changing the CLI default. A warm standby requires a separately engineered regional root, networking, identities, DNS validation, image replication and sufficient quotas. The following is a recovery runbook and an isolated restore lab.


```mermaid
flowchart LR
  N0["Orders service"]
  N1["Writer DNS"]
  N2["Active database"]
  N3["Synchronous standby"]
  N4["Failover event"]
  N5["Bounded reconnect"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N4 --> N1
  N0 --> N5
```


**Test a zonal interruption** • On standard Dev capacity only, verify Multi-AZ, no pending changes and a current restorable backup. Record the writer hostname and UTC time of a successful synthetic order. In RDS → Databases → meridian-orders → Actions → Reboot choose the failover option only when offered for that deployment. Confirm an approved maintenance window before submission. Record the last success, first failure and first three consecutive successes. Compare RDS events, AZ change and the same DNS endpoint. Use bounded retries for idempotent reads. Reconcile order IDs before retrying uncertain writes. Do not run this on the learning database.

### Build an isolated recovery exercise

1. Create a synthetic order, record its ID and committed UTC timestamp and a known cart marker. Record the latest backup job and database restore time. Choose a target RTO of 60 minutes and RPO of 15 minutes **for measurement only**. A daily backup by itself can miss the RPO by almost a day.
2. Organizations management → AWS Backup → Settings enable authorized cross-account backup and delegated administration. In Recovery → destination Region → Backup vaults → Create vault using a dedicated supported customer-managed key. In the vault access policy allow `backup:CopyIntoBackupVault` only from the source principal or approved organization scope. Review source and destination key grants. Confirm resource-specific [copy support](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) and encryption rules first. The sample database can use an AWS-managed key. Do not assume that key supports cross-account copy. For RDS rehearse a manual snapshot copy encrypted with a shareable customer key, authorize only the recipient and have it re-encrypt its own copy. For DynamoDB review advanced backup features and costs before enabling them.
3. In source Backup → Protected resources → selected recovery point → Copy. Select the verified destination and approved lifecycle if available. Where a combined account and Region move is unsupported, use separately supported copy stages. Record each job ID and verify completion in the destination. Failed or unsupported copy means **no regional recovery claim**. Continue same-account isolated restore from chapter 10.
4. In Recovery restore to distinct identifiers in an isolated subnet group with no public access. Do not point the real app at the copy. Confirm app-role grants, secret version, schema version, indexes, encryption key, alarm coverage and backup enrollment. Reconcile counts and a known ID with a read-only client. Test a disposable writer separately and roll back that transaction. Rebuild cache only from approved sources. State whether incomplete sessions are lost.
5. For traffic rehearsal use a separate test hostname and certificate. Before any true cutover fence primary writers, stop publishers and background consumers, determine the recovery point and reconcile ambiguous writes. Require incident commander and data-owner approval. Update origin routing through its actual owner, verify WAF, host header, TLS and an order through the recovery domain. A DNS change alone cannot update CloudFront's configured origin. Avoid two active writers.
6. Failback requires reverse synchronization and another write fence. Compare WAL or application sequence and order IDs, freeze recovery writes, apply remaining deltas, test the original endpoint with a canary, then restore traffic gradually. Keep recovery read-only until backlog, duplicates and gaps are signed off. Delete lab copies only after evidence retention approval.

**Worked result** • Disruption at 10:00 UTC, latest recoverable transaction 09:37, service accepted at 10:48. Observed RPO 23 minutes misses by 8. Observed recovery 48 minutes passes by 12. Increase point-in-time recovery coverage and test again. A completed backup does not override the failed RPO.


**Screen 211** • Read the restore job ID, completion status and destination before data testing.

![Read the restore job ID, completion status and destination before data testing.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/8.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/5-test/8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/5-test/8.png)


**Screen 212** • Inspect the backup rule and retention before considering any cleanup.

![Inspect the backup rule and retention before considering any cleanup.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/8.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/8.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/6-clean/8.png)


**Screen 213** • Inspect resource assignments before removing a disposable plan. Keep the managed plan in Terraform.

![Inspect resource assignments before removing a disposable plan. Keep the managed plan in Terraform.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/4.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/4.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/6-clean/4.png)


**Screen 214** • A deletion dialog is a final ownership check. Cancel for governed assignments.

![A deletion dialog is a final ownership check. Cancel for governed assignments.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/5.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000013-AWSBackup/main/static/images/6-clean/5.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000013-AWSBackup/blob/main/static/images/6-clean/5.png)



## 27 Cost ownership


### Estimate before provisioning

In the payer console → Billing → Cost allocation tags activate Project, Environment and Owner once visible. In Cost Explorer choose Daily, filter by linked account, group by Service and then Usage type. Separate shared governance from workload charges. Select a single currency and cost basis. Reconcile untagged resources by account. Split shared items by an agreed driver such as log ingestion bytes. Keep unassigned charges explicit.

**File** `operations/cost.py`

```python
import argparse
from decimal import Decimal as D
p=argparse.ArgumentParser()
p.add_argument("profile",choices=["learning","standard"])
p.add_argument("hours",type=D)
p.add_argument("egress_gb",type=D)
p.add_argument("--workers",type=int)
p.add_argument("--extras",type=D,required=True,help="other charges for this window in USD")
a=p.parse_args()
small=a.profile=="learning"
nodes=a.workers if a.workers is not None else (2 if small else 3)
if min(a.hours,a.egress_gb,a.extras)<0 or nodes<1: p.error("invalid quantities")
# Illustrative unit prices only. Replace every row using a regional quote.
rows=[
 ("control plane",1,"0.10"),("worker",nodes,"0.11" if small else "0.22"),
 ("NAT",1 if small else 3,"0.06"),("NAT IPv4",1 if small else 3,"0.005"),
 ("DB deployment",1,"0.05" if small else "0.20"),
 ("cache",1 if small else 2,"0.04"),("ops",1,"0.02"),("ALB base",1,"0.03")]
total=a.extras
for name,n,price in rows:
 value=D(price)*n*a.hours
 print(name,n,price,value)
 total+=value
traffic=a.egress_gb*D("0.06")
print("NAT processing",traffic,"other",a.extras,"USD total",round(total+traffic,2))
```

The inputs below are deliberately hypothetical USD arithmetic. Replace rates with an [AWS Pricing Calculator](https://calculator.aws/) export for your actual Region, support tier and date. Hours mean billed uptime per modeled component. The GB value means processed NAT bytes, not total internet transfer. Extras must include EBS, backup and DB storage, LCU usage, public IPv4 beyond NAT, cross-zone and internet transfer, ECR, KMS, DNS, WAF, CloudFront, log ingestion and retention, security products, snapshots and any applicable taxes. Add optional endpoints, TGW, managed metrics and disaster recovery separately.

```bash
python3 operations/cost.py learning 8 5 --extras 3
python3 operations/cost.py standard 730 100 --extras 150
```

| Example charge in USD | Learning 8 hours | Standard 730 hours |
|---|---:|---:|
| EKS plus workers | 0.80 + 1.76 | 73 + 481.80 |
| NAT plus associated IPv4 | 0.48 + 0.04 | 131.40 + 10.95 |
| DB and cache | 0.40 + 0.32 | 146 + 58.40 |
| Ops and ALB base | 0.16 + 0.24 | 14.60 + 21.90 |
| Processed traffic and assumptions | 0.30 + 3 | 6 + 150 |
| Illustrative subtotal | **7.50** | **1,094.05** |

These examples cover different durations. For a matched comparison use the same hours and traffic with profile-specific extras. Model each member separately. Two identical continuous standard accounts at these assumptions total 2,188.10 before Dev, governance, shared networking or recovery. For autoscaling, divide time into intervals by actual worker count and use `--workers`. A budget notification does not shut resources down.


**Screen 215** • Open Billing from the payer account and check the selected account scope.

![Open Billing from the payer account and check the selected account scope.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0001.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0001.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0001.png)


**Screen 216** • Compare daily cost history before and after the test window.

![Compare daily cost history before and after the test window.](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0006.png)

[Full size](https://raw.githubusercontent.com/AWS-First-Cloud-Journey/000007-AWSBudget/master/static/images/1/0006.png) · [Source](https://github.com/AWS-First-Cloud-Journey/000007-AWSBudget/blob/master/static/images/1/0006.png)



**Optimize in order** • Remove abandoned resources, reduce unnecessary retention, correct oversized requests, then evaluate capacity commitments on stable usage. Compare NAT processing savings to hourly interface endpoint charges and cross-AZ traffic. Spot is suitable for the interruptible burst exercise. Keep a measured on-demand floor. After teardown compare billable inventory immediately, then Cost Explorer after data catches up. Snapshots, DNS, log archives, security services and Control Tower-related services can remain.

## 28 Incident workbook

These 35 cases are **simulated**. Each gives a plausible signal, investigation, evidence and completed diagnosis. Example messages are shortened. They are not logs from your account. Do not intentionally disrupt a real environment. For practice hide the diagnosis, predict what command would distinguish two causes and then compare the evidence.

Run diagnostic commands only after chapter 4's account and cluster checks. Set NODE and POD to the specific affected object. Choose the correct namespace in the command. Set DIGEST to the complete sha256 value, TG to target group ARN, SUBNET, RT, NAT, SG, VOL and FS to verified resource IDs. Set START and END to ISO dates with exclusive end, DLQ to queue URL, FUNCTION to function name and RESTORE to restore job ID. Database queries use the chapter 5 private psql session. Keep raw logs in an approved private location. Use the chapter 29 report to add incident-specific times, impact counts and ownership.

### 01 · Node NotReady

After an OS update one zone loses capacity and checkout slows. Node readiness alarm fires.

```bash
kubectl describe node "$NODE"
kubectl get pods -A --field-selector spec.nodeName="$NODE"
```

**Illustrative evidence** • `Ready Unknown, NodeStatusUnknown, lease renewal stopped`

**Root cause** • The replacement launch configuration lost the path to the private API.

1. **Contain** — Cordon the affected node, add healthy capacity with the previous launch version and protect attached writers before draining.
2. **Correct** — Restore worker-to-control-plane TCP 443 in Terraform and roll one replacement.
3. **Verify** — Lease renews, pods move and order latency normalizes.

**Post-incident action** • Test endpoint reachability from each subnet before rolling nodes.

### 02 · Pending replicas

A sale creates a queue of unserved requests. Pending pod count rises.

```bash
kubectl -n shop describe pod "$POD"
kubectl describe nodes
```

**Illustrative evidence** • `0/3 nodes available, Insufficient cpu`

**Root cause** • Requests exceed remaining allocatable cores and the group reached max.

1. **Contain** — Pause new batch work and approve additional capacity within quota.
2. **Correct** — Correct the max size and right-size CPU from demand samples.
3. **Verify** — Pending queue clears and HPA desired equals current.

**Post-incident action** • Alert before max size and simulate surge.

### 03 · CrashLoopBackOff

A config merge removes order writes. Restart alert fires.

```bash
kubectl -n shop logs "$POD" --previous --tail=40
kubectl -n shop describe pod "$POD"
```

**Illustrative evidence** • `password authentication failed for user orders_app`

**Root cause** • A stale environment credential survived rotation.

1. **Contain** — Return the compatible credential and perform a controlled restart.
2. **Correct** — Implement alternating accounts and coordinated rollout from chapter 16.
3. **Verify** — A fresh connection succeeds and a new order persists.

**Post-incident action** • Include credential version IDs in release evidence.

### 04 · ImagePullBackOff

New replicas never start after promotion. Deployment availability falls.

```bash
kubectl -n shop describe pod "$POD"
aws ecr describe-images --repository-name meridian/ui --image-ids imageDigest="$DIGEST"
```

**Illustrative evidence** • `manifest unknown, ImageNotFoundException`

**Root cause** • Destination lacked the referenced digest.

1. **Contain** — Revert to the previous retained digest.
2. **Correct** — Copy and verify the exact source manifest using chapter 20.
3. **Verify** — New pod pulls on a fresh node and its imageID matches the approved platform manifest.

**Post-incident action** • Check destination inventory before merge.

### 05 · OOMKilled

Large requests reset checkout. Container restart counter jumps.

```bash
kubectl -n shop get pod "$POD" -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
kubectl top pod -n shop --containers
```

**Illustrative evidence** • `reason OOMKilled, exitCode 137`

**Root cause** • Heap plus native overhead exceeded the cgroup limit.

1. **Contain** — Roll back the memory-heavy change and limit batch size.
2. **Correct** — Bound heap, profile native use and adjust requests and limits after load testing.
3. **Verify** — Memory plateaus during a replay with zero new OOM events.

**Post-incident action** • Alert on sustained working set relative to limits.

### 06 · EBS attachment conflict

After a drain a stateful reader stays unready. FailedAttachVolume events rise.

```bash
kubectl describe volumeattachment
aws ec2 describe-volumes --volume-ids "$VOL"
```

**Illustrative evidence** • `Multi-Attach error, old attachment still in-use`

**Root cause** • The previous writer had not fully terminated.

1. **Contain** — Fence the old writer and wait for safe release. Never force-detach a live disk.
2. **Correct** — Serialize writer replacement and honor volume topology and shutdown.
3. **Verify** — Only one attachment remains and the marker is readable.

**Post-incident action** • Exercise a controlled node replacement with real data.

### 07 · Pod Identity denied

Cart writes return errors. DynamoDB authorization failures appear.

```bash
aws eks list-pod-identity-associations --cluster-name meridian
kubectl -n shop get deploy carts -o jsonpath='{.spec.template.spec.serviceAccountName}'
```

**Illustrative evidence** • `deployment uses default, association expects carts`

**Root cause** • A values override changed the service account.

1. **Contain** — Revert the override and recreate affected pods.
2. **Correct** — Bind the intended account in Helm and verify the role session tags.
3. **Verify** — Cart write passes and unrelated Secrets Manager access stays denied.

**Post-incident action** • Enforce service account names in rendered-chart tests.

### 08 · Rotation stuck

Order pods cannot mount credentials. CSI FailedMount events appear.

```bash
aws secretsmanager list-secret-version-ids --secret-id meridian/orders-app
kubectl -n shop describe pod "$POD"
```

**Illustrative evidence** • `AWSCURRENT points to version with missing username field`

**Root cause** • The rotation job changed the JSON contract.

1. **Contain** — Restore the known compatible version after testing its database login.
2. **Correct** — Validate required field names and login before changing version stages.
3. **Verify** — Two synced mounts and a new persisted order.

**Post-incident action** • Alert on rotation failures and check the Secret metadata age.

### 09 · ALB 502

New UI connections reset. HTTPCode_ELB_502_Count rises.

```bash
aws elbv2 describe-target-health --target-group-arn "$TG"
kubectl -n shop logs deploy/ui --tail=50
```

**Illustrative evidence** • `Targets healthy, resets align with pod shutdown`

**Root cause** • The UI exited before in-flight connections drained.

1. **Contain** — Pause rollout and keep stable replicas serving.
2. **Correct** — Align deregistration, readiness withdrawal and termination grace with measured request duration.
3. **Verify** — Repeat a drain under traffic with zero new resets.

**Post-incident action** • Graph target and load-balancer 5xx separately.

### 10 · ALB 503

All visitors get unavailable responses. HealthyHostCount hits zero and the target list is empty.

```bash
kubectl -n shop get endpointslice -l kubernetes.io/service-name=ui
aws elbv2 describe-target-health --target-group-arn "$TG"
```

**Illustrative evidence** • `TargetHealthDescriptions empty, no ready endpoints`

**Root cause** • A new Service selector no longer matches UI labels.

1. **Contain** — Revert the selector PR.
2. **Correct** — Add selector-to-template matching to the Helm contract.
3. **Verify** — Endpoint IPs match registered healthy targets and the page serves.

**Post-incident action** • Test route discovery before public cutover.

### 11 · DNS resolution

Service lookups fail after policy rollout. DNS timeout rate spikes.

```bash
kubectl -n kube-system get endpointslice -l kubernetes.io/service-name=kube-dns
kubectl -n shop get networkpolicy -o yaml
```

**Illustrative evidence** • `DNS endpoints healthy, egress allows only TCP 443`

**Root cause** • The namespace egress rule omitted DNS.

1. **Contain** — Revert the last egress rule in Dev.
2. **Correct** — Permit UDP and TCP 53 to the verified cluster DNS path.
3. **Verify** — Resolve both a cluster service and an approved outside name from the affected namespace.

**Post-incident action** • Maintain a DNS canary per policy boundary.

### 12 · Subnet exhaustion

New pods fail while old ones work. FailedCreatePodSandBox appears.

```bash
kubectl -n kube-system logs ds/aws-node -c aws-node --tail=50
aws ec2 describe-subnets --subnet-ids "$SUBNET" --query 'Subnets[].AvailableIpAddressCount'
```

**Illustrative evidence** • `failed to assign an IP, 2 free addresses`

**Root cause** • A burst consumed the available work subnet.

1. **Contain** — Pause growth and schedule on healthy zones with capacity.
2. **Correct** — Add reviewed work subnets and new node capacity, then migrate. Evaluate prefix reservations.
3. **Verify** — Fresh pods acquire IPs and free addresses recover.

**Post-incident action** • Track projected surge and prefix fragmentation.

### 13 · NAT outage

Only one AZ loses outbound pulls. External dependency timeouts increase.

```bash
aws ec2 describe-route-tables --route-table-ids "$RT"
aws ec2 describe-nat-gateways --nat-gateway-ids "$NAT"
```

**Illustrative evidence** • `0.0.0.0/0 blackhole, NAT deleted`

**Root cause** • A manual cleanup removed an active gateway.

1. **Contain** — Move traffic to healthy capacity and stop further cleanup.
2. **Correct** — Recreate the gateway and associated default route through Terraform.
3. **Verify** — New outbound HTTPS from that subnet succeeds and no blackhole remains.

**Post-incident action** • Restrict gateway deletion and probe each AZ.

### 14 · RDS connection exhaustion

Order writes time out during autoscaling. DatabaseConnections approaches its cap.

```bash
psql -X -c "select state,count(*) from pg_stat_activity group by state"
psql -X -c "show max_connections"
```

**Illustrative evidence** • `Most connections idle, aggregate pool exceeds server cap`

**Root cause** • Every replica reserved an oversized pool.

1. **Contain** — Pause scale-out, reduce concurrency and drain surplus pools safely.
2. **Correct** — Budget pool size across maximum replicas plus admin headroom.
3. **Verify** — Connection wait and write latency return to baseline.

**Post-incident action** • Load test pool growth and alarm on saturation.

### 15 · Redis saturation

Checkout sessions disappear. Evictions and memory usage climb.

```bash
aws elasticache describe-replication-groups --replication-group-id meridian
kubectl -n shop logs deploy/checkout --tail=40
```

**Illustrative evidence** • `Evictions rising, high DatabaseMemoryUsagePercentage in CloudWatch`

**Root cause** • Unbounded session lifetime filled cache memory.

1. **Contain** — Reduce optional writes and add capacity after reviewing failover risk.
2. **Correct** — Enforce appropriate expiry and size the cache from working-set data.
3. **Verify** — Evictions stop and new sessions survive checkout.

**Post-incident action** • Graph memory, hit rate and evictions together.

### 16 · DynamoDB throttling

Cart updates retry during a promotion. ThrottledRequests increases.

```bash
aws dynamodb describe-table --table-name meridian-cart
kubectl -n shop logs deploy/carts --tail=60
```

**Illustrative evidence** • `ThrottlingException with KeyRangeThroughputExceeded`

**Root cause** • Synthetic shoppers reused one partition key.

1. **Contain** — Rate-limit the burst and spread test identities.
2. **Correct** — Use bounded exponential backoff with jitter and review partition distribution.
3. **Verify** — Throttling stops at the original overall rate with distributed keys.

**Post-incident action** • Include hot-key load tests and Contributor Insights.

### 17 · Terraform lock

A second deployment is blocked. Pipeline reports lock acquisition failure.

```bash
aws s3api head-object --bucket "$STATE" --key lab/meridian.tfstate.tflock
terraform -chdir=infra workspace show
```

**Illustrative evidence** • `Lock owner references a still-running workflow`

**Root cause** • Two operators started separate applies.

1. **Contain** — Stop the waiting run and allow the holder to finish.
2. **Correct** — Use one concurrency group and serialize local work. Only for a proven orphan use reviewed terraform force-unlock with the exact lock ID.
3. **Verify** — A new plan acquires and releases the lock normally.

**Post-incident action** • Record owner, run URL and state key on every change.

### 18 · Infrastructure drift

A scheduled plan reports a security change. Unexpected access may be possible.

```bash
terraform -chdir=infra plan -detailed-exitcode
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$SG"
```

**Illustrative evidence** • `Exit 2, unexpected independent inbound rule`

**Root cause** • Manual console troubleshooting left a rule outside Terraform ownership.

1. **Contain** — Identify the exact rule and remove it through approved containment after preserving evidence.
2. **Correct** — Reconcile managed rules and audit for unmanaged additions independently.
3. **Verify** — Normal plan is clean and the unwanted path fails.

**Post-incident action** • Detect changes with Config and CloudTrail as well as plans.

### 19 · Argo comparison failure

A merged fix never reaches customers. Argo reports Unknown.

```bash
kubectl -n argocd get application shop -o jsonpath='{.status.conditions}'
kubectl -n argocd logs deploy/argocd-repo-server --tail=30
```

**Illustrative evidence** • `ComparisonError, repository authentication failed`

**Root cause** • A read-only deploy key expired or was removed.

1. **Contain** — Restore a verified read-only repository credential.
2. **Correct** — Rotate keys with an overlap window and verify host keys.
3. **Verify** — Argo observes the expected SHA and becomes Healthy.

**Post-incident action** • Monitor comparison errors and rehearse credential replacement.

### 20 · Failed release

A new UI version raises HTTP errors. The fast burn alert fires.

```bash
kubectl -n shop rollout history deploy/ui
kubectl -n argocd get app shop -o jsonpath='{.status.sync.revision}'
```

**Illustrative evidence** • `Error onset coincides with the new digest`

**Root cause** • A dependency contract changed without compatibility.

1. **Contain** — Stop promotion and revert the destination Git merge.
2. **Correct** — Add compatibility tests and release gates at staged weights.
3. **Verify** — Previous digest serves traffic and burn returns below threshold.

**Post-incident action** • Track releases on the service dashboard.

### 21 · Certificate expiry

Browsers reject TLS. Synthetic TLS validity check fails.

```bash
openssl s_client -connect "shop.$ZONE:443" -servername "shop.$ZONE" </dev/null 2>/dev/null | openssl x509 -noout -dates -subject
```

**Illustrative evidence** • `notAfter precedes current UTC time`

**Root cause** • The validation record for the viewer certificate was removed.

1. **Contain** — Restore DNS proof and attach an issued matching viewer certificate in us-east-1.
2. **Correct** — Track validation records and certificate associations in change review.
3. **Verify** — Verify hostname, full chain and expiry from an allowed client.

**Post-incident action** • Alert on renewal events and remaining lifetime.

### 22 · Prometheus disk full

Metrics show gaps. PVC free-space alarm fires.

```bash
kubectl -n monitoring get pvc
kubectl -n monitoring logs "$POD" -c prometheus --tail=40
```

**Illustrative evidence** • `no space left on device while writing WAL`

**Root cause** • High-cardinality labels consumed headroom.

1. **Contain** — Protect the healthy replica and expand the affected claim using the approved storage procedure.
2. **Correct** — Drop uncontrolled dimensions and reserve WAL and compaction space.
3. **Verify** — Ingestion resumes and free space stabilizes.

**Post-incident action** • Forecast disk growth and alert before saturation.

### 23 · Missing logs

One node has no recent logs. Heartbeat is stale.

```bash
kubectl -n amazon-cloudwatch get ds,pods -o wide
kubectl -n amazon-cloudwatch logs "$POD" --tail=50
```

**Illustrative evidence** • `AccessDeniedException on PutLogEvents`

**Root cause** • A collector role lost permission for its log group.

1. **Contain** — Restore only the required log stream permissions on the actual caller.
2. **Correct** — Correct the add-on identity policy and verify destination Region.
3. **Verify** — A fresh test event appears from the previously missing node.

**Post-incident action** • Track log age and denied writes per collector.

### 24 · Cost spike

Budget forecast jumps after a debug release. No direct outage yet.

```bash
aws ce get-cost-and-usage --time-period Start="$START",End="$END" --granularity DAILY --metrics UnblendedCost --group-by Type=DIMENSION,Key=USAGE_TYPE --region us-east-1
```

**Illustrative evidence** • `Log ingestion bytes triple after debug rollout`

**Root cause** • Verbose payload logging was enabled across replicas.

1. **Contain** — Revert verbose logging and inspect possible sensitive data exposure.
2. **Correct** — Sample noisy events, redact bodies and enforce retention.
3. **Verify** — Ingestion rate drops immediately and later billing periods confirm savings.

**Post-incident action** • Set anomaly alerts per service and account.

### 25 · AZ disruption

One zone stops serving. Healthy target distribution becomes uneven.

```bash
kubectl get nodes -L topology.kubernetes.io/zone
aws elbv2 describe-target-health --target-group-arn "$TG"
```

**Illustrative evidence** • `Multiple unhealthy nodes share one AZ`

**Root cause** • Zonal impairment removed capacity and local dependencies.

1. **Contain** — Stop rollout, verify provider health and shift to healthy zones with headroom.
2. **Correct** — Spread replicas and reserve enough surviving capacity. Review zonal volume dependencies.
3. **Verify** — Checkout succeeds through surviving targets and restored zone rejoins gradually.

**Post-incident action** • Rehearse one-zone loss on standard capacity.

### 26 · Autoscaler stalled

Traffic grows but UI replicas remain fixed. HPA reports unknown utilization.

```bash
kubectl -n shop describe hpa ui
kubectl top pods -n shop
```

**Illustrative evidence** • `FailedGetResourceMetric, missing request for cpu`

**Root cause** • A new sidecar lacked CPU requests.

1. **Contain** — Temporarily raise minimum replicas through Git if capacity permits.
2. **Correct** — Set requests on every measured container or use a validated container metric.
3. **Verify** — ScalingActive becomes True and desired replicas respond to load.

**Post-incident action** • Reject unbounded sidecars in CI.

### 27 · Blocked node drain

An upgrade hangs while old nodes remain. EKS reports eviction failure.

```bash
kubectl get pdb -A
kubectl -n shop describe pdb ui
```

**Illustrative evidence** • `Allowed disruptions 0, one replica already unavailable`

**Root cause** • A readiness failure consumed the disruption budget.

1. **Contain** — Pause drain and repair the unready replica.
2. **Correct** — Restore spare capacity and revise budgets against real replica minima.
3. **Verify** — Allowed disruptions becomes positive and one drain completes safely.

**Post-incident action** • Check disruptions before every upgrade.

### 28 · WAF false positive

Legitimate checkout returns 403. BlockedRequests spikes.

```bash
aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1
curl -sSI "https://shop.$ZONE/"
```

**Illustrative evidence** • `Sampled requests identify a single managed rule on checkout`

**Root cause** • A legitimate field matched a rule signature.

1. **Contain** — Review redacted samples and narrowly scope a temporary exception with expiry.
2. **Correct** — Correct request validation and tune only the affected rule.
3. **Verify** — Allowed synthetic checkout passes and disallowed diagnostic paths remain blocked.

**Post-incident action** • Canary new rules in Count mode with independent protections.

### 29 · Dead-letter backlog

Backup notifications stop. The dead-letter alarm fires.

```bash
aws sqs get-queue-attributes --queue-url "$DLQ" --attribute-names ApproximateNumberOfMessages
aws lambda get-function-configuration --function-name "$FUNCTION" --query LastUpdateStatus
```

**Illustrative evidence** • `Repeated handler schema errors and five receives`

**Root cause** • Producer changed the event envelope.

1. **Contain** — Pause redrive, preserve a redacted example and fix the consumer first.
2. **Correct** — Validate schemas and implement idempotency by event ID.
3. **Verify** — Redrive one controlled message and verify exactly one business effect.

**Post-incident action** • Alert on oldest message age and DLQ depth.

### 30 · OIDC rejected

Release cannot publish. Configure credentials reports AccessDenied.

```bash
aws iam get-role --role-name meridian-publish --query Role.AssumeRolePolicyDocument
```

**Illustrative evidence** • `Trusted subject differs from protected environment claim`

**Root cause** • The repository was renamed without updating trust.

1. **Contain** — Freeze the release and verify the new subject with the diagnostic job.
2. **Correct** — Update only the exact issuer, audience and approved subject.
3. **Verify** — Authorized main succeeds while an unapproved environment cannot assume the role.

**Post-incident action** • Review trust during repository migrations.

### 31 · Backup restore denied

A recovery exercise cannot start. Restore job state Failed.

```bash
aws backup describe-restore-job --restore-job-id "$RESTORE" --query '[Status,StatusMessage]'
```

**Illustrative evidence** • `KMS access denied for restore role`

**Root cause** • The recovery role lacked access to the source encryption key.

1. **Contain** — Preserve the recovery point and involve its key owner.
2. **Correct** — Add narrowly scoped restore grants and verify the destination key policy.
3. **Verify** — Restore an isolated copy and compare known records.

**Post-incident action** • Run scheduled restores using the real recovery identity.

### 32 · Trace discontinuity

Service map ends at checkout. Latency attribution is incomplete.

```bash
kubectl -n shop describe deploy checkout
kubectl -n monitoring logs deploy/signals --tail=40
```

**Illustrative evidence** • `UI exports spans, checkout has no instrumented exporter`

**Root cause** • A runtime upgrade removed propagation configuration.

1. **Contain** — Use logs and request IDs for immediate diagnosis.
2. **Correct** — Restore compatible instrumentation and propagation across the intermediary.
3. **Verify** — One synthetic request shows linked parent and child spans.

**Post-incident action** • Test trace continuity after every runtime change.

### 33 · Spot pool unavailable

Batch work misses its deadline. NodeClaims remain pending.

```bash
kubectl describe nodepool burst
kubectl -n kube-system logs deploy/karpenter --tail=60
```

**Illustrative evidence** • `InsufficientInstanceCapacity across allowed offerings`

**Root cause** • The pool was restricted to scarce Spot offerings.

1. **Contain** — Defer noncritical work or authorize bounded on-demand fallback.
2. **Correct** — Broaden compatible families and zones within cost limits.
3. **Verify** — A new claim registers and queued work drains.

**Post-incident action** • Measure queue age against spare capacity and interruption frequency.

### 34 · EFS mount timeout

Shared reader remains ContainerCreating. FailedMount repeats.

```bash
kubectl -n shop describe pod reader
aws efs describe-mount-targets --file-system-id "$FS"
```

**Illustrative evidence** • `Mount timeout only on a new worker group`

**Root cause** • Mount target SG allowed the previous worker SG only.

1. **Contain** — Schedule on known-good nodes while confirming mount paths.
2. **Correct** — Add TCP 2049 from the new approved node SG and verify each AZ target.
3. **Verify** — Writer and reader on different nodes see the same marker.

**Post-incident action** • Test mounts from every new node group.

### 35 · Silent pager

Prometheus shows firing but the on-call device is silent. Watchdog is overdue.

```bash
kubectl -n monitoring get alertmanager
kubectl -n monitoring logs "$POD" -c alertmanager --tail=60
```

**Illustrative evidence** • `Webhook response 401, repeated notification failures`

**Root cause** • Receiver credential expired without rollout.

1. **Contain** — Use the backup contact route and acknowledge manually.
2. **Correct** — Rotate the mounted secret, reload configuration and verify authentication.
3. **Verify** — Receive a synthetic firing event and its resolution on the primary route.

**Post-incident action** • Monitor notification failures from an independent system.



## 29 On-call and change control

```mermaid
flowchart TD
  N0["Signal"]
  N1["Primary responder"]
  N2["Incident commander"]
  N3["Containment"]
  N4["Service verification"]
  N5["Data owner approval"]
  N6["Closure"]
  N7["Communications lead"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N2 --> N7
```


For this simulation SEV1 means widespread checkout outage, suspected compromise or data loss. SEV2 means meaningful degradation with a workaround. SEV3 means a local problem with no current customer impact. Choose named people for incident command, technical response, customer communication and note taking. During a solo lab record each role separately. Do not imply independent approval when none occurred.

| Elapsed | Action | Evidence |
|---|---|---|
| 0–5 min | Acknowledge, verify outside-in, declare severity, freeze related releases. | UTC start, first failed journey, affected segment |
| 5–15 min | Compare recent revisions, account, zones, upstream and downstream signals. Assign owners. | Change ID, dashboard interval, leading hypothesis and disproof test |
| 15–30 min | Choose a reversible mitigation with stop conditions. Communicate impact and next update. | Before and after metrics, explicit approval, rollback revision |
| Recovery | Verify checkout, data, backlog, access controls and alert resolution. | Independent service and data confirmations |
| Next business day | Review causes without blame and schedule measurable actions. | Owner, due date, test and follow-up evidence |

**Solved report for incident 10** • At 09:00 UTC a selector rename merged into Dev. By 09:02 the UI Service exposed zero endpoints. In a synthetic run 47 of 50 requests failed. The incident commander froze changes at 09:03. Healthy UI pods and an empty target list ruled out application startup. The responder reverted the merge at 09:06. Argo synced at 09:08, healthy targets returned at 09:09 and three checkouts passed by 09:12. Impact lasted nine minutes by target health, twelve to acceptance. The selector and pod label were reviewed independently. The platform owner must test selector matching on every rendered chart before the next release. The application owner must provide a successful journey against the candidate. Close only after a deliberately mismatched fixture fails CI.

**Emergency release path** • Start from the deployed SHA. Branch a minimal fix, record incident ID and approver, run the same tests and digest checks, stage one candidate and set abort criteria before production. Freeze unrelated merges. If an emergency operator must modify a resource directly, document the authorized scope, time limit and reconciler state. Commit the desired result and restore reconciliation. Confirm no manual override survives. Never use an unreviewed tag or permanent administrator token.

**Shift handover** • Record current error budget, active silences with expiry, on-call owner, last good SHA, current target health, backup age, failing jobs, open cost anomalies and next irreversible step. Remove day-to-day admin assignments. Verify emergency access through a scheduled exercise with audit logging. Keep monthly restore and upgrade rehearsals separate from routine access checks.

## 30 End-to-end acceptance

```mermaid
flowchart TD
  N0["Reviewed source"]
  N1["CI checks"]
  N2["Digest set"]
  N3["GitOps PR"]
  N4["Argo sync"]
  N5["Private pods"]
  N6["HTTPS browser journey"]
  N7["Database proof"]
  N8["Release decision"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
```


### Run a complete release rehearsal

Start in Dev with the AWS profile, cluster tunnel and checked-out main matching Argo. Use an allowed source IP. Confirm Node.js with Corepack, Yarn 4.11.0 through the pinned upstream packageManager and Linux Cypress prerequisites including supported browser libraries and Xvfb. Check [Cypress system requirements](https://docs.cypress.io/app/get-started/install-cypress). Use a clean, isolated test workstation. Review upstream tests before running package installation. The suite can create orders and other synthetic state. Never point this lab at a live customer domain.

**File** `tests/journey.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
bash scripts/accept.sh edge
id=$(jq -er .account infra/lab.auto.tfvars.json)
zone=$(jq -er .zone infra/lab.auto.tfvars.json)
[[ ${ALLOW_TEST_ORDER:-} == "shop.$zone/$id" ]]
if [[ -f infra/profile.auto.tfvars.json ]]; then
  jq -e '.stage=="dev" or .stage=="stage" or .stage=="lab"' infra/profile.auto.tfvars.json >/dev/null
fi
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
cp source.sha256 "$tmp"
cd "$tmp"
curl -fsSL https://codeload.github.com/aws-containers/retail-store-sample-app/tar.gz/refs/tags/v1.6.3 -o source.tgz
sha256sum -c source.sha256
tar xzf source.tgz
cd retail-store-sample-app-1.6.3/src/e2e
corepack yarn install --immutable
corepack yarn cypress verify
corepack yarn execute --config "baseUrl=https://shop.$zone,video=false,screenshotOnRunFailure=false"
```

```bash
bash scripts/guard.sh cluster
git status --short
git rev-parse HEAD
bash scripts/accept.sh edge
```

Compare the exact hostname and account with the authorized change. Then type the literal matching hostname and ID into the opt-in variable. Do not derive consent automatically. The test runs against the public WAF path. No credentials belong in the browser configuration.

```bash
export ALLOW_TEST_ORDER='shop.REPLACE_ZONE/REPLACE_ACCOUNT'
bash tests/journey.sh
unset ALLOW_TEST_ORDER
```

The script downloads the pinned upstream archive to a temporary directory, checks its hash, uses the existing test suite and returns nonzero on failure. The package installation requires network access. A missing Cypress binary or display library is a workstation failure. A 403 needs WAF investigation. An amount mismatch requires checking fixture prices, shipping and tax before accepting the release. The upstream checkout spec asserts order totals. It cannot guarantee that a database commit survived restart. Follow the chapter 6 SQL comparison as an independent check. If the opt-in is missing or the profile is prod, the browser phase stops.

### Decide whether the exercise passed

| Gate | Pass evidence | If missing |
|---|---|---|
| Trust | Correct member, restricted role, failed unrelated access | Stop and fix scope |
| Infrastructure | Provider validate, mock tests, reviewed plan, post-apply no drift | No apply or promotion |
| Supply chain | Approved SHA, five pinned digests, scan and signature evidence | Quarantine candidate |
| Reconciliation | Argo Healthy and Synced at approved SHA, contract and live acceptance pass | Inspect rendered diff and events |
| Business | Browser assertions, order record and persistence after restart | Roll back compatible application and reconcile data |
| Edge | Valid certificate, allowed journey, denied diagnostic paths and direct origin | Restrict public access |
| Reliability | Disk restore, page and resolution, measured recovery time and data loss | Record failed target and repeat |
| Handover | Owner, ongoing costs, residual risks and timed cleanup | Keep the exercise open |

**Return path** • Reverse optional work before the chapter 10 teardown. Remove temporary probes, Rollouts, weighted routes, worker objects and NodeClaims while controllers are still running. Check all claims and snapshots. Remove optional monitoring, security policies, test entry, then dedicated practice namespace after inspecting its contents. Remove flow logs through their independent state, TGW routes before attachments, DNS associations and stage-specific IAM roles after their workloads. Repeat chapter 10 separately for every workload account with its own verified state. Never dismantle an organization or shared logging to save the cost of a disposable shop.

**Reference screen continuity** • Every screenshot has a text checkpoint and publisher link. For a private offline study copy, save permitted images locally with their screen numbers, publisher, retrieval date and checksum. External publishers can replace or withdraw illustrations. The Markdown and executable blocks remain readable without them.


### Optional private reading copy

After chapter 2 extraction, run the command below only where you have permission to retain local reference copies. It makes requests to the original publishers, stores matching images beside the book and creates a separate reading copy. Keep the delivered original for extraction. No image is uploaded. A network error, format negotiation or a revised publisher file can cause a mismatch. The script keeps the original link for such images, prints their positions and exits with an error. Check the cited source. Never turn off certificate or checksum verification. The image position includes two additional application illustrations, so it can differ from a screen number. If repeating, move the prior reading copy aside first. Mermaid diagrams still require a compatible renderer.

```bash
python3 scripts/illustrations.py ../Meridian-AWS-Enterprise-V4.md
```

**File** `scripts/illustrations.py`

```python
"""Build a private reading copy from the original Markdown and verified reference images."""
import hashlib, json, re, sys, urllib.request
from pathlib import Path

def digest(b):
    return hashlib.sha256(b).hexdigest()

source = Path(sys.argv[1]).resolve()
text = source.read_text(encoding="utf-8")
refs = re.findall(r"!\[.*?\]\((https:.*?)\)", text)
manifest = json.loads(Path(__file__).with_name("illustrations.json").read_text())
assert len(refs) == len(manifest) == 218
cache = source.parent / "meridian-figures"
if cache.is_symlink():
    raise SystemExit("Unsafe cache")
cache.mkdir(exist_ok=True, mode=0o700)
missing = []
for i, url in enumerate(refs, 1):
    key = digest(url.encode())
    expected, ext = manifest[key]
    path = cache / f"{i:03d}.{ext}"
    try:
        if path.is_symlink():
            raise ValueError("Unsafe path")
        if path.exists():
            data = path.read_bytes()
        else:
            req = urllib.request.Request(url, headers={"User-Agent": "MeridianStudy/4"})
            with urllib.request.urlopen(req, timeout=15) as response:
                data = response.read(20 * 1024 * 1024)
        if digest(data) != expected:
            raise ValueError("Source changed")
        if not path.exists():
            with path.open("xb") as out:
                out.write(data)
        text = text.replace("](" + url + ")", "](" + cache.name + "/" + path.name + ")")
    except (OSError, ValueError) as err:
        missing.append(i)
        print(i, type(err).__name__)
target = source.with_name("Meridian-reading-copy.md")
with target.open("x", encoding="utf-8") as out:
    out.write(text)
print("Uncached image positions", missing)
sys.exit(1 if missing else 0)
```

<details>
<summary>Reference image checksums for the extractor</summary>

Each key below is a SHA-256 of the original image URL. Its value contains the SHA-256 of the verified file and its detected format.

**File** `scripts/illustrations.json`

```json
{
  "3ba45fa9ad8b5f0adbcc1aa5e1c7bd9d0240ea7416f95af1925b46474d012db6": ["0b519fa7d8cf5a80852cc8933cc8b5e184e9b836ad4ab642ff8005c602294540", "png"],
  "0aa8d19a6205665d54b1d3c04b3d53924548c72567da3f5c58f7811d4e206723": ["e957e06183eddff5ba954601add4418b9c90778552ef35a4742d0ff040ee8a69", "png"],
  "f2cea99031344cd224fc2c09f0cf29ec1e2b5a1dd46995d7f1911cd34108b212": ["15187c4923a815ab9a16687c6522e277ebc20dd3f1dfdf1550c90740960e0690", "png"],
  "7ea02e8174876cad176add9f6df02f5aa6408c6339a8753d317fe40e7d4606bd": ["b4b89c591b9c50fc2c1df82c052538384abadfdb52d088c5cbb198b785ea3122", "png"],
  "af9e82fc639e82ba7a4eaaa1a73cd45fb4469a397952f50519180672e1d230cc": ["4136447b33c48bbcd0250d57e778454660a2ed4ff85c123b2ee81ccac34943fe", "png"],
  "a26042abb5d601311cdaa68cabefdbaa131b70572008a31cdb59506f83ae7f61": ["7ec9d9ddb09bcf4dceb2c60211a3565bfb8d1d06dea0a1d8778ce74fe30cf759", "png"],
  "1abc2211a141727ece8221d504df08e44f1d510a5c29daf3028b432b76095ed4": ["df7d8cf7d235327e97cadbbc5a06c2ecc1eb2414839f57e6f0a7d3baa0a45630", "png"],
  "2bd1829869016aefd8f50d49075986e4cfe066edd69c236790155ac5d2659767": ["3b7fc18d3936c84e727dd204d8e00ec1b7d4424fb32b3bb0a996746e97c508ef", "png"],
  "d1aae27ea76ec40ae76eaedb67a311f76d9c5e72b51bc1da779ab93a69de2829": ["b8c3e5f7a94d931e44282d0d4896d7dc0a18b44321ae39e62f0a06948bb20151", "png"],
  "013035558de79458fc2ccda910517eef01ecfc1b7733a7df5b3d6571f2c48829": ["fe218484b9f4f99e8624727935ac3087ddff59d38c896ddbfacfff289089c317", "webp"],
  "a42c0aca73cdf0308ee03499a7e991f43a1207e53beef09b2f018c449fb5ed67": ["179dbe4baaae35942631f0d0aab4fb2f8d9efb65a574e2f2f6def6a46bfac886", "png"],
  "22933d190d564df9ccef0907c28d7495b23597b9ec304e108b7c639b3ffb538a": ["df21e6be477a846de3bb6c573aae8e52c17ec9eed7ec9c2d650edac166b20a70", "png"],
  "e772023600b9b2a71ea2c653dd04cf15c7a21b3275996c04907b99cae5f92347": ["5383cb83a144916d0c2b2ecf6dded650f5a00843f758063134bc6953948f4c92", "png"],
  "b74a9d292f0ebc93bd1a3093428d195b62b6d8693df657c49a5fdf28c9c2a95a": ["4341e5705ff6ebbff16a68ca7967bb96e370db2a27376a686abf7ee2821b4a39", "png"],
  "4c7fe6a06547fde8d38bccfa990ce223b8356532ccf67edabb6e1b69e7a6584a": ["c6bfe3d6a8a1181cf342892da22fd56397cf896b19428d9884ec5a8af84e2cae", "png"],
  "1bc760578750ffb82bd68fe9039ddfc10c922db75b49636df2e3219ed641901a": ["0239869b2fd48fc224d16a6dd5767eb6cdd27aa432e638d7b2ce7283911ccc0c", "png"],
  "5b7856d90111894abc273d16d0d7ad1766035bb01c6abaf6a0831a66353d3e27": ["19c606898fba113620cd83fb3a67022c722d045f8466bd5d7c0eaec622c02ff7", "png"],
  "1deeda4eaad960a63618e6beb8f13bbe4a2c19fbc1607d8181db747e0bfa6388": ["c3354962e05323610b45d719a39f2058fc735f2cb0f6a999f8189422f8d65359", "png"],
  "f9e886dcb98683824fb46f233787fe2507f89a977e3656edd17e30d6f7390ea9": ["387b7e16b1a7225a5a0b980be32e19cf5f6bf9650ad6ede61f8ce59a6202630f", "png"],
  "dce23d87936b2e72c579656f985ad33516f289fe39199f53931d7bf102d54d99": ["1e1beb4965fae0e731d1a93dca3a28489df34cdaf080d387a5373d4725c0210d", "png"],
  "1caace0f025fc07c35cfa16ed4a2a7d3ba4ee8f5b9cf189e84fc00141dc8bb12": ["7253055f13200157ddc67cd2e49754e29096106d12858b37aba3f01942b9d95c", "png"],
  "c985a76d215bd027156ace7d7ed87485532f1d71e7a1de3b8ab56cc4357dd443": ["b146db9076f8d3875d656a2319a0c31550c2743efbc81d878a4be6935c20f862", "png"],
  "41108a45dcb0ba131bafa12c027b470804f440fa897b3237494478788c1a82d5": ["d7974a7d00d6c727695bbddf8c0d5db199d90971a6d598915bf10f6a576b0e1e", "png"],
  "6ebd87b2af4ca29d39bc9fa93bac0b03952ab580be0eef3103733e77a9beecf0": ["66f89a97a55de17b0460bd901fa06174e03c365851cec15641c5eb461822c724", "png"],
  "8adc7bd07d737792ab9cb716ed8a77fbe4d020ec061895a2ffb7ae7f4fbbb637": ["fa9a4bff9a8d26472dcdf2588aeb98816434cd553122f22c9228434935e3e6a6", "png"],
  "a08a0ec3fba24b957fa828e4886ee7b68e0570ddf615321942986379f146a2e5": ["97b9521a1e9c6912b1fd11a736b72879c42fc28612ed4e899ea351c6e3f456f4", "png"],
  "f87d8da7020c573d74db63ed260ae328cf7c715509f87088ff58bba21cae3db1": ["8f6ca0ec604b2d443a26640671df427e9229d0511ed564a17f6fecd596092558", "jpeg"],
  "1a4ba1bbf5114d2f766d5ad81af93daa6e95e8a4827fcb3515c5a78e8612ce83": ["76be4537743cab35fa1226f824421b56bec7f86aa73170d73197426c4038e1de", "png"],
  "f41778ed6f9e607c0ce93ea64dd22fea9810503cad783731254d8d1266e2c1f5": ["0fad6b8485c2da94222d989af46f27334e524f3f9c1f5332f5269c3bec5860eb", "png"],
  "a29d58a824dd3e3704247f85fa00ffd90992383aa3cd89fecea5f8b514dbd3bb": ["356a922689dbeaa734a2cd578d89ef8bf0ed72101c3f5f4886a18c225ae6b0b0", "png"],
  "fbfd41ab1a6d6c2b94642175c6d3892e32607bda31bc7a176ae26ba43915d340": ["da195faad42f2296921644f68cfa9aed23d4f7f76743a13491affdbbc2a37344", "png"],
  "b5e25bc6bb8e856a1e4c9263eb7a5f30eec253b15846c434245b0b7561058f2c": ["f2a06648b662b856232140ed299a32e8e467bca84774ede3273ce57166b5afd5", "png"],
  "aa47020d15293c2ccc103970902d7b1ef04ca2f133f4a6ac46023a54789a8a47": ["827cdf0ca2e25116569d374301c55c2e45455c75c526de06d27cffdb9157f243", "png"],
  "8edc0c2de484051c7ac8f0a4ec970798e712645b693541f17da348cf092af805": ["fe054ff081468c1d8570abc99d4256b4d61c94f4083e4753f659fa439de369b0", "png"],
  "b24782557f4dd5bd963f07295af8cdcb8a38a141dec24b125e21b10409b7f0cb": ["5e03c02bfd28ea9819c7a1a271839abfcaa13b17aa8f8e36ab75490ae06938e2", "png"],
  "b1e06f330418ae930f4dcd939feb3eab5e08aa8d9336957e1203ceba314e358a": ["430d8b035cf5dc461c9eecaf8e0b95c7b3661452cf6dca8eae601a0848932602", "png"],
  "159717c738752e7510948c6c2404f3a2dc39c071acaf4382a226c7fdfe1f4cf5": ["6532036a8c4a2b028b7d4ee13c25a4d0ffd464bd4abfc00093470e034a6b8ee5", "png"],
  "982962a5073a2bf45d0df80f8c19e7a5b7bb4cbb634f7a99f166425a953ba672": ["7ca125aa3a4f838e8a3a94d85568bcddb17e3b30eb4a534b3d0b6e147c8f3eb2", "png"],
  "ed9fbfdc33cc2cebb39ba725831f9181b424c89673f569ec0228ffeff113edca": ["c7ace241009156d7111a148ecbda70e6dab30bb54dd652e3d8af3b57fbe65c67", "png"],
  "99ecb7d4a2deae9ac9039adc90e1aa404dfc49de8b9bb43176d1ed3ad152b393": ["e812d0f3bb8113b0e6cd02b3ba311a1bb9a3366c67774c32db82eceaa2490eb6", "png"],
  "e5e2d69c70bdb9640abd622790543d266dec52b7f750f7d17e5182573aad7512": ["60c87baaa1206db0b0504e08a1ea222a4b27f3f09307fb5caf4015e1213df6f7", "png"],
  "5a4aa4e31eb994145663a7672d3a02fed93112a55d36668601198506bf063d76": ["cc673a0a8534425e3efeb80505fd9d8beaee7fc62ca5a14d2b3572f9db27c5d3", "png"],
  "f81e326f2bab97861ee4ba96f364fd8c186e85c4db004d582d34ae32079d1c5c": ["bc99d23358d3d10915125073a703db349832f5cca169eb744ec9d4aa0663df6e", "png"],
  "4d8965264bb5295f52ce03993449cc8783174363e58aa8814ee582d20b70cfde": ["af740c4b2720bfbcd0bb4cbca696b090cc1cd1cd415baed93bec76f93e330a9d", "png"],
  "ed98775a395453cd9d9f6c9fca2e30e5090c338074a1c9dfea702935b8683b20": ["45872c6d03c889c9d20dc63fd353384e9c014fd4edff4d2c2242dcbf83d4a983", "png"],
  "e0cd20af18c1628b8675e0e638141ec84b305b8df2fe0306e348baa7488dc042": ["0f094f3e215232b03082af8882b862a08a6178e064468c538d98cdbe00e89179", "png"],
  "655040fb16c1130fdf7608a59a710f6f017c1e854b36e1a9f070a244c098c789": ["ec91516709b0240dd3a4c0efb034737061015b000a53d2e9b34567109340a8a0", "png"],
  "a95215f6358d255e57a8c5b67f50a905166903f312cd27471a02d055394e3dd2": ["b175983e462d79e4b05bbabf04bfa289ee9578d322e463dff5a3ece4879ae21c", "png"],
  "90a9318f2a6cd9a4004c85a3e1c5c99dcfd338eefc7c7a337318804780d0f39a": ["ccdcc654162430222ea878346a40c7fdc38fb35983a8524fc948ed27152b2759", "png"],
  "37f388d5fc64fd7985f9ae8cdaf9f6860150c915938a4ac3b0235f382bbbeb7c": ["b3afa2b183e80cb007f08bef29deb2fd9e3e739d0408977653160769041bfa53", "png"],
  "fd937282593b183640347dc928a4552cff565496039801a128ade7ec397d8464": ["cc90350ce783c49c39bd677b7d11d3185932ad92aad75290d40f194a4f225dc9", "png"],
  "f386f75d5d22078b045821dc068f1811ba6aeaf6c4192e0ec6bf714730713c4c": ["d1b0865f701b93c934d4a821abd31ad070dcf6b90a05722cf4f2d428450cefa9", "png"],
  "0865391e990bacd3c55d910b7e559589656cd3637ec79643682a5b5a68a21a30": ["ae74306cd2527c4444ff7ec10b8f46b5497094c746f6a31e5dbe572380da0b05", "png"],
  "f10bbcb59e99e132c8854b0f2efd7929ea512904024545576281ff1b678d0f46": ["ed40ec4ebe3d4372a217fdc45531e5b97bdc4587b0e9822296495d8536cb4669", "png"],
  "1ef92bfe33cb94e4db292be7fdd43f427adef70bcf0131e2519aaf3ebe872335": ["f7b6e5dea38fbe8b77d5540a399cff2f056bb74bf9f60fc9d0d80242a131fe25", "png"],
  "975f65d863c9d29f3acc47b2da9ba1abce6ac413b61f19220e70f0432aea7ff5": ["4aa65271f5d5bac780f588b52a6acbd8baabd32496021d6199319793c0ecff3c", "png"],
  "fd5c4ff20f7740f8be3a8c64dd329b790eb554ddcaaea69f3b1fd716880d8836": ["752242a9fb0d234f195fff2a8a242dfc89b25ace12731d7ccc0a5ce5a2f23036", "png"],
  "57237ee4b470cd6133313bc8f064ed08277ef2d69c7d5eaf6626d665aaad2d62": ["83ebdfd65bf428b7b18fc5dd297f887ee2fcb99cedb022dda5b2ba01f6be4f75", "png"],
  "685a9bfd1722b0dd6ea22ad48be8ffbb6cc1d730bb309aaa5e713ba85174768e": ["911ef171f14ced874fd39ac0ba019718a64b3b8f5abacc4adfe6ac03abfca380", "webp"],
  "0acf3a676c3e2d77f90d630ec3d72f71fe50cf9affa809806be5c7942dd5fa3f": ["71d99fa7cd64ae0b770e609ef19332c79af354f0e558fd2b681d5da05e0b7e49", "webp"],
  "d846caf24bbf01d7145bb1af7ce16585dd342643dc35feb7a4c4901e53033bc0": ["8fc310c6a3e62acbbaddc25fc702d865042319cfcef518cda521171126ff337d", "jpeg"],
  "4207949398be78134cf4f7071c45accc9d9fc67de50fbcf847010bf3fd94b5ca": ["d5bdd636fde1e14326df425d7202305a80df4cbea11a88f2f53b7075851a06a0", "jpeg"],
  "e9e5e92d2265e572da5f3c929ff2ec4b5bcb15d9d86697831974fe910d0d8a43": ["94c739bad3ebdac2f127c39497c6e890d4e7d9b6f32c8e6728fd475310db37a9", "jpeg"],
  "31cc74352343975dedf26a7f96632742e602e79cfd50a0089ffb977a620619c2": ["90c028003acd558332a8522211c24575da1f66745d2ad510c249f3c2957a4c4e", "jpeg"],
  "f1cd1d6972992510e2c6fa8a41a26abc848635fd5c7ebfec743c2e6db15a8ba6": ["0923ddfeb08cb6cf92a2d99a0c041e56c7aa728881c400d9fe2b6b21c54618ed", "jpeg"],
  "e152b8d9d73060a6da24afaf93c0e9ec85259e5c66590f99f95714da03966cd3": ["76aa0159504ce6ae10d74a4b0ca6357a4cf75b95027a6d33366e07182d5fb087", "jpeg"],
  "27a221aa6c9bbc361a5b6ab6601dd9caefc2df6019583d965128b821b88849dc": ["4ee494cf3caa4fa6264aaa3d9dc025f5fcc466c29ac28352763731512fff8f21", "jpeg"],
  "a85875e1f65c8eb4ac3ab06a14649b1e6b0015b1f6c124a77c0730841a8171da": ["95eb820bca2826ebf18db5a164cdb875b83a1cc4025673e7e727a494a46f950d", "jpeg"],
  "fe4f16057b053669a506727c498a48384167dbc5498315195f95271a1f3a853c": ["561215b2dc85a30cb137f3ed01b0d7300ca61c69f05bd38eee32ffcb9c5d96df", "jpeg"],
  "f299c92b69b0d38048fe4783c083aef408c563aed3b570fc2db4276ddd2c007a": ["95a6977f03fa36e80efa12e8b550595685c3190598370c0d9763269e5f0c9b66", "jpeg"],
  "44ea2e20177f0dcfd62452262eaa309565c06f7ed10936ceb7bf713360b7780b": ["934dfddabf4644a1df1f0afac265b06a8d8597ecc0888db1a852b8af72b97fc2", "png"],
  "211b1f3fb5c9300063ae81fc93ff3cf4a4768ce59edef71f401172d9f0d7b7ce": ["07fcd58692a7e83fe59b006883c9eac8bd946700b0811fde1b9f83852deb20d3", "png"],
  "c32121ef51333b4c465117e5be95c5f77cbf1605d1ecb5baa6233f86377d0297": ["7725d018798d5165b89932a7e0f175c2dff0d6a83d80a00cca3c16fce4bae63b", "webp"],
  "08f35966c19c4a109d01ae64cfb862a87f7bedd73c462078d2b0008e14646c23": ["6b0a96a8d0e36284413862f1143734563c2ae91f4a6e5b8e2cc0d1181a545664", "png"],
  "b5bed0f1061af63dda8dc646cd7f130df59e6bc4ca7e9032f9eafdda18fd0f6a": ["0b158eb2b5c6a861e93ce37d840851d7552663c38d3506ff570645c797a1411d", "png"],
  "ebebe66459251d6a41a6f009838dc57743fd5a45fa1a263dcb21556618285ffa": ["8568e8664c6f34f1cb53fa543b08b6365a8473f14aade3c28887eddebdcd0cd5", "png"],
  "50e3aa6e880a566afff819e803b2e04d2cb76ca7236753935ac4d24e4d77ad83": ["f6dc80daab130631fc64fc49aefd42a18560e603ed91f7f28b13e8da17f4daf0", "png"],
  "ded122f7eefef20f1bd22a105245aba101b4b8741fc7dc1df885722ce718aac4": ["47ced79cba010108d31b47ffd64d020bb88e3cc6834cbe450f86001c38348d42", "png"],
  "d768c9f9dea555e1199c17fc69273e35a11002bc392e4ac65b20dfb6760de199": ["fa53524de548b11bc98a1a8575562209936a9b2d8d0fb197a8dcd970ca0d611f", "png"],
  "2f2290a8e2134c412f711d052e89dab549c63dea0c42719da621d18471877dd2": ["570700e0321069f8d19ab7d4851e0656326500499df43c62ec85e1d84ecc4088", "png"],
  "499829408c7118bc3ced524a28723a3de49c66572e4ae82167f05ea770af0bec": ["bc45d2864f57eaea0da3cde4ec66005eb3755e4f8817b184aeb09ba4fe0dda45", "png"],
  "5e642824e3449308e0b9276c5763c06c6c9a3534c345aabf24ab6c19fe1dded8": ["d499a3dcb7e2e9d3d85625bee5bfce344dc36475b26cd3e1f97ece0b60abec8e", "png"],
  "7ac7ab1c46c9a838eeb3b31e1a611d5201e015a844cc99e4eea6390548fb21fe": ["6b459275360ea1ea7b7475ab33879e839995d36df31f4ff18d470340659a7b13", "png"],
  "7af0e8c44d17e3fb1dd4a68350ebe0fe918a2eb4c0f5f8e7961a9881f2f6a2e6": ["b6dcda9dbbe86a8a9e59f7fbdbdfb0fa332f47091d5bd57924dbd56cc591bf4b", "png"],
  "969ea395985a73ee27aeeddf4965ad6009f4da7fd6a71c632dbae20881d07bd0": ["0ff3983072c022e0860bd5e587c2c6ae2e2066e7f6fbe14069f72207c034a6e7", "png"],
  "b0b628531782acc9b862146af5a8b25337fb54d685e0c7cb0ff42c654748440d": ["fc1f7cc3c10f3ceb2780829e99eb6f352adcd5d4344a2789893c9b33b904743e", "png"],
  "f32700547e6a2862ed4811756ae42d80b800c384f7e40952fe7275d5e2a808a2": ["13bfb93d67cd709483ee307b0e697b0e56f24da8fd3adc0165bfa3b31ea68dde", "jpeg"],
  "41dc8d90fac864f83c8c789da64d6174724ce86ef57cc43bedbb6c46158f2aca": ["e6c352a29780c1bca5f835ac30964e00ae08ec0163116cf01d34a4eed93a3c83", "png"],
  "f9e3b5ed333d599c502839719db05ba19db0629249511a5996f15e22008fd1dc": ["8e92b7d2e49dce8b43a7c4462a75ce611081fee3921023372474c067a7507690", "png"],
  "395d8c29629f4814431558b1de70176e3636381d205d80e01f7bd56b881815dd": ["c95f37a7efcd76afd369b965d07564d5b51ae322a5800344de17adf3cf1e97c6", "png"],
  "89cc49230ea3bdb761a598dcede5cdb83df35a8280629be453b4129c5493e8e8": ["4c343132c768355d27fe320e0104d1a2f6f704efc9e403039424b4d4b65e1a12", "png"],
  "4da3cf3e81b07c97f1b2aee8cffc16ce25a7892b5364a8f444b4a584eb35f530": ["2dcce590c38cf6209adebef45e6806b3af5f7a3aa15619f50032cb889eca0fff", "webp"],
  "85ec0022e29ec67f298ad2f2995d099769d9a554d84d5414513c10800d7e8cd6": ["18ea3f2ad534e8361f038a67d590f461998de613aa2c034712c2a16abb0c9503", "png"],
  "8b88ec3d4a9d94e6b24a150f911265e6b106073b0d13be478478fd04c91a8f2a": ["34f658dbe56c52895bacdc9dd81faf72fb68cde8c05b3177d0f29dae5a0c8d6c", "jpeg"],
  "3d3c655247b3be6eb04eef777e757e2a2b09db77b5ce2bcbfb9839916229dc5e": ["018c94e860e18ae8498b41e42afb92c8afe1799bb97b8935fc5327090a424eca", "png"],
  "0737f9f5fa7f7b294b1d8083e6d3ecc43f3bf0b34ca87a75132ee95bd9cd00b7": ["b352e9d83fd27bd77da1e92c94d26ef5da8fe74e4467409ecb0ef9b4ee47036a", "png"],
  "f68909232f73ecf805a5ceb4c05046f7b04e460e2417a47d171c72ce94a81394": ["2127d074927acb2c7ea300987a8fe34d0c6f375876e235a6da24c16f5591c307", "webp"],
  "9cfe07be58ff4af8a44b0588595be45573c6a57292598989d53428b95c0cbf1c": ["81df839215bdc4cb1b1a3a8753bfc6cfd98306047a46fa8ddcb0f2badcf1f765", "webp"],
  "da3e3c743331914a101f1d15f6d463deb9a955191e6f35ab41c36254300290fe": ["9de91286d6b7c87011d7cf74bce37260f9df7ec2afbd0f88733961066cce3960", "webp"],
  "58bbcdd06f0898680d7f7fe97ebbd430e53f365f8c75d54d388435aa57b43fcf": ["e82b1919aff688c1ae48743fde6a54ecbc563ee960147df60e59577af4020710", "webp"],
  "c2b0a2e2bee893c3cbaa6ad91174ce5e4441709643aea43fe699e80ecb662c89": ["7966d301aabb08f0658ffb0ce2ffbf304ff9b1b7bc873782405d2038158812bb", "webp"],
  "339f37617adddf746ea3f0ea09c4fb145d2a6ad717d3d6b67ba835370dc8af8f": ["ca5a8d4ac6b2ff034c34ace610f1eb6a86a622c112cd2fe73d85d4fa17d8e219", "webp"],
  "f631500fec979f3fb2b3ef9a7d532a3a89c9c1d13265f5a4b84f0cc801808cc7": ["1516092331000b597b6fbf8249c92e9cde545dcfb5167a0c1bc58dae2e45b3cf", "webp"],
  "5bad9891627a92f554b45d0b829a7d018a2296f53a70494dc691e5a2af71170f": ["9ff07ebc03163ce085a20303f8650c43b3a8fb278b780cd96c6db542c54ecb00", "png"],
  "9314d5232cddc333fc8bc6cf2424cefedbd6bd7dac591941a289cc976093752f": ["de9c25fa7cbfe525c3fcdf3a01f48ad61800426c220924a7cbd682f6a9ed3fec", "png"],
  "32cbdb814d446946e7ec3db3fc32e3851d64d484224631de9324c91ba8149917": ["9f6ad54e9d3144c1de38dcd4143483d7179a893e1d3899b5b5b173970d43c2ee", "png"],
  "4b316e2c66db0eb797b7fe64873db4ddd1080006c226a65262a5d5ba40f3deb1": ["a3f3c2e8ca075c9d50b8bc1887d16d12555778e416c41268b1cdaa5afd534c66", "png"],
  "138fe9573c9a1be5ebe7350d06c2fd2ced82f8bdf404241340da45eada650947": ["79a4f818d34a115cdacd039049b942ba772a25af476d2760798a02b4355fffed", "jpeg"],
  "86801c90dd1a69b6ddf17cec20dad215460202b87e85e33ebd7d89ada410f315": ["dbfddb060299da8bcd1b4277572140b34d8c16b05ebdd32fe2ef90664d8e3d9e", "png"],
  "363ff9dd4c22260b3435f7f9708cde989b1dc022acbab445f3aa1143b342e691": ["b40ed3451bb5a45b07c54f19b76719b1206878e01428e813f99dc24345c00a3f", "png"],
  "2cadd8ab84e209713cb2658a817e6c1e0efeb2f74804ad3147779abea1023097": ["900d03bec7cc3925bb4415abe9620f5c7b98c4ae67a02d5c14f9b18c04098a0d", "png"],
  "8f06335691e4bb9dfd369668daa61595eeb948b2afb33ecbb7589c5b6bb67d4a": ["2ce41c19a7695eea1b3dfd6fb4120976a4dce2165d168491f5a0c690fff0f455", "png"],
  "99bf3e930a11a9ad89fb426e33bc6109c5b13644608b44ec8ae28b9a94b7e239": ["673620b34592400a36d5375e7c81f1ad02a9b8415bd788fa36792dc735a4c6bc", "png"],
  "7b521c57c648266e6d7ab6a44454b76cb4bc96703f011f206053bda07633a540": ["636b46e72c7b40a4cd81f2c2ba90c31539fbd1268edea62a554e2ed0ba304142", "png"],
  "0125323560cf5d7cdfd5adeb1a42703c9c6d84b2e571107f8b549b45c5601af8": ["b6dae3116241d8f47ae7c5080371a34533ad47865f7107cdf6b59f6854175eca", "png"],
  "d0744e5b4ea5551865083ec5acc9ce618774c23ca1fbee69ab78443e08f93df9": ["dc576906667b819d4bcb4001007f3d5f7872b7d7cca11f5fed62d458f8112613", "png"],
  "8552f9cbefce9b897e0c70d921f359bf98c3101dec7c889e52a68edc6bc55806": ["9fa49434d288ded535a19a7cbdae1a640e1a98982d4605fa6a01ffbf3ed85f44", "png"],
  "acaf6413e0790627b36678f207eb9d3e43425933024c8d545d0155213ad94745": ["feadc6dcde8858efb01331be92386f653c2572704f1c42eaff3f6a8d37b1885c", "png"],
  "72efa26f29e13fdacd4e8f91664ed563aa80a4c4309b47d4f44ab161f67dfb69": ["0f27d61f6a9cbcf6d5191094e774468fdaa9442f185902f7df05eae2e8b50ee3", "png"],
  "4bdb53f7629c300ca8fa5026e9638026dade0c108eb64635223adaad7a0a2d7b": ["f4912296fc603b212eec9568838238a496beccbb288532cf9216054c8808cdbb", "png"],
  "ae02cd22505b576a0f0ef09ed7850fa751efbb6b6e737b1e1c913eec6e1cc24c": ["22850b1f41facd9318fa38ba1806761e8245ab923c78a1a5f33c85e9d9f191d5", "png"],
  "de8ecb6b6854859a5299de0093b3fb70eb5419e12bd21c84fa1527af173c9e5a": ["16b3e97694931445760d740e9d9b0c35f5419bbd4cf803c44eaf6ea1b68074c1", "png"],
  "d45e58df1b3c8098b5dc3c23c7148ade5d0b5fdeb5ae9159dd60927422a9b9fc": ["d87eec5f19114982060d74b15a73dd1af99dfad1baa27343484bead60376355e", "png"],
  "8d0e85c793777960882b159830044af3a6d7875250c0d549068395c93a88c9a2": ["e65ce74fd5e6d7094042f663f0581fb45153948490b826a3fed152c727ae5e25", "png"],
  "34894c1d0bbf8f69c5b211a82c54ba8355c327713f1dc6049803ea90e994a0a5": ["16ab099b313fc23901a81eef350bcf5475aa9b9248f80a1bde642f725a893eb6", "png"],
  "e23dff2a6276960828e9aa7545711455a6c6173d96e15038d506f69b9d0ecb3f": ["44ce2bd6911accde8fefd116d87bf4feb9b62e6d410d70a0245c0b4357bcd2af", "png"],
  "c9dd85264a2842e67fedb5534a6c026b24f640a4f76e8b5e3c73985d55d3ba6d": ["b02e0aac9cb1a5eb4c0caf33099de8b89f2af085f6e61a90f9c782bfc83769ca", "png"],
  "7a282120cb1833cb8d23ab27518900cd23c01c1e52817640291f762d02826dec": ["66b6757351a5cd5fa6e8116c819ed4ff642e461322dc6b1f14322c8abb19f5e8", "webp"],
  "38891ff7a942fbb41216af9dcff49c623dfd18a39f6c5cfbd7ec19c88f21bc47": ["d9ae876740ae95b01349ef04f93c93478776a8d14a922caf1e6a0b0576f77ddc", "webp"],
  "1a71c6f087ad410ac01c9be3501e0dccfb8b5018d5349ec4908a7b68f13f65c5": ["2b30e065c5e5deb57a965b2d55d14e63d0d2ad1b68ad2ad5551208f167bca241", "png"],
  "0023d5136541ab8be5f3a5477c848b4fcb78c9cc32711cf3d70cf7304f348d07": ["8bef9aa47c3aae0304399b7407879ce8e74f1733ab40084f16a077d8d3021f54", "png"],
  "a10f63d6635754eead545e3cb6284ebbb558ff6db0ec4fed31ea332753b6e745": ["b7fa78557a7a18a32680fb28d8d5b1972e31c83f635cc9523bcfacf946e603a1", "png"],
  "f2ff85d2cfc1cd9ffc492367942fa0743549c6ad7ebbbd4c8fde40933f1da929": ["a483db489f459146f04fcf0b68bee6efa38a5ded9f7a5c93ad9d5c5950ec256b", "png"],
  "c5c7f159d3282637f1d0e729cba1007ffabd64cd55d8f794e885ceacb6f51ca1": ["ca89ca75150e291d3ba8c89e599b01ad515ad8a3b02dbaff3ecaea8110d81ec5", "png"],
  "5fbdc1fafa571f208dfd7d8f6e8b9aac10008326b53c6009e25246c836db00ef": ["f1ac1ebfc437d3d96b5850ebdf8852eb4686802b621785f1328187c33b3299fb", "png"],
  "d92b4ae4dab98b579ecd8640684dc6845221440dd9cbb5560a7299b62512ec47": ["f4f23002640fee159b8db1fc099276ea31de6cf60383f0ba7e6d3a9a23d7b5c4", "png"],
  "76168f62f8d2eccc3fc4ef7f65ff681005975f278938094acfa73a66cded4d05": ["290ab997d2fb4fa7e519b1fc6dac966709db38f9d620aadd0fe8ccb6887be722", "png"],
  "57f56699df85ee321f7bfa9edc897db9bfa47689cac0b255fe46532b6f81b941": ["1dde2ca78437f20308005d6e320a579307866e139bbf4de5d33265a5984a281a", "png"],
  "3962431ea97bd74679e1ecd48baac050d2bbaf2f81c0dffa28f7e413ed2afbdb": ["db54fa8bc64e098da9d1e075ce1bb7a28d86495cc6fa9806c5a0fdb206926e18", "png"],
  "bc16c5b81881c96e5685d49fc64541f40818788c8bff1eee69fb705da05962f1": ["23545cb9f2a49b8f9e88efe292c534fce2f7639e467456c89a636d7b2229b58b", "png"],
  "1f2cafac4e097dbcb8242bac14718bb570d9c6636e29071224ed8c6a17840bda": ["926ce6b227af67739ddbc64311c11e8a981d3c971e6fb4fa68f25c063d41996e", "webp"],
  "4d474d4139c3051d70076fabe9ac6c50906531dc6b16e1965cabc1adcc9118ff": ["c195b63371a987ac344db0144bb343a3c5a2495880574b9f870079a8211411b8", "webp"],
  "2ba2da0ff176707b7533209df18d1e1d4673cbafcc564b1b4fed36097ea0fbd5": ["7bc34422694ee93848e7fbd7a805b90eeb58c3a33f72b018494b518bcb1d6dee", "png"],
  "b9d39d246b1404801dce4338bd661b4cdbb425ffadd1c97b9cbc5ca41aeb3d3d": ["33a3d6bf3e388f73713fccece2b5c8c732866d0d30bf9e17566f5cdb63c250b9", "png"],
  "4ef40a4bc8e1e4a249b336900c9ba6592472b1af469e8009dd3e15d79be26938": ["a15d03a575bc1080467a5fbe1efadefa900bc36cdc2163f89e9a0cb8d6ba99f8", "png"],
  "261510264d9e66db29725ef24eb1ee34cee4db04ee047cf4f5585548835ec9a4": ["831c96339c81050e290b8a330d7f46fca710247e2f6cc87f4f89e66178096805", "png"],
  "a5121c5206fc16f1f9e817933b13c6114f59a10777549c013d24dccdc919c8c7": ["b8920b1ab991581c7c157ba12ff3b817cbe3444a3c75ef493869b2b00fe6e894", "png"],
  "b079a50ee1470e182eefbe4872a2b36d4aa070eac2fe7da6581cfe153b223617": ["97a1012c9bd462e175d5ecdcae1ef22d1293f42e89572240cc78643f37419582", "webp"],
  "7b4ad859215b2332ef10f7477b4e53e3f41ceeb3f77332f4a11d2d6e2eba0c20": ["a179794f068dc404e6a9399fc0e7ba5641ed547fce42bba83b8feb34627e4bf1", "webp"],
  "720da4cdc1d756c852bbc637a92b1f60e3e5f7c940cddfe3b20ae6806f4ae960": ["2dbceef9156a7ddfae53fd7e18b0610c3c047902b57c0917f1b1956dc19b5c70", "png"],
  "9f180ce2f485d19e1bdde66e84cddfa6ecafc7c436eba06f33d233f891e1c9f2": ["a314a86e4804447a64391f9f0e0682a7b716c270adc63f005777eb2c66898243", "webp"],
  "453782b6163c38e343fb1c2479d461117c862c4a2928d0d20d4864e625410b0f": ["2c61ff6b20d9c7ec3e5738a985a09158b911204ffcf83490c14dae3b117ceaa1", "webp"],
  "1be72b1c13b74e1851edbcb9700c48e8c2d51d4fe4c08e46970485841aa06bbf": ["879782d558808a919b4dde2b69f5934ef7c185e131cb4819f2e565cfef6ed445", "webp"],
  "78b895a78e4f4c085c9724de02a60ea71d4e21c949a4b9b4d965d644e346d965": ["923aee710763f10cf2558e322015fd458b97cd97bb7e6ef9e175e32300e51182", "png"],
  "6d646054589ccf2a1809cee3fd320c7cd93a45770b9d130da92c03b491fea0c9": ["7f5defaf81579c5a4a5e27c99e0b10052a0cf8d70e4df7f6f1eb128186eaa070", "png"],
  "3fa86997924174e286663e76b7ad5a8d185d755bcccd8c667b5a47e6859c60f2": ["c428681c4ebbd51ef17efb0d001c750cfb0b55afa2ae96912af7211c7518c198", "png"],
  "c66d103ec54ef2324fcab2feb5c4d67e82aee6a318c0070cc286a3d85d1267b7": ["ad82c92ee88f1a71943cdafa468efe22f8380ca4a5eb70282c030d3a5966ae93", "png"],
  "9d56245c7ecca47f7a5b41243a27c05f2ff93d5af6508d3ef8edfc8777f50f9f": ["8ac3db8f13aea342e85582a32d0de6b4e54cdd12d11870dc97c3c82eff9303d0", "png"],
  "b4086f67cbf013e2138ab2a8ec2066549a88434e3227912a922a420a91b9ac9e": ["7ce6ae590825378c791e83634c2123497e382578e6064bd371dadae26a7d292d", "png"],
  "d701f246fdf79c5790c39188abc860c2a5cb34147df76923967b887f6859eac9": ["39c32ef20f6cab69e7b03de1a74461620c4d8d8105c5eccf0db8340cb3d30748", "png"],
  "b4b363a5748176af50c47edbfbad1eb9aa92e044d50c3d31dd77314f2b29393d": ["e086cd0230a0f329ad2b37f3a33b4b5ca8311b695f8bf69325a7ac56d18cee2b", "png"],
  "b0ea10f8ba6a2e95d8788cc24094fccdfb297a562143fcb3df89c96ad2e9e316": ["8c9ecca53adb578a0df36ebfd48b96b244c47e7c246d6db5753c85f1d83b328f", "png"],
  "ce714d8d9a43a2dcc6f13f00c7a6d5c8c35d3ae339b12bb5ad8dc04a4dc507d8": ["3e5ca1da7b93b6b2b651ff1250f00c418d9dc37ba4d0e3a2d4bcc480b31b2e34", "png"],
  "cc004e0517d58c2e41972f16cc44107c7f0a16e0af9a087d4c70ff83553b3ad4": ["d9df45bcc4600963608c4bf402fd0e57d473dac265951d5ae6390d7c47f4e3b1", "png"],
  "987cf9cb733e52e46323440cfb1176c770bc7a3a9fd2121891b1c6bc753ea745": ["622be99ad9fc174d0091339ebb577f102cec2c4697cdfcdc276719fd4e66a3b2", "png"],
  "7cf24dd864a889e52115d30f2f946bf55fcd6cad5f39720b0b70cb89c1410320": ["cd6e6cd06c99ffe384b935382580a2c517f851f4749f63409666572a04cf4838", "png"],
  "d7dcc307d35b5ffd9fdf852eb9435e532436675d8358b2b815898db20aee31f0": ["4de296654ba5fc7a79c8f86cdbefd70dccbea38b71792df719e07bba0f2646cc", "png"],
  "a8c63edde19e29170a22ca4c8b20cb417ff9231614638f11ca3e0c363f51df84": ["f0cfe5d488771b805863519a21879c0e44ea5e838137f7d3bab8f3921ede9d93", "png"],
  "87a42cb9e5eae6bf49b29ef873bbc1e7cf92f490bdaac0b7067bfeaa990ceadc": ["aacf2da5a3025e97170471d33745e17d8bd7faf9702c8176da595a6a694a629b", "png"],
  "810eed25981b166392e61af9e4ba3bb45f228a31e77a2a2107e25930401c77d9": ["427430285ed4584679213fc60aef42c1a4619525e7c34c519fde11095c757e0e", "png"],
  "6218be598d0054f884213b5f6dfba7ac9ea853005fd956f89d33df61907848fd": ["4c87071b7822fbd8a368970cd3394c42a952d4fa23f866405c2fc1e7b722a607", "png"],
  "fcf8b121622e10146ecb15894d86c84d54da18da8f8c78be0c102b3d5dcefc74": ["157e4daad21bd3c427bbd850c1a462dd69d487736e87213de726791be722034f", "png"],
  "e48fd4189c8a40711da345c6fd70f4cee9328de9fdde631e41084352f626683c": ["395bef977a703bbb9801ac1d85641dbc25f719044db534df6a47346be773a747", "png"],
  "c45e3541dc424b6fcef0e033f4efa2972934f4dba600ab6d18c39a0823c646fc": ["a404a1e69562a59c13f1962ac46d8594c09981d514f73046b423148562056358", "png"],
  "a35735bf2a3d857f6b16fb80ef4240f8df0f6ca98a72722cbf26e92a7f7b34c3": ["6d3d0dcf7784e71d67d8e96dab086830859ca07215783e82edb0c5018b1813ca", "png"],
  "2ad6375dbef6235dfd2f3236dd29ea10d372af64b51a9f52d9e46edba4f5f67d": ["e54b5e0af2869cd5e2ff01d8642ac209548363f73eb885d39efc0516fc542be8", "png"],
  "a3e62bf241c4289892f035525fa0a5cd8392a4562d58d4d1093788ba41cb3665": ["217f2581e7d94200cf45085fa6557168937262fc27008a9fb3c2c25f3fe7516f", "png"],
  "8b8c34ac10a2ada817edb64fd6930556944390660a9ab7042794555637059c04": ["baa5fb813badce24abb5cdc103d1878d1793aa60cdaf4a10929bb03189ab4c6e", "png"],
  "85be918c3e3e2285c02dbecdc452310c3ebe4432e133c7a3046f099070b14d0a": ["a656af70db008ec7a6796be3ef85897d402db9e56b530de9a7a5857e9daff2ac", "png"],
  "7d59361f6701d24908b8976240543ed493cee7e10b9823bcae92b06bea7a7816": ["c0723f0dbef2b3a8d8c68a510fc6c8f613a340e44452b32800f174ee7177bce0", "png"],
  "e4d771620bfce2a9bddff372bd3da5200afffb8aa7bf004de5f286c353be3fc3": ["8d5c01eae63628cb70607c959644d572b5d1b6961d6aed28cbd83445d4cfc503", "png"],
  "0aea891e6e464b661ad9b6585eae44684d688276df13f4b322a8d1bf5e52ea4f": ["8ff2b8d323b4de04195f0271f37b5ef26023169b18d7508829254f4626edcb56", "png"],
  "5c4e28f7c52f6155f30724b1ae96e6575a847799e3bd25af3f2723dba35e21d3": ["18c2195a65f89201017d6a68e1c9763ae8123b6b6f5c501a4f4b34f5aa86c1c7", "png"],
  "85c09b1a949a73a73d7aec1e5d2f2c0641a8d50a3f77177adb4541b265c2374c": ["3e45c637b42ba7a54f98fbefc07de469c73fc24afd07455ededc437ecc8c621e", "png"],
  "53c94460cdcebeea319cf88e3bfab60fad175cfd42af4a68c34eb3d4432ddeb7": ["6bb7a03f1ed9f90251bc7501b6912b6938f60505d2b0c3371ed9af6badf3e0ad", "png"],
  "eb6605aa0ed863e64620b6eb9a69c7e6b5de627c44056d32fe8fbc95d8f5aebd": ["4bd942ee66841d59a2d8aa9ccb01ee3e1eb0bfd61e34b2fe5d3ce1494fe79f4a", "png"],
  "0122f82e564231aa923efa955e590690a7df929a70d3a3fe395c492bedcb53fa": ["bb37daf10fda6dec33b745118ab3a2ca9d54fc6804a13adcf049ac0c7ac0c6cb", "png"],
  "e93125e93ddfa8a0c0873c819dbd25316847af9412d965f7b74f799990217b3c": ["6269065ab0d2d355c4066a4f18dd5d609c291d47c6b34d7bb50365f90249454b", "png"],
  "e2900443f896c01a6f81ae8e83f56f17e9778deb11b3d340162eedc75ef2d34d": ["f314d5df8ad5debcb79da9fddfb988c764fcc1b9619cd1ad611ea9fd8a4e2ffc", "png"],
  "99aeee660e9d42b88d9d24a9eff1866814630bda2d481d9847fcd3da2968d47b": ["b0bc9d59d76b139c935d52ed1122a3c5a0481394b04689f2bf3ca9db9d1a57b5", "png"],
  "a8506c43744a556c764c76e4acee4207c608b59b5d94baf4e3bb7d7dce41080e": ["315ed5e5664d9feb0c4ab5e50d46b80389d429f8ddc1d6b4b8a8dd04c65f9fe8", "png"],
  "4319e8f7f5f8feea43d0ceba440d80b6bb3a56bac18b3dc8e51faade1342bac5": ["fd770b6e336b80ddd1f098f95a52d577e8ea027862909f384cc95bfbc5a931b9", "png"],
  "a8d40a424946569614d8814438883ebbd5e2ece49c06c8b1d767edba1c602588": ["8bb3d969b0fd9d73c1d93b81700d2f50380783105161a648fd8558e629150866", "png"],
  "164886578fae28b77c84fe0da86c74ca3b63c5f5aa18cbff5470653da2432f02": ["c243c8ddab9ff198f64444116caac3242c2f2edd8a22279267d903e443be7e88", "png"],
  "a322eb956af5388b8fced5a060d5322f953e0528d0b64c4bdb6ea1cb0796963a": ["942a368b29ed252f23c4ff3d5478d1322953ba54689e44f094eb41a0399c37a7", "png"],
  "d85292ea31116408b8f118c5dedf09e888a3c40fdfe2ec5a04488529eddb6abf": ["1bf3ef4f3eb1f941986b7599930c3d7fc4747da187575bccedaea2f953abe4ca", "webp"],
  "8ca8f34229d975e16f5c2a9f61fa7b949a03349ffa9ffb44b65eca24fcd64744": ["27854d169edbbebb66d2c22d946f2a92fe57373db98729a137bfb9a45f53308c", "webp"],
  "e8c754b428942b3e0698b8d6b08bb0ca59ad2420f666da6445956fe9c7363f56": ["e49e2fbf4843174cfff59963074ab6d908dffe8d72a62d8da935ffc28c60d731", "webp"],
  "8f22dcfd91f2939042dcb52bb545a6e2b3df4380ff571a3c2d573995074ebbf0": ["04d485d13c310a799014ba8b68816d89b5906ac7eab49a9eb6f812963b1ce5b3", "png"],
  "bbf254f7d6a3a1aa81c9ba42b78e763cab187dc63caa1cce244f489905eb2cb0": ["681ea8a49b6bbed014965bed05475847458ef2e88503458deedeed028a1f9017", "png"],
  "1b9388a1bbf1084d492cf839c17936e41a907d78fd754ba68bc7862291c11f30": ["468c930a2998ee1ae46b8da805826b98942af8cd52e2ab3431e890713d56e009", "png"],
  "a6b9fa751dec550a2166b3e85f2ed4fae8ad2819bb5c0bb135f46fb3eb01500c": ["be34c0ee0f942482de14bf25b7acd45fb71b64cfc85064436241fd10d47bbb31", "png"],
  "71c64df0a76c16053a6433db5037271e76fad021d3f8dcc2370e020ab5a39470": ["954bd1b1deb27a904144224747c55ff7ff07e08bbcfaf3abdeecdfff67be8fb7", "png"],
  "cc1371c29e6082778850395105c9d14293d77d47958f51e152558c53e3690dc8": ["d0ab83f6f1864e99ea9ef94610ed5b86dc659eca3f2578bd5a4bdeace5325a8c", "png"],
  "573e0da536e82f9ae9296d6653e5f505411131f6139136cf4e04f52dd24f68a1": ["35fa74981cafb49aae520a7ed6b33c4e6171f9b004dcca20a37493025da17291", "png"],
  "a782621455948dc11d09a0c6de46f55ea390fb59a8e890561e0a7298a49d6e71": ["b4e33e8107df81a604b49729bd0e400a8d92f2455b9072a77574e9acde9c1d1b", "png"],
  "72d389b45cea678267123e36ad17165fb239490eaa4c054a656eda0c01950b42": ["90e080ca05f7eb0b4625f7f9e0b9db318a29f4dc120791d6ce17a1dcea769e2c", "png"],
  "c4caa3961bcf242aec2399bdecae2661febb8171f4976976bb0983e7f9b79965": ["2a8e52333691c99ca9a2514d8285113e0a2dfcf68170afd2decfb3be7f38bc75", "png"],
  "17b3ec4002df3c7bee39ac31d5a7c2c54bf4ec022823e264fef653103aceeb4f": ["847f6a9fee1d978cfb16cde44941f230d4f46e9889011aa7af0c7db829deee31", "png"],
  "b191b56b3538fc2109410834844fad3dbd853c6d0635219f5931d110991a0040": ["67761ef71bb7a0e2e8ca97dcf9dd01be18471f2c554ffb18a91821ad69932188", "png"],
  "6ddb9ff0e7af28ba05bd5f75a40346ba339861dc38b35e17fa69b4367bc406a4": ["c804c4811161377cef052aced9b93fbf59428e0827964c4b1b3850cb31c3c449", "png"],
  "8da05c6194b35fff476670aa7af33d03b262aac909ec80c6611b833d692dafd3": ["ead8ceb82ae665eeb52d50309d222ce98808f525aee15700a784116b3acfe173", "png"],
  "13fbb05d79bb24e6765588d0863e47000340bf16cdc9bd32712893934ee5606d": ["4c547439e5728cd55a30e67ed7f7de8087aee479077ea2aad5452698f9fc8fee", "png"],
  "b0046b52cc10e12f6ef0ba6a39dd15915061b15cc0ffd27967b29796558661e5": ["469c64cced76cf2aef5c31714498ff72cd0bbfa3414f9e776f3e2b4714e33836", "png"],
  "a7d77d2855df02cd0fc6a702706db06420f3e13df0dc8d6a1de6e7fd0d7864ca": ["d17d6e79a1d8e310d3b2d88a58e705e2e8fac8ce0627d343b000c3bc5c5fec30", "png"],
  "7ccea0b9eb5a77554635f709480fcd002bae4b8b424a6ac93fa9261c00126820": ["3a2331e393e55f4af613849a8c5ab0e62c5f92ecf99309ec79d52550c2993a15", "png"],
  "ac45c5cb6c58526c316affca61ef96e595ba3ef3d809323ce78da617e2c8c388": ["7b44a14bb3ee1d78f2ae73e70cdbb4d4406c888b8d6252eb071b9831f2dbcf14", "png"],
  "1220460febdc2f0cccfef5eb0f58b69ad301ac758a8e8db53a6b76ff53e6daa4": ["7de48d8763da64bc5343d50194f542db7fcb46b015cc7cc5bf028ec59cb2d25f", "png"]
}
```

</details>


### Validation record and remaining work

This edition was extracted into an empty folder and checked locally. Checks cover shell syntax, Python compilation, JSON, YAML and HCL parsing, Terraform formatting, workflow linting and Helm rendering against the upstream charts with simulated infrastructure outputs and image digests. These checks do not establish runtime behavior.

The local checks passed for 57 extracted files, four workflow definitions, 35 baseline Kubernetes objects and 29 additional objects. The latter used a sample security group ID and AMI alias for schema validation. The private reading-copy test matched 218 cached images. This checks local files and checksums, not future publisher availability.

AWS provider initialization with the backend disabled succeeded. Provider validation could not start its local plugin socket here. Run the provider validation and mock tests before any plan. No AWS accounts, infrastructure, GitHub runs, credentials, checkout orders, alert deliveries or recoveries were created or executed during authoring. The incident outputs and prices are examples. Keep any unverified gate open.
