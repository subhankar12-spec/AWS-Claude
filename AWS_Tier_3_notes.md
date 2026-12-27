# 1. Networking

## 1.1 Transit Gateway and central network design [Deep]

A Transit Gateway (TGW) is a regional router. Each VPC or VPN attaches to it once, which avoids a mesh of peering connections. VPC peering is not transitive; TGW routes between attachments as its route tables allow. You pay per attachment-hour and per GB processed.

### Route tables
- **Association:** the table TGW reads for traffic arriving from an attachment. Each attachment has one.
- **Propagation:** a table that an attachment advertises its routes into. It can be several.
- **VPC route tables:** you still add routes that point to the TGW yourself.
- **Route selection:** the longest prefix wins. For the same prefix, a static route beats a propagated one.
- **Blackhole route:** drops matching traffic.

### Segmentation

| TGW route table | Associated with | Contains routes to |
|---|---|---|
| Prod | Prod VPC | Shared |
| Non-prod | Non-prod VPC | Shared |
| Shared | Shared VPC | Prod and non-prod |

### Centralised egress
Spoke → TGW → egress VPC → NAT Gateway → internet gateway.

- Spoke TGW route tables need `0.0.0.0/0` pointing to the egress attachment.
- The egress VPC needs return routes to the spoke CIDRs via the TGW.
- Add blackhole routes for other spoke CIDRs, or traffic may cross environments through the egress VPC.

### Inspection and asymmetric routing
A stateful firewall must see both directions of a flow. Enable **appliance mode** on the inspection VPC attachment so both directions use the same Availability Zone.

### Lab
1. With Terraform, create prod, non-prod and shared VPCs with non-overlapping CIDRs.
2. Disable default association and propagation, then build the three route tables.
3. Confirm prod reaches shared but not non-prod.
4. Remove a propagation and diagnose it. Restore it, then remove a VPC return route.

```bash
aws ec2 describe-transit-gateway-attachments

aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id <tgw-rtb-id> \
  --filters Name=state,Values=active,blackhole
```

### Troubleshooting order
1. Source subnet route table
2. TGW route table associated with the source attachment
3. Destination VPC return route
4. Security groups and network ACLs
5. Attachment subnets in every Availability Zone that has workloads

## 1.2 PrivateLink and VPC endpoints [Working]

PrivateLink exposes one service privately, without connecting whole networks.

### Endpoint types

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | S3 and DynamoDB | Many AWS services and your own |
| How it works | Route table entry | Network interfaces in your subnets |
| Security group | No | Yes |
| Reachable from on-premises | No | Yes, over VPN or Direct Connect |
| Cost | No endpoint charge | Hourly and per GB |

### Your own service
Consumer → interface endpoint → PrivateLink → Network Load Balancer → application.

- The provider creates an endpoint service, sets allowed principals and can require acceptance.
- Only the consumer can start connections.
- VPC CIDRs may overlap.

### Access control
An endpoint policy limits what can pass through the endpoint. It grants nothing by itself: IAM and resource policies must also allow the request.

### Which to use
- **PrivateLink:** share a single service.
- **Peering:** connect a few VPCs fully.
- **TGW:** connect many VPCs and on-premises networks.

### Lab
1. Run a web server behind an internal NLB in the provider VPC.
2. Create the endpoint service and allow the consumer principal.
3. Create an interface endpoint in the consumer VPC, accept it and `curl` its DNS name.
4. Block the port in the endpoint security group and diagnose the timeout.

```bash
aws ec2 describe-vpc-endpoints
aws ec2 describe-vpc-endpoint-connections
```

### Common failures
- Security group does not allow the service port
- Private DNS is on but the VPC has DNS support or DNS hostnames disabled
- Connection still pending acceptance
- NLB targets unhealthy

## 1.3 Hybrid connectivity and DNS [Aware]

### VPN and Direct Connect

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Path | IPsec over the internet (typical) | Dedicated private link |
| Setup time | Short | Long, needs a provider or physical connection |
| Performance | Varies | Consistent |
| Encryption | Built in | Not by default (MACsec or VPN over it) |

- Each VPN connection has two tunnels. Configure both.
- **Customer Gateway** describes your on-premises device. The AWS side is a Virtual Private Gateway or a TGW.
- **BGP** exchanges routes and handles failover. Static routing is the simpler alternative.
- **Virtual interfaces:** private (VPCs), public (AWS public endpoints), transit (TGW through a Direct Connect Gateway).
- A common design is Direct Connect as primary with VPN as backup. Higher availability needs a second Direct Connect location.

### Route 53 Resolver

| Need | Component |
|---|---|
| On-premises resolves AWS private names | Inbound endpoint |
| AWS resolves on-premises names | Outbound endpoint and forwarding rule |

- Place endpoints in at least two Availability Zones and allow TCP and UDP port 53.
- Associate forwarding rules with each VPC that needs them; AWS RAM shares rules across accounts.
- Avoid loops: do not forward a domain on-premises if on-premises forwards it back.

### Exercise
Draw a design with two on-premises routers, Direct Connect, VPN backup, a TGW and both Resolver endpoints. Then explain what happens if Direct Connect or one DNS server fails.

---

# Lab solutions

**Status:** the Terraform passes a syntax parse only. It has not been validated against the AWS provider, planned or applied. Run `terraform validate` and `plan` first. These labs create billable resources, so destroy them when you finish.

Save each lab as `main.tf` in its own folder.

## Lab 1.1: Transit Gateway segmentation

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 5.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

locals {
  vpcs = {
    prod    = "10.10.0.0/16"
    nonprod = "10.20.0.0/16"
    shared  = "10.30.0.0/16"
  }
  # which attachments advertise into which TGW route table
  propagations = {
    prod_to_shared    = { from = "prod", into = "shared" }
    nonprod_to_shared = { from = "nonprod", into = "shared" }
    shared_to_prod    = { from = "shared", into = "prod" }
    shared_to_nonprod = { from = "shared", into = "nonprod" }
  }
}

data "aws_availability_zones" "az" {
  state = "available"
}

resource "aws_vpc" "this" {
  for_each             = local.vpcs
  cidr_block           = each.value
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = each.key }
}

resource "aws_subnet" "this" {
  for_each          = local.vpcs
  vpc_id            = aws_vpc.this[each.key].id
  cidr_block        = cidrsubnet(each.value, 8, 1)
  availability_zone = data.aws_availability_zones.az.names[0]
  tags              = { Name = each.key }
}

resource "aws_ec2_transit_gateway" "this" {
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
  tags                            = { Name = "lab-tgw" }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "this" {
  for_each           = local.vpcs
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  vpc_id             = aws_vpc.this[each.key].id
  subnet_ids         = [aws_subnet.this[each.key].id]

  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false
  tags                                            = { Name = each.key }
}

resource "aws_ec2_transit_gateway_route_table" "this" {
  for_each           = local.vpcs
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  tags               = { Name = each.key }
}

resource "aws_ec2_transit_gateway_route_table_association" "this" {
  for_each                       = local.vpcs
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.this[each.key].id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.this[each.key].id
}

resource "aws_ec2_transit_gateway_route_table_propagation" "this" {
  for_each                       = local.propagations
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.this[each.value.from].id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.this[each.value.into].id
}

resource "aws_route_table" "this" {
  for_each = local.vpcs
  vpc_id   = aws_vpc.this[each.key].id

  # send all lab ranges to the TGW; its route tables enforce isolation
  route {
    cidr_block         = "10.0.0.0/8"
    transit_gateway_id = aws_ec2_transit_gateway.this.id
  }

  tags       = { Name = each.key }
  depends_on = [aws_ec2_transit_gateway_vpc_attachment.this]
}

resource "aws_route_table_association" "this" {
  for_each       = local.vpcs
  subnet_id      = aws_subnet.this[each.key].id
  route_table_id = aws_route_table.this[each.key].id
}

# Reachability Analyzer paths, so connectivity is tested without EC2 instances
resource "aws_security_group" "probe" {
  for_each = local.vpcs
  vpc_id   = aws_vpc.this[each.key].id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_network_interface" "probe" {
  for_each        = local.vpcs
  subnet_id       = aws_subnet.this[each.key].id
  security_groups = [aws_security_group.probe[each.key].id]
  tags            = { Name = "probe-${each.key}" }
}

output "probe_eni_ids" {
  value = { for k, v in aws_network_interface.probe : k => v.id }
}
```

### Run and test
```bash
terraform init && terraform apply
terraform output probe_eni_ids

PATH_ID=$(aws ec2 create-network-insights-path --region ap-south-1 \
  --source <prod-eni> --destination <shared-eni> \
  --protocol tcp --destination-port 80 \
  --query NetworkInsightsPath.NetworkInsightsPathId --output text)

ANALYSIS_ID=$(aws ec2 start-network-insights-analysis --region ap-south-1 \
  --network-insights-path-id $PATH_ID \
  --query NetworkInsightsAnalysis.NetworkInsightsAnalysisId --output text)

# repeat until Status is succeeded, then read NetworkPathFound
aws ec2 describe-network-insights-analyses --region ap-south-1 \
  --network-insights-analysis-ids $ANALYSIS_ID
```

Reachability Analyzer charges per analysis. Delete analyses and paths before `terraform destroy`.

### Expected results

| Test | Path found |
|---|---|
| prod → shared | Yes |
| nonprod → shared | Yes |
| prod → nonprod | No: the prod TGW table has no route |

### Break and fix

| Break | What to expect | Fix |
|---|---|---|
| Remove `shared_to_prod` propagation | prod → shared fails at the TGW route table | Restore the entry |
| Remove the `route` block for all VPCs (set `route = []`) | Fails at the source VPC route table | Restore the block |
| Add `prod -> nonprod` propagations both ways | Isolation is lost | Remove them |

## Lab 1.2: PrivateLink

Both VPCs use `10.0.0.0/16` on purpose, to show that PrivateLink works with overlapping CIDRs.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 5.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

data "aws_availability_zones" "az" {
  state = "available"
}

data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

locals {
  az    = data.aws_availability_zones.az.names[0]
  cidrs = { provider = "10.0.0.0/16", consumer = "10.0.0.0/16" } # overlap on purpose
}

resource "aws_vpc" "this" {
  for_each             = local.cidrs
  cidr_block           = each.value
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = each.key }
}

resource "aws_subnet" "this" {
  for_each          = local.cidrs
  vpc_id            = aws_vpc.this[each.key].id
  cidr_block        = cidrsubnet(each.value, 8, 1)
  availability_zone = local.az
}

# Provider side
resource "aws_security_group" "web" {
  vpc_id = aws_vpc.this["provider"].id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [local.cidrs["provider"]]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.al2023.value
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.this["provider"].id
  vpc_security_group_ids = [aws_security_group.web.id]
  user_data              = <<-EOT
    #!/bin/bash
    echo "hello from provider" > /tmp/index.html
    cd /tmp && nohup python3 -m http.server 80 &
  EOT
}

resource "aws_lb" "this" {
  name               = "pl-lab"
  internal           = true
  load_balancer_type = "network"
  subnets            = [aws_subnet.this["provider"].id]
}

resource "aws_lb_target_group" "this" {
  name     = "pl-lab"
  port     = 80
  protocol = "TCP"
  vpc_id   = aws_vpc.this["provider"].id
}

resource "aws_lb_target_group_attachment" "this" {
  target_group_arn = aws_lb_target_group.this.arn
  target_id        = aws_instance.web.id
}

resource "aws_lb_listener" "this" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "TCP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this.arn
  }
}

data "aws_caller_identity" "me" {}

resource "aws_vpc_endpoint_service" "this" {
  acceptance_required        = true
  network_load_balancer_arns = [aws_lb.this.arn]
  allowed_principals         = ["arn:aws:iam::${data.aws_caller_identity.me.account_id}:root"]
}

# Consumer side
resource "aws_security_group" "endpoint" {
  vpc_id = aws_vpc.this["consumer"].id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [local.cidrs["consumer"]]
  }
}

resource "aws_vpc_endpoint" "this" {
  vpc_id             = aws_vpc.this["consumer"].id
  service_name       = aws_vpc_endpoint_service.this.service_name
  vpc_endpoint_type  = "Interface"
  subnet_ids         = [aws_subnet.this["consumer"].id]
  security_group_ids = [aws_security_group.endpoint.id]
}

resource "aws_security_group" "client" {
  vpc_id = aws_vpc.this["consumer"].id
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# calls the endpoint every 15 s and writes the result to the console log
resource "aws_instance" "client" {
  ami                    = data.aws_ssm_parameter.al2023.value
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.this["consumer"].id
  vpc_security_group_ids = [aws_security_group.client.id]
  user_data              = <<-EOT
    #!/bin/bash
    while true; do
      curl -s -m 5 http://${aws_vpc_endpoint.this.dns_entry[0].dns_name} || echo "PL-LAB FAILED"
      sleep 15
    done > /dev/console
  EOT
}

output "client_id" {
  value = aws_instance.client.id
}

output "service_id" {
  value = aws_vpc_endpoint_service.this.id
}

output "endpoint_id" {
  value = aws_vpc_endpoint.this.id
}

output "endpoint_dns" {
  value = aws_vpc_endpoint.this.dns_entry[0].dns_name
}
```

### Run and test
```bash
terraform init && terraform apply

aws ec2 accept-vpc-endpoint-connections --region ap-south-1 \
  --service-id <service_id> --vpc-endpoint-ids <endpoint_id>

# wait a few minutes
aws ec2 get-console-output --region ap-south-1 \
  --instance-id <client_id> --latest --output text | grep -E "hello|PL-LAB"
```

Expected: `PL-LAB FAILED` before acceptance, then `hello from provider`.

### Break and fix
Delete the `ingress` block in the `endpoint` security group (set `ingress = []`) and apply. The calls time out. Restore it and apply again.

## Exercise 1.3: redundant hybrid design

```text
On-premises                                AWS
Router A == Direct Connect == DX Gateway == transit VIF == TGW == VPCs
Router B -- Site-to-Site VPN (2 tunnels, BGP) ----------- TGW

DNS 1, DNS 2  --> Resolver inbound endpoint (2 AZs)
DNS 1, DNS 2  <-- Resolver outbound endpoint (2 AZs) + forwarding rule
```

| Failure | What happens | Check |
|---|---|---|
| Direct Connect | BGP withdraws its routes and traffic moves to the VPN | VPN advertises the same prefixes and can carry the load |
| One VPN tunnel | The other tunnel takes over | Both tunnels are configured on the router |
| One on-premises DNS server | The forwarding rule uses the other target | Both IPs are listed in the rule |
| One Availability Zone | The other Resolver endpoint IP serves queries | On-premises DNS forwards to both inbound IPs |

This design still has one Direct Connect link. For higher availability, add a second one at another location.

---

# Console steps

Use region **ap-south-1 (Mumbai)**. Build each lab either with the console or with Terraform, not both at once. Menu labels can differ slightly as the console changes.

## Lab 1.1: Transit Gateway

### 1. VPCs, subnets and security groups (VPC console)
1. **Your VPCs → Create VPC → VPC only**. Create the three VPCs:

| Name | CIDR | Subnet CIDR |
|---|---|---|
| prod | 10.10.0.0/16 | 10.10.1.0/24 |
| nonprod | 10.20.0.0/16 | 10.20.1.0/24 |
| shared | 10.30.0.0/16 | 10.30.1.0/24 |

2. **Subnets → Create subnet**: one per VPC, all in the same Availability Zone.
3. **Security groups → Create security group**: one per VPC, allowing inbound TCP 80 from `10.0.0.0/8`.
4. **EC2 → Network interfaces → Create network interface**: one `probe-<name>` per subnet, using that security group.

### 2. Transit Gateway
1. **VPC → Transit gateways → Create transit gateway**, name `lab-tgw`.
2. Clear **Default route table association** and **Default route table propagation**.
3. Wait for state **Available**.

### 3. Attachments
**Transit gateway attachments → Create**: choose `lab-tgw`, type **VPC**, then the VPC and its subnet. Repeat for all three.

### 4. Route tables
1. **Transit gateway route tables → Create**: `prod`, `nonprod`, `shared`.
2. In each table, **Associations → Create association**: choose the matching attachment.
3. Under **Propagations → Create propagation**, add:

| Route table | Propagate from |
|---|---|
| prod | shared |
| nonprod | shared |
| shared | prod and nonprod |

4. Check the **Routes** tab of each table.

### 5. VPC routes
For each VPC, open **Route tables**, select the table used by its subnet, then **Edit routes → Add route**: destination `10.0.0.0/8`, target **Transit Gateway** `lab-tgw`.

### 6. Test
**Reachability Analyzer → Create and analyze path**: source type **Network Interface** (`probe-prod`), destination `probe-shared`, protocol TCP, destination port 80. Repeat for prod to nonprod and compare with the expected results.

### 7. Clean up
Reachability analyses and paths → VPC route entries → TGW propagations and associations → TGW route tables → attachments → Transit Gateway → network interfaces → VPCs.

## Lab 1.2: PrivateLink

### 1. Network
Create VPCs `provider` and `consumer`, both `10.0.0.0/16`, each with subnet `10.0.1.0/24` in the same Availability Zone. In **Edit VPC settings**, enable DNS resolution and DNS hostnames.

### 2. Security groups

| Name | VPC | Inbound |
|---|---|---|
| web | provider | TCP 80 from 10.0.0.0/16 |
| endpoint | consumer | TCP 80 from 10.0.0.0/16 |
| client | consumer | none |

### 3. Web server
**EC2 → Launch instance**: Amazon Linux 2023, `t3.micro`, provider subnet, `web` group, no key pair, no public IP. Under **Advanced details → User data**:

```bash
#!/bin/bash
echo "hello from provider" > /tmp/index.html
cd /tmp && nohup python3 -m http.server 80 &
```

### 4. Load balancer
1. **EC2 → Target groups → Create**: Instances, TCP 80, provider VPC. Register the web server.
2. **Load balancers → Create → Network Load Balancer**: Internal, provider VPC and subnet, listener TCP 80 to the target group.
3. Remove the preselected security group for this lab.
4. Wait until the target is **healthy**.

### 5. Endpoint service
1. **VPC → Endpoint services → Create**: type **Network**, choose the load balancer, keep **Acceptance required** on.
2. **Allow principals** tab: add `arn:aws:iam::<account-id>:root`.
3. Copy the **Service name**.

### 6. Endpoint
**VPC → Endpoints → Create endpoint**: choose the type for endpoint services that use NLBs, paste the service name, **Verify service**, then select the consumer VPC, subnet and `endpoint` group.

### 7. Accept and test
1. Copy the endpoint's first DNS name.
2. Launch a second `t3.micro` in the consumer subnet with the `client` group and this user data:

```bash
#!/bin/bash
while true; do
  curl -s -m 5 http://<endpoint-dns-name> || echo "PL-LAB FAILED"
  sleep 15
done > /dev/console
```

3. **Endpoint services → Endpoint connections → Actions → Accept**.
4. After a few minutes, select the client instance: **Actions → Monitor and troubleshoot → Get system log**.

### 8. Clean up
Client and web instances → endpoint → reject the connection → endpoint service → load balancer → target group → VPCs.

## 1.3: Resolver endpoints (optional, billable)

1. **Route 53 → Resolver → Inbound endpoints → Create**: choose a VPC, a security group allowing TCP and UDP 53 from on-premises, and two subnets in different Availability Zones.
2. **Outbound endpoints → Create**: same pattern, with outbound port 53 allowed to the DNS servers.
3. **Rules → Create rule**: type **Forward**, domain such as `corp.example.com`, the outbound endpoint and the on-premises DNS IPs.
4. Associate the rule with the VPCs.
5. Delete the rule association, rule and endpoints afterwards.

Without an on-premises DNS server, you can inspect the configuration but cannot test forwarding end to end.

---

# 2. Containers: ECS and EKS

## 2.0 ECS and Fargate [Working]

ECS is AWS's own container orchestrator. It has no Kubernetes API, and there is no control plane for you to upgrade.

| Term | Meaning |
|---|---|
| Cluster | Logical group for services and tasks |
| Task definition | Versioned template: image, CPU, memory, ports, roles, logs |
| Task | A running copy of a task definition |
| Service | Keeps a set number of tasks running and registers them with a load balancer |
| Capacity | Fargate (no servers to manage), EC2 instances or ECS Managed Instances |

| Role | Used by | For |
|---|---|---|
| Execution role | ECS agent | Pull images, write logs, fetch injected secrets |
| Task role | Your application | Call AWS APIs |

- **Networking:** Fargate uses `awsvpc` mode, so each task has its own network interface and security group. ALB targets use type `ip`.
- **Private tasks** need NAT or VPC endpoints to reach ECR, S3 and CloudWatch Logs.
- **Deployments:** rolling by default. The circuit breaker can roll back a failing one. Blue-green is also available.
- **Scaling:** Application Auto Scaling changes the task count on CPU, memory or ALB requests per target.
- **ECS or EKS:** choose ECS for simpler AWS-native operation, and EKS when you need the Kubernetes ecosystem or portability.

### Lab: Fargate service behind an ALB (`main.tf`)
Uses the default VPC and public task IPs to avoid NAT cost. Use private subnets in production.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

variable "image" {
  type    = string
  default = "public.ecr.aws/nginx/nginx:stable"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_security_group" "alb" {
  name   = "ecs-lab-alb"
  vpc_id = data.aws_vpc.default.id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "task" {
  name   = "ecs-lab-task"
  vpc_id = data.aws_vpc.default.id
  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb" "this" {
  name            = "ecs-lab"
  subnets         = data.aws_subnets.default.ids
  security_groups = [aws_security_group.alb.id]
}

resource "aws_lb_target_group" "this" {
  name        = "ecs-lab"
  port        = 80
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = data.aws_vpc.default.id
}

resource "aws_lb_listener" "this" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this.arn
  }
}

resource "aws_cloudwatch_log_group" "this" {
  name              = "/ecs/lab"
  retention_in_days = 7
}

resource "aws_iam_role" "ecs" {
  for_each = toset(["execution", "task"])
  name     = "ecs-lab-${each.key}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "execution" {
  role       = aws_iam_role.ecs["execution"].name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

# needed for ECS Exec
resource "aws_iam_role_policy" "exec" {
  name = "ecs-exec"
  role = aws_iam_role.ecs["task"].id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "ssmmessages:CreateControlChannel",
        "ssmmessages:CreateDataChannel",
        "ssmmessages:OpenControlChannel",
        "ssmmessages:OpenDataChannel"
      ]
      Resource = "*"
    }]
  })
}

resource "aws_ecs_cluster" "this" {
  name = "ecs-lab"
}

resource "aws_ecs_task_definition" "web" {
  family                   = "web"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs["execution"].arn
  task_role_arn            = aws_iam_role.ecs["task"].arn
  container_definitions = jsonencode([{
    name         = "web"
    image        = var.image
    portMappings = [{ containerPort = 80 }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.this.name
        awslogs-region        = "ap-south-1"
        awslogs-stream-prefix = "web"
      }
    }
  }])
}

resource "aws_ecs_service" "web" {
  name                   = "web"
  cluster                = aws_ecs_cluster.this.id
  task_definition        = aws_ecs_task_definition.web.arn
  desired_count          = 2
  launch_type            = "FARGATE"
  enable_execute_command = true

  network_configuration {
    subnets          = data.aws_subnets.default.ids
    security_groups  = [aws_security_group.task.id]
    assign_public_ip = true
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.this.arn
    container_name   = "web"
    container_port   = 80
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  lifecycle {
    ignore_changes = [desired_count]
  }

  depends_on = [aws_lb_listener.this, aws_iam_role_policy_attachment.execution]
}

resource "aws_appautoscaling_target" "web" {
  service_namespace  = "ecs"
  resource_id        = "service/${aws_ecs_cluster.this.name}/${aws_ecs_service.web.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  min_capacity       = 2
  max_capacity       = 4
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "cpu"
  policy_type        = "TargetTrackingScaling"
  service_namespace  = aws_appautoscaling_target.web.service_namespace
  resource_id        = aws_appautoscaling_target.web.resource_id
  scalable_dimension = aws_appautoscaling_target.web.scalable_dimension

  target_tracking_scaling_policy_configuration {
    target_value = 60
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}

output "url" {
  value = "http://${aws_lb.this.dns_name}"
}
```

```bash
terraform init && terraform apply
curl $(terraform output -raw url)
aws ecs describe-services --cluster ecs-lab --services web --region ap-south-1
TASK=$(aws ecs list-tasks --cluster ecs-lab --service-name web --region ap-south-1 \
  --query 'taskArns[0]' --output text)
aws ecs execute-command --cluster ecs-lab --task $TASK --container web \
  --interactive --command /bin/sh --region ap-south-1   # needs the Session Manager plugin
aws logs tail /ecs/lab --since 10m --region ap-south-1
```

### Break and fix

| Break | What to check | Fix |
|---|---|---|
| Apply with a non-existent image tag | Service events, stopped task reason; the deployment should roll back | Use a valid image |
| Remove the task group's ingress | Targets unhealthy | Allow port 80 from the ALB group |
| Set `assign_public_ip = false` | Tasks cannot pull the image | Restore it, or add NAT or endpoints |
| Detach the execution role policy | Image pull or log setup fails on new tasks | Reattach it |

For the last one, force new tasks with `aws ecs update-service --cluster ecs-lab --service web --force-new-deployment --region ap-south-1`.

### Console
1. **ECS → Clusters → Create cluster** (Fargate).
2. **Task definitions → Create**: 0.25 vCPU, 0.5 GB, execution role, port 80, CloudWatch logs.
3. **Cluster → Services → Create**: 2 tasks, default VPC, public IP on, new ALB and target group, deployment circuit breaker with rollback.
4. Check **Deployments**, **Events** and **Tasks → Stopped** when something fails.

Run `terraform destroy` afterwards. The ALB and Fargate tasks are billable.

---

## EKS

**Before you start**
- Labs 2.1 to 2.5 share one cluster. Build it in 2.1 and destroy it when you finish.
- The EKS control plane, nodes, NAT Gateway, ALB and volumes are billable.
- You need `terraform`, `aws`, `kubectl`, `helm` and, for 2.5, the `velero` CLI.
- The cluster starts on Kubernetes 1.36 so that you can upgrade to 1.37 in lab 2.5.
- The code and commands here have not been run against AWS.

## 2.1 Production architecture [Deep]

AWS runs the control plane across Availability Zones. You own the data plane, access, add-ons, workloads and upgrade timing.

| Compute | Use it for | Trade-off |
|---|---|---|
| Managed node groups | Most workloads | You choose sizes and trigger upgrades |
| Fargate | Isolated or small workloads | No DaemonSets or EBS volumes |
| Auto Mode | Less node and add-on operation | Extra management fee, less node control |
| Self-managed nodes | Special AMI or host needs | Most operational work |

- **Endpoint access:** prefer private. If public is needed, restrict the source CIDRs.
- **Multi-AZ:** private subnets in at least two zones, with replicas spread across them.
- **Add-ons:** VPC CNI (pod networking), CoreDNS (DNS), kube-proxy (Service routing), Pod Identity Agent (credentials).
- **Environments:** separate clusters, ideally separate accounts, for production.

### Lab: build the cluster (`main.tf`)
```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

variable "my_cidr" {
  type        = string
  description = "Your public IP as x.x.x.x/32"
}

locals {
  name = "eks-lab"
}

data "aws_availability_zones" "az" {
  state = "available"
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name            = local.name
  cidr            = "10.0.0.0/16"
  azs             = slice(data.aws_availability_zones.az.names, 0, 2)
  private_subnets = ["10.0.0.0/19", "10.0.32.0/19"]
  public_subnets  = ["10.0.96.0/24", "10.0.97.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true # lab only

  public_subnet_tags = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
    "karpenter.sh/discovery"          = local.name
  }
}

resource "aws_iam_role" "ebs_csi" {
  name = "${local.name}-ebs-csi"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "pods.eks.amazonaws.com" }
      Action    = ["sts:AssumeRole", "sts:TagSession"]
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ebs_csi" {
  role       = aws_iam_role.ebs_csi.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy"
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = local.name
  kubernetes_version = "1.36"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  endpoint_public_access       = true
  endpoint_public_access_cidrs = [var.my_cidr]

  enable_cluster_creator_admin_permissions = true
  enabled_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]

  addons = {
    coredns    = {}
    kube-proxy = {}
    vpc-cni = {
      before_compute       = true
      configuration_values = jsonencode({ enableNetworkPolicy = "true" })
    }
    eks-pod-identity-agent = { before_compute = true }
    metrics-server         = {}
    aws-ebs-csi-driver = {
      pod_identity_association = [{
        role_arn        = aws_iam_role.ebs_csi.arn
        service_account = "ebs-csi-controller-sa"
      }]
    }
  }

  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      min_size       = 2
      max_size       = 4
      desired_size   = 2
    }
  }

  node_security_group_tags = { "karpenter.sh/discovery" = local.name }
}
```

```bash
terraform init
terraform apply -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
aws eks update-kubeconfig --region ap-south-1 --name eks-lab
kubectl get nodes
kubectl get pods -A
aws eks describe-cluster --region ap-south-1 --name eks-lab
aws eks list-addons --region ap-south-1 --cluster-name eks-lab
```

### Console
1. **EKS → Clusters → Create cluster → Custom configuration**. Turn Auto Mode off for this lab.
2. Choose the version, cluster IAM role, VPC and private subnets.
3. Set endpoint access to **Public and private** and restrict the public CIDR.
4. Enable all control plane log types and select the add-ons.
5. After the cluster is active: **Compute → Add node group**, 2 `t3.medium` nodes.

## 2.2 Networking and ingress [Deep]

- **VPC CNI:** each pod gets a VPC IP from the node's network interfaces.
- **IP exhaustion:** pods stay in `ContainerCreating`. Use larger subnets, extra CIDRs with custom networking, or IPv6.
- **Prefix delegation:** assigns /28 blocks to raise pod density. It needs contiguous free space in the subnet.
- **CoreDNS** resolves Service names. **kube-proxy** routes Service traffic.
- **Network Policies:** pods accept all traffic until a policy selects them.
- **Ingress:** the AWS Load Balancer Controller turns an Ingress into an ALB.

### Lab: publish an app through an ALB
Add `alb.tf`, after downloading the controller's IAM policy:

```bash
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v3.6.3/docs/install/iam_policy.json
```

```hcl
resource "aws_iam_role" "alb" {
  name               = "${local.name}-alb"
  assume_role_policy = aws_iam_role.ebs_csi.assume_role_policy
}

resource "aws_iam_role_policy" "alb" {
  role   = aws_iam_role.alb.id
  name   = "alb"
  policy = file("iam_policy.json")
}

resource "aws_eks_pod_identity_association" "alb" {
  cluster_name    = module.eks.cluster_name
  namespace       = "kube-system"
  service_account = "aws-load-balancer-controller"
  role_arn        = aws_iam_role.alb.arn
}
```

If the policy is too large for an inline role policy, create it with `aws_iam_policy` and attach it.

```bash
terraform apply -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
VPC_ID=$(aws eks describe-cluster --region ap-south-1 --name eks-lab \
  --query cluster.resourcesVpcConfig.vpcId --output text)
helm repo add eks https://aws.github.io/eks-charts && helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=eks-lab --set region=ap-south-1 --set vpcId=$VPC_ID \
  --set serviceAccount.name=aws-load-balancer-controller
kubectl create namespace demo
kubectl -n demo create deployment web --image=public.ecr.aws/nginx/nginx:stable --replicas=2
kubectl -n demo expose deployment web --port=80
```

`ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: demo
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

```bash
kubectl apply -f ingress.yaml
kubectl -n demo get ingress web
```

### Break and fix
**Service:** change the Service selector to a wrong label. The ALB returns 503. Check `kubectl -n demo get endpointslices`.

**DNS:** apply this policy, then try a lookup.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-egress
  namespace: demo
spec:
  podSelector: {}
  policyTypes: [Egress]
```

```bash
kubectl -n demo run dns --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
```

It should fail. Delete the policy, or add an egress rule for UDP and TCP 53.

### Console
Check **VPC → Subnets** for free IP addresses, **EKS → Add-ons** for VPC CNI health, and **EC2 → Load balancers / Target groups** for the ALB and target health. The Ingress itself is created with `kubectl`.

## 2.3 Identity and security [Deep]

| | Pod Identity | IRSA |
|---|---|---|
| Trust | `pods.eks.amazonaws.com` | Cluster OIDC provider |
| Mapping | EKS association | Service account annotation |
| Needs | Agent add-on | IAM OIDC provider per cluster |
| Fargate | Not supported | Supported |

- **Access Entries** map IAM principals to cluster access. **RBAC** controls Kubernetes actions.
- **Pod Security Standards:** privileged, baseline, restricted.
- **Secrets:** base64 is not encryption. Limit RBAC access and use KMS envelope encryption.
- **Images:** scan in ECR with Inspector or in CI with Trivy.

### Lab: S3 access without static keys (`identity.tf`)
```hcl
resource "aws_s3_bucket" "lab" {
  bucket_prefix = "eks-lab-"
  force_destroy = true
}

resource "aws_iam_role" "reader" {
  name               = "${local.name}-s3-reader"
  assume_role_policy = aws_iam_role.ebs_csi.assume_role_policy
}

resource "aws_iam_role_policy" "reader" {
  name = "read-lab-bucket"
  role = aws_iam_role.reader.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      { Effect = "Allow", Action = "s3:ListBucket", Resource = aws_s3_bucket.lab.arn },
      { Effect = "Allow", Action = "s3:GetObject", Resource = "${aws_s3_bucket.lab.arn}/*" }
    ]
  })
}

resource "aws_eks_pod_identity_association" "reader" {
  cluster_name    = module.eks.cluster_name
  namespace       = "demo"
  service_account = "s3-reader"
  role_arn        = aws_iam_role.reader.arn
}

output "bucket" {
  value = aws_s3_bucket.lab.id
}
```

```bash
kubectl -n demo create serviceaccount s3-reader
kubectl -n demo run aws --image=public.ecr.aws/aws-cli/aws-cli \
  --overrides='{"spec":{"serviceAccountName":"s3-reader"}}' --command -- sleep 3600
kubectl -n demo exec aws -- aws sts get-caller-identity
kubectl -n demo exec aws -- aws s3 ls s3://<bucket>
kubectl -n demo exec aws -- sh -c 'echo hi | aws s3 cp - s3://<bucket>/hi.txt'
```

The last command should return AccessDenied. Fix it by adding `s3:PutObject` on the bucket objects.

### Test denied access
```bash
kubectl auth can-i delete pods -n demo --as=system:serviceaccount:demo:s3-reader
kubectl create namespace secure
kubectl label namespace secure pod-security.kubernetes.io/enforce=restricted
kubectl -n secure run test --image=public.ecr.aws/nginx/nginx:stable
```

Expect `no`, then a rejected pod.

### Console
1. **IAM → Roles → Create role → AWS service → EKS → EKS Pod Identity**, then attach the S3 policy.
2. **EKS → cluster → Access → Pod Identity associations → Create**: namespace `demo`, service account `s3-reader`.
3. Review **Access entries** on the same tab.

## 2.4 Autoscaling [Deep]

- **Requests** drive scheduling. **Limits** cap usage: CPU is throttled, memory overuse kills the container.
- **HPA** changes replica count. **Node autoscaling** adds capacity for pods that cannot be scheduled.

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Scales | Existing node groups | Instances chosen to fit pending pods |
| Consolidation | Removes underused nodes | Removes or replaces nodes |

- **Pod Disruption Budgets** limit voluntary disruption. They cannot stop a Spot interruption.

### Lab: Karpenter and HPA (`karpenter.tf`)
```hcl
module "karpenter" {
  source  = "terraform-aws-modules/eks/aws//modules/karpenter"
  version = "~> 21.0"

  cluster_name                  = module.eks.cluster_name
  node_iam_role_use_name_prefix = false
  node_iam_role_name            = "${local.name}-karpenter-node"
}

output "karpenter_queue" {
  value = module.karpenter.queue_name
}
```

```bash
terraform init && terraform apply -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter -n kube-system \
  --set settings.clusterName=eks-lab \
  --set settings.interruptionQueue=$(terraform output -raw karpenter_queue)
```

`nodepool.yaml`:
```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  role: eks-lab-karpenter-node
  amiSelectorTerms:
    - alias: al2023@latest # pin a version in production
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: eks-lab
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: eks-lab
---
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "t"]
  limits:
    cpu: "8"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

```bash
kubectl apply -f nodepool.yaml
kubectl -n demo set resources deployment web --requests=cpu=200m --limits=cpu=300m
kubectl -n demo autoscale deployment web --cpu=30% --min=2 --max=20
kubectl -n demo run load --image=busybox:1.36 --restart=Never -- \
  sh -c 'for i in $(seq 20); do (while true; do wget -q -O- http://web >/dev/null; done) & done; wait'
kubectl -n demo get hpa,pods -w
kubectl get nodeclaims,nodes
```

Delete the `load` pod and watch scale-down.

### Debug a pending pod
```bash
kubectl -n demo create deployment big --image=public.ecr.aws/nginx/nginx:stable
kubectl -n demo set resources deployment big --requests=cpu=32
kubectl -n demo describe pod -l app=big
kubectl -n kube-system logs -l app.kubernetes.io/name=karpenter --tail=50
```

No node fits within the NodePool CPU limit. Lower the request, then delete `big`.

### Console
**EKS → Compute → node group → Edit** shows minimum, maximum and desired size. Watch new instances in **EC2**. HPA and NodePools are managed with `kubectl`.

## 2.5 Storage, upgrades and recovery [Deep]

| | EBS | EFS |
|---|---|---|
| Scope | One Availability Zone | Regional |
| Access | Usually one node | Shared across nodes |
| Use | Databases | Shared files |

- **Upgrade order:** check compatibility → control plane → add-ons → nodes. Some add-ons must be updated first; check the release notes.
- **Rollback:** EKS can return the control plane to the previous minor version within 7 days. Worker nodes are rolled back automatically only with Auto Mode. Check rollback readiness first.
- **Backups:** Velero saves Kubernetes resources and can snapshot volumes. Databases also need application-consistent backups.

### Lab: data, backup, upgrade, restore
`storage.yaml`:
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: stateful
spec:
  storageClassName: gp3
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: writer
  namespace: stateful
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels: { app: writer }
  template:
    metadata:
      labels: { app: writer }
    spec:
      containers:
        - name: writer
          image: busybox:1.36
          command: ["sh", "-c", "sleep 1000000"]
          volumeMounts:
            - { name: data, mountPath: /data }
      volumes:
        - name: data
          persistentVolumeClaim: { claimName: data }
```

```bash
kubectl create namespace stateful
kubectl apply -f storage.yaml
kubectl -n stateful rollout status deploy/writer
kubectl -n stateful exec deploy/writer -- sh -c 'echo important > /data/file; sync'
```

**Velero access (`velero.tf`):**
```hcl
resource "aws_iam_role" "velero" {
  name               = "${local.name}-velero"
  assume_role_policy = aws_iam_role.ebs_csi.assume_role_policy
}

resource "aws_iam_role_policy" "velero" {
  name = "velero"
  role = aws_iam_role.velero.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["ec2:DescribeVolumes", "ec2:DescribeSnapshots", "ec2:CreateTags", "ec2:CreateVolume", "ec2:CreateSnapshot", "ec2:DeleteSnapshot"]
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"]
        Resource = "${aws_s3_bucket.lab.arn}/*"
      },
      { Effect = "Allow", Action = "s3:ListBucket", Resource = aws_s3_bucket.lab.arn }
    ]
  })
}

resource "aws_eks_pod_identity_association" "velero" {
  cluster_name    = module.eks.cluster_name
  namespace       = "velero"
  service_account = "velero"
  role_arn        = aws_iam_role.velero.arn
}
```

Apply Terraform, then set the plugin version from the Velero AWS plugin compatibility table.

```bash
velero install --provider aws --plugins velero/velero-plugin-for-aws:<version> \
  --bucket <bucket> --no-secret \
  --backup-location-config region=ap-south-1 \
  --snapshot-location-config region=ap-south-1
velero backup create before-upgrade --include-namespaces stateful --wait
velero backup describe before-upgrade --details
```

**Upgrade:**
```bash
aws eks list-insights --region ap-south-1 --cluster-name eks-lab
# edit main.tf: kubernetes_version = "1.37"
terraform plan -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
terraform apply -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
kubectl get nodes
```

**Restore:**
```bash
kubectl delete namespace stateful
velero restore create --from-backup before-upgrade --wait
kubectl -n stateful rollout status deploy/writer
kubectl -n stateful exec deploy/writer -- cat /data/file
```

The output should be `important`. Record how long recovery took.

### Failure scenarios
| Symptom | Check |
|---|---|
| Node drain stalls | A Pod Disruption Budget allows no disruption |
| PVC stays Pending | CSI driver, IAM role, StorageClass; is a pod using the claim? |
| Restored volume is empty | Whether the backup contains a volume snapshot |

### Console
**EKS → cluster → Upgrade insights**, then **Upgrade version**. Update add-ons under **Add-ons** and nodes under **Compute**. View snapshots in **EC2 → Snapshots**.

## Clean up
```bash
kubectl delete ingress web -n demo        # removes the ALB
kubectl delete nodepool default           # removes Karpenter nodes
kubectl delete namespace stateful demo secure
velero backup delete before-upgrade --confirm   # removes its snapshots
# wait until ALB, Karpenter nodes, volumes and snapshots are gone
helm uninstall karpenter -n kube-system
helm uninstall aws-load-balancer-controller -n kube-system
terraform destroy -var "my_cidr=$(curl -s https://checkip.amazonaws.com)/32"
```

---

# 3. Multi-Account

**Before you start:** use a personal or sandbox organization. SCPs, organization trails and Organizations changes affect whole accounts, so do not practise them in a company organization. The code here has not been run against AWS.

## 3.1 Organizations, SCPs and Control Tower [Working]

- **Management account:** billing and organization control. Run no workloads in it.
- **OUs:** group accounts by the controls they need.
- **SCPs:** set the maximum permissions for principals in member accounts. They grant nothing and do not apply to the management account.
- **Evaluation:** an explicit deny wins. An action must be allowed at every level of the hierarchy and by IAM.
- **Control Tower:** builds a landing zone on Organizations, with controls, shared accounts and drift detection.
- **Account Factory:** provisions accounts with a standard baseline.
- **Controls:** preventive (block), detective (report), proactive (check before provisioning).

### Exercise: OU layout
```text
Root
├── Security        → log-archive, security-tooling
├── Infrastructure  → network, shared-services
├── Workloads
│   ├── Prod        → app-prod
│   └── NonProd     → app-dev, app-qa
├── Sandbox         → experiments
└── Suspended       → accounts awaiting closure
```

### Write an SCP
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "cloudtrail:UpdateTrail"],
      "Resource": "*"
    },
    {
      "Sid": "RestrictRegions",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "route53:*", "cloudfront:*", "support:*", "budgets:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1"] } }
    }
  ]
}
```

The list of global service exceptions is shortened. Extend it for the services you use.

```bash
aws organizations create-policy --name guardrails --description lab \
  --type SERVICE_CONTROL_POLICY --content file://scp.json
aws organizations attach-policy --policy-id <policy-id> --target-id <sandbox-ou-id>
```

### Troubleshoot the denial
1. In a sandbox member account, run `aws ec2 describe-instances --region us-east-1`.
2. Read the error. It should report an explicit deny from a service control policy.
3. Find the policies on the account and each parent: `aws organizations list-policies-for-target --target-id <id> --filter SERVICE_CONTROL_POLICY`.
4. Detach the lab SCP when finished.

### Console
1. **AWS Organizations → AWS accounts**: create OUs and move the sandbox account.
2. **Policies → Service control policies → Enable**, then **Create policy** and attach it to the Sandbox OU.
3. **Control Tower** (study only unless you want to set up a landing zone): review **Organization**, **Controls** and **Account factory**.

## 3.2 Cross-account IAM [Deep]

- **Trust policy:** who may assume the role.
- **Permission policy:** what the role may do.
- Across accounts, the caller also needs permission for `sts:AssumeRole`.
- **External ID:** protects against the confused deputy problem with third parties. It is not a password.
- **Role chaining:** one role assumes another. The session is limited to 1 hour.
- **Limits:** SCPs, permission boundaries and session policies can restrict access further.

### Lab: deployment role across two accounts
Needs two accounts and CLI profiles named `tooling` and `target`.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  alias   = "tooling"
  profile = "tooling"
  region  = "ap-south-1"
}

provider "aws" {
  alias   = "target"
  profile = "target"
  region  = "ap-south-1"
}

data "aws_caller_identity" "target" {
  provider = aws.target
}

resource "aws_iam_role" "ci" {
  provider = aws.tooling
  name     = "ci-runner"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

# required to attach the role to an EC2 instance
resource "aws_iam_instance_profile" "ci" {
  provider = aws.tooling
  name     = "ci-runner"
  role     = aws_iam_role.ci.name
}

resource "aws_iam_role_policy" "ci" {
  provider = aws.tooling
  name     = "assume-deploy"
  role     = aws_iam_role.ci.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sts:AssumeRole"
      Resource = "arn:aws:iam::${data.aws_caller_identity.target.account_id}:role/deploy"
    }]
  })
}

resource "aws_iam_role" "deploy" {
  provider = aws.target
  name     = "deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = aws_iam_role.ci.arn }
      Action    = "sts:AssumeRole"
      Condition = { StringEquals = { "sts:ExternalId" = "lab-123" } }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "deploy" {
  provider   = aws.target
  role       = aws_iam_role.deploy.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}
```

To test from your laptop, add your own IAM role ARN to the `deploy` trust policy, or assume `ci-runner` from an EC2 instance that uses it.

```bash
aws sts assume-role --role-arn arn:aws:iam::<target-id>:role/deploy \
  --role-session-name test --external-id lab-123
```

### Break and fix

| Break | Symptom | Fix |
|---|---|---|
| Wrong principal in trust policy | AccessDenied on AssumeRole | Use the exact caller role ARN |
| Wrong or missing external ID | AccessDenied | Pass the matching value |
| No `sts:AssumeRole` on caller | AccessDenied | Add it to the permission policy |
| Role assumed but action fails | AccessDenied on the service | Fix permissions, or check SCPs and boundaries |

Start with `aws sts get-caller-identity`, then check CloudTrail.

### Console
In the target account: **IAM → Roles → Create role → Custom trust policy**, paste the trust statement, attach permissions. In the tooling account, add the `sts:AssumeRole` policy to the caller role. Test with **Switch role** only if the trust policy allows your user and has no external ID condition.

## 3.3 Central logging and security accounts [Working]

- **Organization trail:** one trail records all accounts. Members cannot change it.
- **Log archive account:** holds the logs, with very limited access.
- **Security tooling account:** delegated administrator for security services.
- **Protection:** block public access, versioning, KMS, lifecycle retention, S3 Object Lock.
- Object Lock in compliance mode cannot be shortened or removed, so do not test it casually.

### Lab: organization trail to a log archive account
Needs profiles `management` and `logs`. Enable trusted access first:

```bash
aws organizations enable-aws-service-access \
  --service-principal cloudtrail.amazonaws.com --profile management
```

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  alias   = "mgmt"
  profile = "management"
  region  = "ap-south-1"
}

provider "aws" {
  alias   = "logs"
  profile = "logs"
  region  = "ap-south-1"
}

data "aws_organizations_organization" "org" {
  provider = aws.mgmt
}

data "aws_caller_identity" "mgmt" {
  provider = aws.mgmt
}

data "aws_caller_identity" "logs" {
  provider = aws.logs
}

locals {
  trail_arn = "arn:aws:cloudtrail:ap-south-1:${data.aws_caller_identity.mgmt.account_id}:trail/org-trail"
}

resource "aws_kms_key" "trail" {
  provider = aws.logs
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "Admin"
        Effect    = "Allow"
        Principal = { AWS = "arn:aws:iam::${data.aws_caller_identity.logs.account_id}:root" }
        Action    = "kms:*"
        Resource  = "*"
      },
      {
        Sid       = "CloudTrail"
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = ["kms:GenerateDataKey*", "kms:DescribeKey"]
        Resource  = "*"
        Condition = { StringEquals = { "aws:SourceArn" = local.trail_arn } }
      }
    ]
  })
}

resource "aws_s3_bucket" "logs" {
  provider      = aws.logs
  bucket_prefix = "org-logs-"
}

resource "aws_s3_bucket_versioning" "logs" {
  provider = aws.logs
  bucket   = aws_s3_bucket.logs.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "logs" {
  provider = aws.logs
  bucket   = aws_s3_bucket.logs.id
  rule {
    id     = "retention"
    status = "Enabled"
    filter {}
    expiration {
      days = 365
    }
  }
}

resource "aws_s3_bucket_policy" "logs" {
  provider = aws.logs
  bucket   = aws_s3_bucket.logs.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:GetBucketAcl"
        Resource  = aws_s3_bucket.logs.arn
        Condition = { StringEquals = { "aws:SourceArn" = local.trail_arn } }
      },
      {
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:PutObject"
        Resource = [
          "${aws_s3_bucket.logs.arn}/AWSLogs/${data.aws_caller_identity.mgmt.account_id}/*",
          "${aws_s3_bucket.logs.arn}/AWSLogs/${data.aws_organizations_organization.org.id}/*"
        ]
        Condition = {
          StringEquals = {
            "aws:SourceArn" = local.trail_arn
            "s3:x-amz-acl"  = "bucket-owner-full-control"
          }
        }
      }
    ]
  })
}

resource "aws_cloudtrail" "org" {
  provider                   = aws.mgmt
  name                       = "org-trail"
  s3_bucket_name             = aws_s3_bucket.logs.id
  kms_key_id                 = aws_kms_key.trail.arn
  is_organization_trail      = true
  is_multi_region_trail      = true
  enable_log_file_validation = true
  depends_on                 = [aws_s3_bucket_policy.logs]
}
```

### Exercise: a member account's logs are missing
| Check | How |
|---|---|
| Trail is an organization trail | `aws cloudtrail describe-trails` |
| Logging is on, delivery errors | `aws cloudtrail get-trail-status --name org-trail` |
| Bucket policy covers the organization ID path | `aws s3api get-bucket-policy` |
| KMS key policy allows CloudTrail | Key policy in the log account |
| Looking in the right path | `AWSLogs/<org-id>/<account-id>/CloudTrail/` |

Break it by removing the organization ID path from the bucket policy, then read the delivery error. Allow time for delivery.

### Console
In the management account: **CloudTrail → Trails → Create trail**, tick **Enable for all accounts in my organization**, and choose the existing bucket in the log account.

---

## 3.4 IAM Identity Center [Working]

IAM Identity Center (formerly AWS SSO) gives people one sign-in to many AWS accounts, with temporary credentials instead of IAM users.

| Term | Meaning |
|---|---|
| Organization instance | The instance in the management account; needed to manage access to member accounts |
| Identity source | Built-in directory, Active Directory or an external IdP such as Entra ID or Okta |
| Permission set | Template of permissions; becomes an `AWSReservedSSO_*` IAM role in each assigned account |
| Account assignment | User or group + permission set + account |
| Access portal | Sign-in page listing each user's accounts and roles |

- **External IdP:** SAML handles sign-in; SCIM synchronises users and groups.
- **Assign groups, not users.**
- **Permission sets** can hold AWS managed, customer managed and inline policies, and a permissions boundary. A referenced customer managed policy must already exist, with the same name, in every target account.
- **SCPs still apply.** A permission set cannot exceed them.
- **Delegated administrator:** run day-to-day management from a member account.
- **People or workloads:** Identity Center is for people. Applications and pipelines use IAM roles or OIDC.
- **Resilience:** organization instances can be replicated to additional Regions. Keep a break-glass way in.
- **Also know:** account access manager can assign existing IAM roles to Identity Center users and groups.

### Lab: group-based read-only access
Enable Identity Center first: in the management account open **IAM Identity Center → Enable**, and keep AWS account access (permission sets) turned on. Set `region` to the Region where you enabled it.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  region  = "ap-south-1"
  profile = "management"
}

variable "account_id" {
  type        = string
  description = "Sandbox member account"
}

variable "email" {
  type = string
}

data "aws_ssoadmin_instances" "this" {}

locals {
  instance_arn = tolist(data.aws_ssoadmin_instances.this.arns)[0]
  store_id     = tolist(data.aws_ssoadmin_instances.this.identity_store_ids)[0]
}

resource "aws_identitystore_group" "dev" {
  identity_store_id = local.store_id
  display_name      = "lab-developers"
}

resource "aws_identitystore_user" "dev" {
  identity_store_id = local.store_id
  user_name         = "lab.dev"
  display_name      = "Lab Developer"
  name {
    given_name  = "Lab"
    family_name = "Developer"
  }
  emails {
    value   = var.email
    primary = true
  }
}

resource "aws_identitystore_group_membership" "dev" {
  identity_store_id = local.store_id
  group_id          = aws_identitystore_group.dev.group_id
  member_id         = aws_identitystore_user.dev.user_id
}

resource "aws_ssoadmin_permission_set" "readonly" {
  name             = "LabReadOnly"
  instance_arn     = local.instance_arn
  session_duration = "PT1H"
}

resource "aws_ssoadmin_managed_policy_attachment" "readonly" {
  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.readonly.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/job-function/ViewOnlyAccess"
}

resource "aws_ssoadmin_account_assignment" "dev" {
  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.readonly.arn
  principal_type     = "GROUP"
  principal_id       = aws_identitystore_group.dev.group_id
  target_type        = "AWS_ACCOUNT"
  target_id          = var.account_id
  depends_on         = [aws_ssoadmin_managed_policy_attachment.readonly]
}
```

A user created through the API has no password yet. In the console open **Users → lab.dev → Reset password** and send the email.

### Test from the CLI
```bash
aws configure sso --profile lab      # needs the access portal URL and Identity Center Region
aws sso login --profile lab
aws sts get-caller-identity --profile lab   # shows an AWSReservedSSO_ role
aws ec2 describe-instances --profile lab --region ap-south-1   # allowed
aws s3 mb s3://<unique-name> --profile lab                     # AccessDenied
```

### Break and fix

| Break | Symptom | Fix |
|---|---|---|
| Remove the account assignment | Account disappears from the access portal | Restore the assignment |
| Remove the user from the group | Same, for that user only | Add the user back |
| Let the session expire | CLI reports an expired token | `aws sso login` |
| Attach an SCP that denies the action | AccessDenied although the permission set allows it | Check SCPs on the account and parent OUs |

To check who has access:

```bash
aws sso-admin list-instances --profile management
aws sso-admin list-permission-sets --instance-arn <instance-arn> --profile management
aws sso-admin list-account-assignments --instance-arn <instance-arn> \
  --account-id <account-id> --permission-set-arn <permission-set-arn> --profile management
```

### Console
**IAM Identity Center → Groups** and **Users** for identities, **Permission sets** for permissions, **AWS accounts → Assign users or groups** for assignments, and **Settings** for the identity source and MFA.

Run `terraform destroy` afterwards.

---

# 4. Security

These services and labs are billable. The code has not been run against AWS.

## 4.1 Detection and compliance [Working]

| Service | Question it answers |
|---|---|
| GuardDuty | Is something suspicious happening? |
| Inspector | What is vulnerable? |
| Config | What changed, and is it compliant? |
| Security Hub CSPM | How is our security posture, in one place? |
| CloudTrail | Who made the API call? |

Use a delegated administrator for multi-account setups. EventBridge turns findings into actions.

### Lab: finding to SNS, and open security group remediation
GuardDuty allows one detector per region, and Config one recorder. Import or skip these if they exist. This lab assumes a Config recorder is already on (console step below).

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

variable "email" {
  type = string
}

resource "aws_guardduty_detector" "this" {
  enable = true
}

resource "aws_sns_topic" "alerts" {
  name = "security-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.email
}

resource "aws_sns_topic_policy" "alerts" {
  arn = aws_sns_topic.alerts.arn
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "events.amazonaws.com" }
      Action    = "sns:Publish"
      Resource  = aws_sns_topic.alerts.arn
    }]
  })
}

resource "aws_cloudwatch_event_rule" "gd" {
  name = "guardduty-high"
  event_pattern = jsonencode({
    source      = ["aws.guardduty"]
    detail-type = ["GuardDuty Finding"]
    detail      = { severity = [{ numeric = [">=", 7] }] }
  })
}

resource "aws_cloudwatch_event_target" "sns" {
  rule = aws_cloudwatch_event_rule.gd.name
  arn  = aws_sns_topic.alerts.arn
}

resource "aws_config_config_rule" "ssh" {
  name = "restricted-ssh"
  source {
    owner             = "AWS"
    source_identifier = "INCOMING_SSH_DISABLED"
  }
}
```

Confirm the email subscription, then:

```bash
DETECTOR=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws guardduty create-sample-findings --detector-id $DETECTOR \
  --finding-types 'CryptoCurrency:EC2/BitcoinTool.B!DNS'

# create a test group with no instances attached
SG=$(aws ec2 create-security-group --group-name lab-open --description lab \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr 0.0.0.0/0
aws configservice get-compliance-details-by-config-rule --config-rule-name restricted-ssh

# remediate, check again, then delete
aws ec2 revoke-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 delete-security-group --group-id $SG
```

For automatic remediation, attach the SSM document `AWS-DisablePublicAccessForSecurityGroup` to the rule. Test it manually first.

### Console
1. **Config → Get started**: record resources and choose a delivery bucket.
2. **GuardDuty → Enable**, then **Settings → Generate sample findings**.
3. **EventBridge → Rules → Create**: GuardDuty finding events, target the SNS topic.
4. **Security Hub CSPM** and **Inspector**: enable, review failed controls and vulnerabilities, then disable if not needed.

## 4.2 Secrets and access protection [Working]

- **Staging labels:** `AWSCURRENT` is in use, `AWSPENDING` is being rotated, `AWSPREVIOUS` is the last one.
- **Rotation steps:** create, set, test, finish.
- **Alternating users:** two database users take turns, so the old credential keeps working while clients refresh.
- **Apps:** cache the secret, and re-read it after an authentication failure.
- **WAF:** start new rules in Count mode, check sampled requests, then block. Narrow the rule that causes a false positive.
- **Access Analyzer:** reports external and unused access, and validates policies.

### Lab: rotate a database secret without downtime
Uses the default VPC, RDS PostgreSQL and the AWS multi-user rotation function. Passwords appear in Terraform state, so protect it.

```hcl
terraform {
  required_providers {
    aws    = { source = "hashicorp/aws", version = "~> 6.0" }
    random = { source = "hashicorp/random" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_security_group" "lab" {
  name   = "rotation-lab"
  vpc_id = data.aws_vpc.default.id
  ingress {
    from_port = 5432
    to_port   = 5432
    protocol  = "tcp"
    self      = true
  }
  ingress {
    from_port = 443
    to_port   = 443
    protocol  = "tcp"
    self      = true
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "random_password" "master" {
  length  = 24
  special = false
}

resource "random_password" "app" {
  length  = 24
  special = false
}

resource "aws_db_instance" "db" {
  identifier             = "rotation-lab"
  engine                 = "postgres"
  instance_class         = "db.t4g.micro"
  allocated_storage      = 20
  db_name                = "app"
  username               = "dbadmin"
  password               = random_password.master.result
  vpc_security_group_ids = [aws_security_group.lab.id]
  skip_final_snapshot    = true
}

# lets the rotation function reach Secrets Manager privately
resource "aws_vpc_endpoint" "sm" {
  vpc_id              = data.aws_vpc.default.id
  service_name        = "com.amazonaws.ap-south-1.secretsmanager"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = data.aws_subnets.default.ids
  security_group_ids  = [aws_security_group.lab.id]
  private_dns_enabled = true
}

resource "aws_secretsmanager_secret" "master" {
  name_prefix = "lab/master-"
}

resource "aws_secretsmanager_secret_version" "master" {
  secret_id = aws_secretsmanager_secret.master.id
  secret_string = jsonencode({
    engine   = "postgres"
    host     = aws_db_instance.db.address
    port     = 5432
    dbname   = "app"
    username = "dbadmin"
    password = random_password.master.result
  })
}

resource "aws_secretsmanager_secret" "app" {
  name_prefix = "lab/app-"
}

resource "aws_secretsmanager_secret_version" "app" {
  secret_id = aws_secretsmanager_secret.app.id
  secret_string = jsonencode({
    engine    = "postgres"
    host      = aws_db_instance.db.address
    port      = 5432
    dbname    = "app"
    username  = "appuser"
    password  = random_password.app.result
    masterarn = aws_secretsmanager_secret.master.arn
  })
  lifecycle {
    ignore_changes = [secret_string]
  }
}

resource "aws_serverlessapplicationrepository_cloudformation_stack" "rotation" {
  name           = "rotation-lab"
  application_id = "arn:aws:serverlessrepo:us-east-1:297356227824:applications/SecretsManagerRDSPostgreSQLRotationMultiUser"
  capabilities   = ["CAPABILITY_IAM", "CAPABILITY_RESOURCE_POLICY"]
  parameters = {
    endpoint            = "https://secretsmanager.ap-south-1.amazonaws.com"
    functionName        = "rotation-lab"
    superuserSecretArn  = aws_secretsmanager_secret.master.arn
    vpcSubnetIds        = join(",", data.aws_subnets.default.ids)
    vpcSecurityGroupIds = aws_security_group.lab.id
  }
}

output "app_secret" {
  value = aws_secretsmanager_secret.app.name
}

output "rotation_lambda" {
  value = aws_serverlessapplicationrepository_cloudformation_stack.rotation.outputs["RotationLambdaARN"]
}
```

**Create the first app user** before rotating. In the console, open **CloudShell → create a VPC environment** using the default VPC and the `rotation-lab` security group. A CloudShell VPC environment in a default public subnet has no internet access, so copy the two passwords from Secrets Manager in the console.

```bash
psql "host=<db-host> dbname=app user=dbadmin"
# in psql:
#   CREATE ROLE appuser LOGIN PASSWORD '<app-password>';
#   GRANT CONNECT ON DATABASE app TO appuser;
```

**Rotate:**
```bash
aws secretsmanager rotate-secret --secret-id <app-secret> \
  --rotation-lambda-arn <rotation-lambda> --rotation-rules AutomaticallyAfterDays=30
aws secretsmanager describe-secret --secret-id <app-secret>
aws secretsmanager list-secret-version-ids --secret-id <app-secret>
aws logs tail /aws/lambda/rotation-lab --since 15m
```

After the first rotation the current user should be `appuser_clone`.

**Client that survives rotation** (needs `boto3` and `psycopg2`, and network access to the database):
```python
import json
import boto3
import psycopg2

client = boto3.client("secretsmanager", region_name="ap-south-1")
cache = {}


def get_secret(name, refresh=False):
    if refresh or name not in cache:
        value = client.get_secret_value(SecretId=name)["SecretString"]
        cache[name] = json.loads(value)
    return cache[name]


def connect(name):
    for refresh in (False, True):
        s = get_secret(name, refresh)
        try:
            return psycopg2.connect(host=s["host"], dbname=s["dbname"],
                                    user=s["username"], password=s["password"])
        except psycopg2.OperationalError:
            if refresh:
                raise
```

### Console
1. **Secrets Manager → Store a new secret → Credentials for Amazon RDS database**, then **Rotation → Edit**, choose the alternating-users strategy.
2. **WAF → Create web ACL**: associate an ALB, add a managed rule group in Count mode and a rate-based rule.
3. **IAM → Access Analyzer → Create analyzer** (external access), then review findings.

### Clean up for sections 3 and 4
Run `terraform destroy` in each lab folder. The log bucket must be emptied first, including old versions. Turn off Config, Security Hub CSPM, Inspector and GuardDuty if you enabled them only for practice, and delete the CloudShell VPC environment.

---

# 5. Reliability and DR

The code in sections 5 to 7 has not been run against AWS or GitHub.

## 5.1 Multi-Region and replication [Working]

| | Active-passive | Active-active |
|---|---|---|
| Traffic | Primary Region only | Both Regions |
| Failover | Promote and redirect | Route away from the failed Region |
| Data | Simpler | Conflicts must be handled |
| Cost and complexity | Lower | Higher |

- **Route 53:** failover records use health checks. DNS caching delays the switch.
- **S3 CRR:** needs versioning on both buckets and an IAM role. Existing objects need Batch Replication.
- **RDS:** cross-Region read replicas are asynchronous and are promoted during failover.
- **DynamoDB global tables:** multiple writable Regions. In the default eventual consistency mode, the last writer wins.
- **Lag** determines how much data you can lose.

### Exercise: two-Region design
```text
Route 53 failover
├── Mumbai (primary):   ALB → EKS → RDS primary → S3
└── Singapore (standby): ALB → EKS → RDS replica → S3 replica
```

| Possible blocker | Check |
|---|---|
| Images only in one Region | ECR replication |
| Secrets or KMS keys missing | Secret replicas, keys in both Regions |
| Database still read-only | Promotion step and new endpoint |
| Certificate missing | ACM certificate in the standby Region |
| Capacity or quota too low | Service quotas, node scaling |
| Pipeline or identity tied to primary | Can you deploy while it is down? |

### Console
Check **S3 → Management → Replication rules**, **RDS → Actions → Create read replica** and **Route 53 → Health checks**.

## 5.2 DR strategy and testing [Working]

- **RTO:** how long recovery may take. **RPO:** how much data, measured in time, you may lose.

| Strategy | Standby contains | Recovery | Cost |
|---|---|---|---|
| Backup and restore | Backups | Slowest | Lowest |
| Pilot light | Data and core infrastructure | Faster | Low |
| Warm standby | Scaled-down full stack | Fast | Medium |
| Active-active | Full live stack | Fastest | Highest |

**Runbook:** declare → freeze changes → restore or promote → deploy → validate data and app → redirect traffic → record times → plan failback.

### Lab: restore drill (`main.tf`)
```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_dynamodb_table" "orders" {
  name         = "dr-orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"
  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_backup_vault" "lab" {
  name          = "dr-lab"
  force_destroy = true
}

resource "aws_iam_role" "backup" {
  name = "dr-lab-backup"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "backup.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "backup" {
  for_each   = toset(["Backup", "Restores"])
  role       = aws_iam_role.backup.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyFor${each.key}"
}
```

```bash
terraform init && terraform apply
aws dynamodb put-item --table-name dr-orders --item '{"id":{"S":"1"}}'
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
ROLE=arn:aws:iam::$ACCOUNT:role/dr-lab-backup
aws backup start-backup-job --backup-vault-name dr-lab --iam-role-arn $ROLE \
  --resource-arn arn:aws:dynamodb:ap-south-1:$ACCOUNT:table/dr-orders
aws backup list-recovery-points-by-backup-vault --backup-vault-name dr-lab

# after the backup completes: write more data, then "lose" the table
aws dynamodb put-item --table-name dr-orders --item '{"id":{"S":"2"}}'
date; aws dynamodb delete-table --table-name dr-orders
```

Restore the recovery point to `dr-orders-restored` in the console (**AWS Backup → Vaults → dr-lab → Restore**, using the `dr-lab-backup` role). Then:

```bash
aws dynamodb scan --table-name dr-orders-restored; date
```

- **Actual RTO:** time from deletion to validated data.
- **Actual RPO:** time between the backup and the deletion. Item 2 should be missing.

Delete the restored table and recovery points, then run `terraform destroy`.

---

# 6. Terraform

## 6.1 State, modules and multi-account [Deep]

- **Remote state:** S3 with versioning, encryption and restricted access. `use_lockfile = true` gives native locking.
- **Isolation:** separate state for each environment. Workspaces share one backend and are easy to mix up.
- **Modules:** pin versions.
- **Import:** `import` blocks bring existing resources under management.

### Lab: multi-environment repo
```text
repo/
├── bootstrap/        state bucket
├── modules/bucket/   main.tf
└── envs/
    ├── dev/          main.tf
    └── prod/         main.tf
```

`bootstrap/main.tf`:
```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "state" {
  bucket_prefix = "tfstate-"
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

output "bucket" {
  value = aws_s3_bucket.state.id
}
```

`modules/bucket/main.tf`:
```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "Use dev or prod."
  }
}

resource "aws_s3_bucket" "this" {
  bucket_prefix = "app-${var.environment}-"
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "name" {
  value = aws_s3_bucket.this.id
}
```

`envs/dev/main.tf` (for prod, change the key and environment):
```hcl
terraform {
  required_version = ">= 1.11"
  backend "s3" {
    bucket       = "REPLACE_WITH_STATE_BUCKET"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"
  # for another account, add an assume_role block with its deploy role
}

module "bucket" {
  source      = "../../modules/bucket"
  environment = "dev"
}
```

### Recover from a bad state operation
```bash
cd envs/dev && terraform init && terraform apply
terraform state pull > backup.tfstate           # keep this file out of Git
terraform state rm module.bucket.aws_s3_bucket.this
terraform plan                                  # wants to create a new bucket
```

Do not apply. Add this to `main.tf`, using the real bucket name, then plan and apply:

```hcl
import {
  to = module.bucket.aws_s3_bucket.this
  id = "REAL_BUCKET_NAME"
}
```

You can also restore an earlier state version from S3. For a stuck lock, confirm no run is active, then use `terraform force-unlock <lock-id>`.

## 6.2 CI/CD, drift and policy [Deep]

- **OIDC:** short-lived credentials, with no stored AWS keys.
- **Plan and apply:** separate roles and jobs, with approval before apply.
- **Drift:** `terraform plan -detailed-exitcode` returns 0 for no changes, 1 for error and 2 for changes.
- **Gates:** `fmt`, `validate`, `test`, then policy checks on the plan.

### OIDC role
Check your repository's subject claim format. Newer repositories include numeric owner and repository IDs, for example `repo:org@123/repo@456:ref:refs/heads/main`.

```hcl
variable "github_sub" {
  type        = list(string)
  description = "Allowed subject claims for the main branch and pull requests"
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

resource "aws_iam_role" "plan" {
  name = "gha-plan"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = var.github_sub
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "plan" {
  role       = aws_iam_role.plan.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

variable "state_bucket" {
  type = string
}

# plan takes the state lock, so it must write and delete the lock object
resource "aws_iam_role_policy" "plan_lock" {
  name = "state-lock"
  role = aws_iam_role.plan.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:PutObject", "s3:DeleteObject"]
      Resource = "arn:aws:s3:::${var.state_bucket}/*.tflock"
    }]
  })
}
```

### Policy (`policy/s3.rego`)
```rego
package main

flags := ["block_public_acls", "block_public_policy", "ignore_public_acls", "restrict_public_buckets"]

deny contains msg if {
  r := input.resource_changes[_]
  r.type == "aws_s3_bucket_public_access_block"
  flag := flags[_]
  r.change.after[flag] == false
  msg := sprintf("%s: %s must be true", [r.address, flag])
}
```

This checks only public access block settings. A production policy should also require the block to exist.

### Test (`modules/bucket/bucket.tftest.hcl`)
```hcl
mock_provider "aws" {}

run "blocks_public_access" {
  command = plan
  variables {
    environment = "dev"
  }
  assert {
    condition     = aws_s3_bucket_public_access_block.this.block_public_policy
    error_message = "Public policies must be blocked."
  }
}
```

### Pipeline (`.github/workflows/terraform.yml`)
```yaml
name: terraform
on:
  pull_request:
  schedule:
    - cron: "0 2 * * *"
permissions:
  id-token: write
  contents: read
jobs:
  plan:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: envs/dev
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.PLAN_ROLE_ARN }}
          aws-region: ap-south-1
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
      - run: terraform fmt -check -recursive ../..
      - run: terraform init
      - run: terraform validate
      - name: Unit tests
        working-directory: modules/bucket
        run: terraform init && terraform test
      - name: Plan
        run: |
          set +e
          terraform plan -out=tfplan -detailed-exitcode
          code=$?
          if [ "$code" = "1" ]; then exit 1; fi
          if [ "$code" = "2" ] && [ "${{ github.event_name }}" = "schedule" ]; then
            echo "Drift or unapplied change"; exit 1
          fi
      - name: Policy check
        run: |
          terraform show -json tfplan > plan.json
          docker run --rm -v "$PWD:/w" -v "$GITHUB_WORKSPACE/policy:/policy" -w /w \
            openpolicyagent/conftest test plan.json --policy /policy
```

This covers planning only. Add a separate apply job with a write role, a protected environment and manual approval.

**Verify:** set `block_public_policy = false` in the module and open a pull request. It should fail. For drift, change a managed setting in the console and run the scheduled job.

### Console
Inspect **IAM → Identity providers**, the role's trust policy, and state versions in **S3 → Show versions**.

---

# 7. Operations

## 7.1 Observability [Deep]

| Signal | Answers |
|---|---|
| Metrics | Is something wrong? |
| Traces | Where is it slow? |
| Logs | Why did it happen? |

A trace is made of spans. Put the trace ID in logs to connect the two.

### Lab: find a latency problem (local, needs Docker)
`app.py`:
```python
import os
import time
import requests
from flask import Flask

app = Flask(__name__)


@app.get("/")
def front():
    return requests.get(os.environ["BACKEND"], timeout=5).text


@app.get("/work")
def work():
    time.sleep(float(os.getenv("DELAY", "0")))
    return "ok"
```

`Dockerfile`:
```dockerfile
FROM python:3.12-slim
RUN pip install flask requests opentelemetry-distro opentelemetry-exporter-otlp \
 && opentelemetry-bootstrap -a install
COPY app.py .
CMD ["opentelemetry-instrument", "flask", "--app", "app", "run", "--host=0.0.0.0", "--port=8000"]
```

`compose.yaml`:
```yaml
x-otel: &otel
  OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4318
  OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
  OTEL_METRICS_EXPORTER: none
  OTEL_LOGS_EXPORTER: none
services:
  jaeger:
    image: jaegertracing/jaeger:latest
    ports: ["16686:16686"]
  front:
    build: .
    ports: ["8000:8000"]
    environment:
      <<: *otel
      OTEL_SERVICE_NAME: front
      BACKEND: http://back:8000/work
  back:
    build: .
    environment:
      <<: *otel
      OTEL_SERVICE_NAME: back
      DELAY: "1.5"
```

```bash
docker compose up --build -d
curl http://localhost:8000/
```

Open `http://localhost:16686`, find the `front` trace and see that the `back` span holds the delay. Then run `docker compose down`.

### CloudWatch Logs Insights
```text
fields @timestamp, trace_id, path, duration_ms
| filter duration_ms > 1000
| sort @timestamp desc
| limit 20
```

This assumes JSON logs with these fields.

## 7.2 SLOs and incidents [Working]

- **SLI:** the measurement. **SLO:** the target. **SLA:** the contract.
- **Error budget:** 1 minus the SLO. At 99.9% over 30 days, that is 43.2 minutes of full outage.
- **Burn rate:** observed error ratio divided by the allowed ratio.

| Burn rate | Windows | Action |
|---|---|---|
| 14.4 | 1 h and 5 min | Page |
| 6 | 6 h and 30 min | Page |
| 1 | 3 days and 6 h | Ticket |

### Exercise: example answer for a checkout API
| SLI | SLO over 30 days |
|---|---|
| Requests without a 5xx | 99.9% |
| Requests faster than 500 ms | 95% |

| Budget left | Release policy |
|---|---|
| Over 50% | Normal |
| 10 to 50% | Smaller, progressive releases |
| Under 10% | Reliability and security fixes only |

**Priority:** SEV1 for a critical journey down, SEV2 for major degradation, SEV3 for limited impact.

### Console
**CloudWatch → Alarms → Create alarm**: use metric math for errors divided by requests, one alarm per window, then a composite alarm that needs both.

## 7.3 Systems Manager [Working]

- **Session Manager:** shell access with IAM control and no open SSH port.
- **A managed node needs** the agent, an instance role and network access to Systems Manager.

### Lab: manage an instance without SSH
1. Create a role for EC2 with `AmazonSSMManagedInstanceCore`.
2. Launch a small Amazon Linux 2023 instance with that role, outbound access and no inbound rules.
3. Run:

```bash
aws ssm describe-instance-information
CMD=$(aws ssm send-command --instance-ids <instance-id> \
  --document-name AWS-RunShellScript --parameters 'commands=["uptime","df -h"]' \
  --query Command.CommandId --output text)
aws ssm get-command-invocation --command-id $CMD --instance-id <instance-id>
aws ssm start-session --target <instance-id>   # needs the Session Manager plugin
```

4. Remove the role, watch the node go offline after a while, then restore it.
5. Terminate the instance.

---

# 8. FinOps

## 8.1 FinOps and cost optimisation [Working]

FinOps makes engineering, finance and product teams share responsibility for cloud spend. It runs as a loop: **inform** (see who spends what) → **optimise** (reduce waste and rates) → **operate** (budgets, reviews, ownership).

Total cost = usage × rate. Cut usage first, then commit to a discount on what remains.

### Allocation
- **Accounts** give the clearest split.
- **Cost allocation tags:** for example `team`, `env`, `service`. Activate them in Billing.
- **Cost categories:** rules that group accounts, tags and services into business units.
- **Showback** reports a team's cost. **Chargeback** bills it to them.

### Pricing options

| Option | Commitment | Flexibility | Use for |
|---|---|---|---|
| On-Demand | None | Full | Spiky or short-lived work |
| Compute Savings Plan | 1 or 3 years of hourly spend | EC2, Fargate, Lambda, across Regions | Steady compute |
| EC2 Instance Savings Plan | 1 or 3 years | One instance family in one Region | Stable fleets, bigger discount |
| Reserved Instances | 1 or 3 years | Service specific | RDS, ElastiCache and similar |
| Spot | None | Can be interrupted | Stateless and batch work |

Database Savings Plans also exist; compare them with Reserved Instances for your engine.

### EKS cost

| Lever | Action |
|---|---|
| Requests | Compare with real usage (`kubectl top`, VPA in recommendation mode) and lower them |
| Bin packing | Karpenter consolidation |
| Spot | For workloads that tolerate interruption, with several instance types |
| Graviton | Build arm64 images, then allow arm64 nodes |
| Idle environments | Scale non-production down out of hours |
| Version | Upgrade before extended support charges start |
| Allocation | Split cost allocation data, by namespace and workload |

### Network, storage and logs
- **NAT:** use gateway endpoints for S3 and DynamoDB. Interface endpoints have hourly charges, so compare first.
- **Transfer:** watch cross-AZ, cross-Region and internet egress.
- **S3:** lifecycle old data to cheaper classes, expire old versions and incomplete uploads.
- **EBS:** move gp2 to gp3, delete unattached volumes and old snapshots.
- **Logs:** set retention on every log group.

### Cost Explorer basics
Cost Explorer shows where money went, how it is trending and a forecast. Data is not real time: it refreshes about once a day. The console is free to use, while each API request is charged.

| Term | Meaning |
|---|---|
| Granularity | Daily or monthly view (finer detail is optional) |
| Group by | Split cost by service, account, Region, usage type or tag |
| Filter | Narrow to one part, such as one service |
| Unblended cost | Charges as billed on the day they occur |
| Amortized cost | Spreads upfront and commitment fees over the period they cover |
| Usage type | What exactly was billed, such as NAT Gateway bytes |
| Cost allocation tag | A tag activated for billing, such as `team` or `env` |

- **Coverage:** how much eligible usage a Savings Plan or reservation covers.
- **Utilization:** how much of the commitment you actually use.

| Tool | Use it to |
|---|---|
| Cost Explorer | Analyse and forecast |
| Budgets | Alert when cost or usage crosses a threshold |
| Cost Anomaly Detection | Flag unusual spend |
| Cost and Usage Reports (Data Exports) | Get detailed line items to query |
| Compute Optimizer | Get right-sizing suggestions |

### Console: investigate with Cost Explorer
1. **Billing and Cost Management → Cost Explorer** (enable it if asked).
2. Set the last 30 days, **Daily**, **Group by: Service**.
3. Filter to the service that jumped, then group by **Usage type**.
4. Group by **Linked account**, **Region** or a tag to find the owner.

### Exercise: cost spike
```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-27 \
  --granularity DAILY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

Forecast the next month (needs enough billing history; the usage query's end date is exclusive):

```bash
aws ce get-cost-forecast --time-period Start=$(date +%F),End=2027-01-31 \
  --granularity MONTHLY --metric UNBLENDED_COST
```

Find the service and day that changed, group by usage type, then check deployments from that day.

| Finding (example) | Action | Reliability check |
|---|---|---|
| NAT processing up | S3 gateway endpoint, inspect traffic | Route changes tested |
| Idle volumes or load balancers | Snapshot and remove | Owner confirms |
| Oversized nodes | Right-size from usage data | Keep failover headroom |
| Logs growing | Set retention, lower noisy levels | Meet audit requirements |

### Lab: guardrails in Terraform
Cost anomaly detection allows limited service monitors per account. If one already exists, reuse or import it.

```hcl
provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = { team = "platform", env = "lab" }
  }
}

variable "email" {
  type = string
}

resource "aws_budgets_budget" "monthly" {
  name         = "lab-monthly"
  budget_type  = "COST"
  limit_amount = "50"
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = [var.email]
  }
}

resource "aws_ce_anomaly_monitor" "services" {
  name              = "lab-services"
  monitor_type      = "DIMENSIONAL"
  monitor_dimension = "SERVICE"
}

resource "aws_ce_anomaly_subscription" "daily" {
  name             = "lab-anomalies"
  frequency        = "DAILY"
  monitor_arn_list = [aws_ce_anomaly_monitor.services.arn]

  subscriber {
    type    = "EMAIL"
    address = var.email
  }

  threshold_expression {
    dimension {
      key           = "ANOMALY_TOTAL_IMPACT_ABSOLUTE"
      match_options = ["GREATER_THAN_OR_EQUAL"]
      values        = ["10"]
    }
  }
}
```

S3 lifecycle rule, to add to any lab bucket:

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "lab" {
  bucket = "REPLACE_WITH_BUCKET"
  rule {
    id     = "tidy"
    status = "Enabled"
    filter {}
    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    noncurrent_version_expiration {
      noncurrent_days = 30
    }
    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}
```

### Find waste
```bash
aws ec2 describe-volumes --filters Name=status,Values=available
aws ec2 describe-volumes --filters Name=volume-type,Values=gp2
aws ec2 describe-addresses
aws logs describe-log-groups --query 'logGroups[?retentionInDays==null].logGroupName'
kubectl top pods -A
```

### Estimate before you build
Price planned changes with the AWS Pricing Calculator, or add a tool such as Infracost to pull requests.

### Exercise: cost plan for the EKS lab cluster
1. List the cost parts: control plane, nodes, NAT Gateway, ALB, EBS, logs, data transfer.
2. Estimate a month for each.
3. Propose changes and fill in this table.

| Change | Monthly saving | Reliability risk | Effort | Rollback |
|---|---|---|---|---|
| | | | | |

4. Order by saving against risk. Right-size before buying a Savings Plan.

---

# Lab rules
- Use Terraform to build, the CLI to troubleshoot and the Console to inspect.
- Destroy billable resources after each session.
- Keep lab shortcuts separate from production practice.
