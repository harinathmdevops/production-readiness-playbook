# OmniPOS Cloud Platform: Enterprise DevOps & AWS Architecture Blueprint (7K → 1M Devices)

> **Executive Summary:** This playbook provides the end-to-end AWS cloud architecture, Infrastructure-as-Code (OpenTofu), GitOps CI/CD pipelines, security boundaries, and operational runbooks to scale **OmniPOS**—our retail, hospitality, restaurant, and hotel ordering platform—from **7,000+ Android POS/KDS tablets across ~2,500 locations** up to **1,000,000 connected devices** and high-concurrency web traffic. By combining **Amazon EKS with Karpenter (Graviton ARM64)**, a **hybrid Aurora PostgreSQL + DynamoDB + Valkey data layer**, **AWS IoT Core (MQTT)** for sub-second KDS routing, and **ringed MDM OTA rollouts**, this design minimizes licensing overhead, isolates third-party payment metadata, and allows a **68-person organization** to operate with enterprise automation today while scaling teams effortlessly tomorrow.

---

## Table of Contents
1. [End-to-End Cloud & Edge Architecture](#1-end-to-end-cloud--edge-architecture)
2. [Repository & Branching Architecture](#2-repository--branching-architecture)
3. [Architecture Decision Records (ADRs)](#3-architecture-decision-records-adrs)
4. [AWS Multi-Account Landing Zone & Team IAM Model (68 → 500+ Staff)](#4-aws-multi-account-landing-zone--team-iam-model-68--500-staff)
5. [4-Tier VPC & Payment-Metadata Isolation](#5-4-tier-vpc--payment-metadata-isolation)
6. [OpenTofu (Terraform) Infrastructure-as-Code Modules](#6-opentofu-terraform-infrastructure-as-code-modules)
7. [CircleCI to GitHub Actions Migration & Policy Dry-Runs](#7-circleci-to-github-actions-migration--policy-dry-runs)
8. [GitOps Canary Rollouts & Android MDM Ringed OTA Pipeline](#8-gitops-canary-rollouts--android-mdm-ringed-ota-pipeline)
9. [1M-Scale Observability, Log Masking & Regional Promo Caching](#9-1m-scale-observability-log-masking--regional-promo-caching)
10. [P1 Incident & Blast-Radius Containment Runbooks](#10-p1-incident--blast-radius-containment-runbooks)

---

## 1. End-to-End Cloud & Edge Architecture

The platform uses a **Cloud-Primary, Edge-Resilient** model:
* **Online Mode (Normal):** Android POS tablets and web clients communicate via **CloudFront / ALB** and **AWS IoT Core (MQTT)** to **Amazon EKS (Graviton)** microservices. Orders persist in **Aurora PostgreSQL**, KDS screens receive kitchen tickets in **<300ms**, and customers receive real-time preparation/delivery ETAs.
* **Offline Mode (WAN/ISP Outage):** POS tablets buffer orders in local encrypted **SQLite/Room** and dispatch tickets directly to in-store KDS screens over **local store Wi-Fi/LAN (mDNS + local WebSocket)**, automatically reconciling with AWS once connectivity returns.

```mermaid
flowchart TB
    subgraph Store["Store Edge (~2,500 Locations -> 1M Devices)"]
        POS["Android POS Tablets<br/>(SQLite Offline Queue)"]
        KDS["Kitchen Display System (KDS)<br/>& Delivery Screens"]
        CardReader["3rd-Party Card Readers<br/>(External Payment API)"]
        POS <-->|"Local Store LAN Fallback<br/>(mDNS / WebSocket)"| KDS
        POS -.->|"Tokenized Payment"| CardReader
    end

    Web["Web & Mobile Customers"]

    subgraph AWS["AWS Cloud (Cell-Based Multi-Region)"]
        CF["Amazon CloudFront + WAF"]
        IoT["AWS IoT Core (MQTT Broker)<br/>Store-Scoped Topic Policies"]
        ALB["Application Load Balancer"]

        subgraph EKS["Amazon EKS + Karpenter (Graviton ARM64)"]
            OrderSvc["Order & Inventory Service"]
            PromoSvc["Regional / City / Store<br/>Promo Engine"]
            PayProxy["Payment Terminal Proxy<br/>(Tainted Isolated Nodes)"]
        end

        subgraph Data["Hybrid Data & Caching Layer"]
            Valkey["ElastiCache Valkey<br/>(<1ms Promo & Menu Cache)"]
            Dynamo["Amazon DynamoDB<br/>(1M Device Heartbeats, KDS State, Promos)"]
            Aurora["Amazon Aurora PostgreSQL v2<br/>(ACID Order Ledger & Back-Office)"]
            SQS["Amazon SQS + DLQ"]
        end
    end

    Web --> CF --> ALB --> EKS
    POS <-->|"TLS 1.3 MQTT<br/>(Orders, KDS & ETA Push)"| IoT
    IoT --> SQS --> OrderSvc
    OrderSvc --> Aurora
    OrderSvc --> Dynamo
    OrderSvc -->|"mTLS TCP 443"| PayProxy
    PromoSvc --> Valkey --> Dynamo
```

---

## 2. Repository & Branching Architecture

We enforce a **3-Repository GitOps Topology** to decouple infrastructure provisioning from microservice and tablet application releases:

```text
org/
├── infra-aws-foundation/          # OpenTofu modules: AWS Orgs, VPCs, EKS, Aurora, DynamoDB, IoT Core
│   ├── modules/
│   ├── environments/              # dev/, staging/, prod-cell-01/, pci-isolated/
│   ├── policy/                    # OPA / Conftest Rego security & cost guardrails
│   └── .github/workflows/         # tofu plan, Checkov, OPA policy checks, apply
├── gitops-k8s-fleet/              # ArgoCD ApplicationSets, Argo Rollouts, Karpenter NodePools, NetworkPolicies
│   ├── base/
│   ├── overlays/
│   └── appsets/
└── pos-microservices-monorepo/    # Order API, Menu/Promo Engine, KDS Broker, Android POS/KDS APK pipelines
    ├── services/
    ├── android-pos-client/
    └── .github/workflows/         # Build, test, SBOM, container sign, MDM OTA ringed rollout
```

### Branching Strategy & Automated Safety Gates

| Branch / Tag | Purpose | Automated Dry-Run & Safety Checks | Deployment Target |
| :--- | :--- | :--- | :--- |
| `feature/*` | Developer & IaC feature work | `tofu fmt`, `tofu validate`, `tflint`, `checkov`, `kubeconform`, unit tests | Ephemeral PR validation only |
| `main` | Single source of truth | `tofu plan` + **OPA/Conftest** policy gate, Trivy CVE scan, Cosign signing | Auto-deploys to **`dev`**, promotes to **`staging`** |
| `release/v*` | Production release cut | Manual 2-approver sign-off (`Platform-Admin` + `App-Lead`), smoke tests | Canary rollout to **`prod`** (5% → 25% → 100%) & **MDM Ring 0 → 3** |
| `hotfix/*` | Critical P1 production fix | Fast-track security & syntax check, emergency break-glass approval | Direct canary to **`prod`** / emergency MDM push |

---

## 3. Architecture Decision Records (ADRs)

| Domain | Chosen Solution | Rejected Alternatives | Why Chosen for OmniPOS (7K → 1M Devices) |
| :--- | :--- | :--- | :--- |
| **Compute** | **Amazon EKS + Karpenter (Graviton ARM64)** | ECS Fargate, EC2 ASGs | **35–50% lower compute cost** at 1M scale via Graviton Spot bin-packing + native K8s `NetworkPolicy`. |
| **Edge vs. Cloud** | **Cloud-Primary + Store LAN Tablet Fallback** | On-prem store servers in 2,500+ sites | Eliminates hardware CapEx and truck-roll maintenance across 2,500+ locations using local SQLite + mDNS. |
| **Database** | **Aurora PostgreSQL v2 + DynamoDB + Valkey** | 100% Aurora PostgreSQL | Offloading 1M-device heartbeats & promo reads to DynamoDB + Valkey cuts RDBMS IOPS spend by **~60%**. |
| **CI/CD** | **GitHub Actions (OIDC) + ArgoCD** | CircleCI, AWS CodePipeline | Eliminates per-seat/credit licensing bloat as headcount grows; keyless OIDC removes static IAM secrets. |
| **Observability** | **Grafana Alloy + AMP + Loki (S3) + Tempo** | Datadog, Splunk, 100% CloudWatch | Edge log dropping + tail-based trace sampling avoids runaway per-GB SaaS bills at 1M endpoints. |

---

## 4. AWS Multi-Account Landing Zone & Team IAM Model (68 → 500+ Staff)

```text
AWS Organization Root
├── Management Account (Billing & SCPs only — zero workloads)
├── Security & Log-Archive Account (Immutable S3 log bucket, GuardDuty, SecurityHub, KMS CMKs)
├── Shared-Services Account (Amazon ECR, APK artifact S3 vault, CI/CD runners)
└── Workloads OU
    ├── dev-account
    ├── staging-account
    ├── prod-cell-01-account (Stores 1–1,500 / Regions A–B)
    ├── prod-cell-02-account (Stores 1,501+ / Regions C–D — cell-based blast radius isolation)
    └── pci-metadata-account (Isolated account/VPC for payment terminal IDs & gateway proxies)
```

### Persona-Based IAM Role Segregation
Access is governed via **AWS IAM Identity Center (SSO)** using **5 functional Permission Sets**. Today, engineers in our 68-person team wear multiple hats via time-boxed role assumption (1–4 hours); as dedicated specialists are hired, users are simply reassigned in SSO without rewriting IAM policies:

* **`Platform-Admin`**: Full OpenTofu/EKS lifecycle via CI/CD; break-glass console access requires MFA + Slack audit webhook.
* **`App-Developer`**: Full deployment privileges in `dev`/`staging`; read-only logs/metrics in `prod`; denied VPC, IAM, and KMS modifications.
* **`Database-Admin`**: Manages Aurora schema migrations, snapshots, and DynamoDB GSIs; denied access to masked S3 audit/PII buckets.
* **`Store-NOC-Support`**: Operates Grafana dashboards, MDM tablet fleet rings, and redacted Loki logs; cannot `kubectl exec` into production pods.
* **`Security-Auditor`**: Cross-account read-only compliance posture (`SecurityAudit`) and sole approver for KMS Customer Managed Key (CMK) policy changes.

---

## 5. 4-Tier VPC & Payment-Metadata Isolation

Even though payment processing is offloaded to third-party card readers, storing terminal IDs or transaction metadata requires strict containment so a compromised public/app pod can never reach payment metadata services.

```mermaid
flowchart LR
    Internet((Public Internet)) --> IGW[Internet Gateway]

    subgraph VPC["VPC (10.10.0.0/16 across 3 AZs)"]
        subgraph Pub["Tier 1: Public Subnets (/24)"]
            ALB[AWS ALB]
            NAT[NAT Gateways]
        end

        subgraph App["Tier 2: App-Private Subnets (/20)"]
            EKSApp["EKS General Graviton Nodes<br/>(Order, Menu, Promo, KDS Pods)"]
        end

        subgraph DataTier["Tier 3: Data-Private Subnets (/22 - No 0.0.0.0/0 Route)"]
            AuroraDB[(Aurora PostgreSQL)]
            ValkeyCache[(ElastiCache Valkey)]
            VPCE["Gateway VPC Endpoints(S3 & DynamoDB)"]
        end
        
        subgraph PayTier["Tier 4: Payment-Metadata-Isolated (/24)"]
            NACL{"Stateless NACLOnly TCP 443 from App-Private"}
            PayNode["Bottlerocket Tainted Nodes(Payment Terminal Registry)"]
        end
    end
    ExtPay((3rd-Party Payment Gateway))
    IGW --> ALB --> EKSApp
    EKSApp --> AuroraDB
    EKSApp --> ValkeyCache
    EKSApp --> VPCE
    EKSApp -->|"NetworkPolicy + mTLS"| NACL --> PayNode
    PayNode -->|"Restricted Egress TCP 443"| NAT --> ExtPay
```


6. OpenTofu (Terraform) Infrastructure-as-Code Modules


A. State Backend (environments/prod-cell-01/backend.tf)

Uses native S3 lockfiles (use_lockfile = true) to eliminate DynamoDB lock-table costs, encrypted with a KMS CMK.
```hcl
terraform {
required_version = ">= 1.10.0"
required_providers {
aws = {
source  = "hashicorp/aws"
version = "~> 5.80"
}
}
backend "s3" {
bucket       = "omnipos-tofu-state-prod-cell-01"
key          = "foundation/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
kms_key_id   = "alias/omnipos-tfstate-cmk"
use_lockfile = true
}
}
```

B. 4-Tier VPC & Stateless Payment NACL (modules/network-4tier/main.tf)

```hcl
resource "aws_vpc" "main" {
cidr_block           = "10.10.0.0/16"
enable_dns_hostnames = true
enable_dns_support   = true
tags                 = { Name = "omnipos-vpc" }
}
resource "aws_subnet" "public" {
count             = 3
vpc_id            = aws_vpc.main.id
cidr_block        = cidrsubnet("10.10.0.0/16", 8, count.index) # 10.10.0.0/24 - .2.0/24
availability_zone = element(["us-east-1a", "us-east-1b", "us-east-1c"], count.index)
tags              = { "kubernetes.io/role/elb" = "1" }
}
resource "aws_subnet" "app_private" {
count             = 3
vpc_id            = aws_vpc.main.id
cidr_block        = cidrsubnet("10.10.0.0/16", 4, count.index + 1) # /20 per AZ for 1M scale
availability_zone = element(["us-east-1a", "us-east-1b", "us-east-1c"], count.index)
tags              = { "karpenter.sh/discovery" = "omnipos-eks" }
}
resource "aws_subnet" "data_private" {
count             = 3
vpc_id            = aws_vpc.main.id
cidr_block        = cidrsubnet("10.10.0.0/16", 6, count.index + 16) # Air-gapped from internet
availability_zone = element(["us-east-1a", "us-east-1b", "us-east-1c"], count.index)
}
resource "aws_subnet" "payment_isolated" {
count             = 3
vpc_id            = aws_vpc.main.id
cidr_block        = cidrsubnet("10.10.0.0/16", 8, count.index + 80)
availability_zone = element(["us-east-1a", "us-east-1b", "us-east-1c"], count.index)
tags              = { Compliance = "PCI-Metadata-Boundary" }
}
resource "aws_network_acl" "payment_nacl" {
vpc_id     = aws_vpc.main.id
subnet_ids = aws_subnet.payment_isolated[*].id
ingress {
protocol   = "tcp"
rule_no    = 100
action     = "allow"
cidr_block = "10.10.16.0/19"
from_port  = 443
to_port    = 443
}
ingress {
protocol   = "tcp"
rule_no    = 110
action     = "allow"
cidr_block = "0.0.0.0/0"
from_port  = 1024
to_port    = 65535
}
egress {
protocol   = "tcp"
rule_no    = 100
action     = "allow"
cidr_block = "0.0.0.0/0"
from_port  = 443
to_port    = 443
}
egress {
protocol   = "tcp"
rule_no    = 110
action     = "allow"
cidr_block = "10.10.16.0/19"
from_port  = 1024
to_port    = 65535
}
}
```

C. Karpenter Graviton & Tainted Payment NodePools (modules/eks-karpenter/karpenter-nodepools.yaml)


```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
name: general-graviton-spot
spec:
template:
spec:
requirements:
- key: kubernetes.io/arch
operator: In
values: ["arm64"]
- key: karpenter.sh/capacity-type
operator: In
values: ["spot", "on-demand"]
- key: karpenter.k8s.aws/instance-generation
operator: Gt
values: ["6"]
nodeClassRef:
group: karpenter.k8s.aws
kind: EC2NodeClass
name: app-private-nodeclass
disruption:
consolidationPolicy: WhenEmptyOrUnderutilized
consolidateAfter: 30s
limits:
cpu: 2000

apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
name: payment-metadata-isolated
spec:
template:
spec:
taints:
- key: workload
value: payment-meta
effect: NoSchedule
requirements:
- key: kubernetes.io/arch
operator: In
values: ["arm64"]
- key: karpenter.sh/capacity-type
operator: In
values: ["on-demand"]
nodeClassRef:
group: karpenter.k8s.aws
kind: EC2NodeClass
name: payment-isolated-nodeclass
limits:
cpu: 64
```

D. Hybrid Data Layer: Aurora PostgreSQL v2 + DynamoDB + Valkey (modules/data-hybrid/main.tf)

```hcl
resource "aws_kms_key" "data_cmk" {
description             = "OmniPOS Data Layer CMK"
deletion_window_in_days = 30
enable_key_rotation     = true
}
resource "aws_rds_cluster" "aurora_pg" {
cluster_identifier          = "omnipos-orders-aurora"
engine                      = "aurora-postgresql"
engine_mode                 = "provisioned"
engine_version              = "16.4"
database_name               = "omnipos_core"
master_username             = "omnipos_admin"
manage_master_user_password = true
storage_encrypted           = true
kms_key_id                  = aws_kms_key.data_cmk.arn
backup_retention_period     = 14
deletion_protection         = true
serverlessv2_scaling_configuration {
min_capacity = 1.0  # Low idle cost off-hours
max_capacity = 64.0 # Instant burst for peak dining rush / 1M scale
}
}
resource "aws_dynamodb_table" "device_and_kds_state" {
name         = "OmniPOS-DeviceAndKDSState"
billing_mode = "PAY_PER_REQUEST"
hash_key     = "PK" # STORE#<store_id>#KDS | DEVICE#<tablet_id>
range_key    = "SK"
attribute {
name = "PK"
type = "S"
}
attribute {
name = "SK"
type = "S"
}
ttl {
attribute_name = "ExpiresAt"
enabled        = true
}
server_side_encryption {
enabled     = true
kms_key_arn = aws_kms_key.data_cmk.arn
}
}
resource "aws_dynamodb_table" "promotions" {
name         = "OmniPOS-Promotions"
billing_mode = "PAY_PER_REQUEST"
hash_key     = "ScopeKey" # REGION#US-EAST | CITY#NYC | STORE#STORE-1042
range_key    = "PromoId"
attribute {
name = "ScopeKey"
type = "S"
}
attribute {
name = "PromoId"
type = "S"
}
server_side_encryption {
enabled     = true
kms_key_arn = aws_kms_key.data_cmk.arn
}
}
resource "aws_elasticache_serverless_cache" "valkey_promo_cache" {
engine               = "valkey"
name                 = "omnipos-promo-cache"
major_engine_version = "7"
kms_key_id           = aws_kms_key.data_cmk.arn
}
```

E. Store-Scoped AWS IoT Core MQTT Policy (modules/iot-kds-messaging/main.tf)

```hcl
resource "aws_iot_policy" "pos_kds_tablet_policy" {
name = "OmniPOS-Tablet-Scoped-Policy"
policy = jsonencode({
Version = "2012-10-17"
Statement = [
{
Effect   = "Allow"
Action   = ["iot:Connect"]
Resource = ["arn:aws:iot:::client/$${iot:Connection.Thing.ThingName}"]
},
{
Effect   = "Allow"
Action   = ["iot:Publish", "iot:Receive"]
Resource = ["arn:aws:iot:::topic/omnipos/stores/$${iot:Connection.Thing.Attributes[StoreId]}/orders/"]
},
{
Effect   = "Allow"
Action   = ["iot:Subscribe"]
Resource = ["arn:aws:iot:::topicfilter/omnipos/stores/$${iot:Connection.Thing.Attributes[StoreId]}/orders/"]
}
]
})
}
```


7. CircleCI to GitHub Actions Migration & Policy Dry-Runs


CircleCI → GitHub Actions Mapping


CircleCI Concept	GitHub Actions Equivalent	Benefit
orbs:	aws-actions/configure-aws-credentials@v4 (OIDC)	Eliminates long-lived static AWS IAM keys.
contexts:	GitHub Environments (dev, staging, prod)	Enforces 2-person approval gates on production deploys.
resource_class: large	runs-on: [self-hosted, eks-graviton-spot]	Cuts Docker/Android build compute spend by ~70%.
workflows:	needs: + concurrency: groups	Prevents overlapping tofu apply runs from racing.


OPA Guardrail (policy/security_guardrails.rego) & Workflow (.github/workflows/opentofu-gitops.yml)

```rego
package main
import rego.v1
deny contains msg if {
resource := input.resource_changes[_]
resource.type == "aws_ebs_volume"
not resource.change.after.encrypted
msg := sprintf("SECURITY VIOLATION: EBS volume '%s' must be encrypted.", [resource.address])
}
deny contains msg if {
resource := input.resource_changes[]
resource.type == "aws_security_group_rule"
resource.change.after.type == "ingress"
contains(resource.change.after.cidr_blocks[], "0.0.0.0/0")
resource.change.after.from_port <= 5432
resource.change.after.to_port >= 22
msg := sprintf("SECURITY VIOLATION: '%s' exposes internal ports publicly.", [resource.address])
}
```
```yaml
name: OpenTofu Plan, Policy Check & Apply
on:
pull_request:
paths: ["modules/", "environments/", "policy/"]
push:
branches: [main]
paths: ["modules/", "environments/**"]
permissions:
id-token: write
contents: read
concurrency:
group: tofu-${{ github.ref }}
cancel-in-progress: false
jobs:
dry-run-and-policy:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- uses: aws-actions/configure-aws-credentials@v4
with:
role-to-assume: arn:aws:iam::111122223333:role/OmniPOS-GitHub-TofuPlan-Role
aws-region: us-east-1
- uses: opentofu/setup-opentofu@v1
with:
tofu_version: 1.10.0
- working-directory: environments/prod-cell-01
run: |
tofu fmt -check -recursive
tofu init && tofu validate
tofu plan -out=tfplan.binary
tofu show -json tfplan.binary > tfplan.json
- uses: bridgecrewio/checkov-action@v12
with:
directory: environments/prod-cell-01
soft_fail: false
- run: |
curl -sL github.com | tar xz
./conftest test environments/prod-cell-01/tfplan.json --policy policy/
apply-production:
needs: dry-run-and-policy
if: github.ref == 'refs/heads/main' && github.event_name == 'push'
runs-on: ubuntu-latest
environment: prod-infrastructure
steps:
- uses: actions/checkout@v4
- uses: aws-actions/configure-aws-credentials@v4
with:
role-to-assume: arn:aws:iam::111122223333:role/OmniPOS-GitHub-TofuApply-Role
aws-region: us-east-1
- uses: opentofu/setup-opentofu@v1
with:
tofu_version: 1.10.0
- working-directory: environments/prod-cell-01
run: tofu init && tofu apply -auto-approve
```


8. GitOps Canary Rollouts & Android MDM Ringed OTA Pipeline


A. Argo Rollouts Canary & Zero-Trust NetworkPolicy


```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
name: order-service
namespace: omnipos-core
spec:
replicas: 6
selector:
matchLabels:
app: order-service
template:
metadata:
labels:
app: order-service
spec:
containers:
- name: order-service
image: amazonaws.com
ports:
- containerPort: 8080
strategy:
canary:
steps:
- setWeight: 5
- pause: { duration: 3m }
- analysis:
templates:
- templateName: order-slo-success-rate
- setWeight: 25
- pause: { duration: 5m }
- setWeight: 100

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
name: payment-terminal-proxy-isolation
namespace: omnipos-payment
spec:
podSelector:
matchLabels:
app: payment-terminal-proxy
policyTypes: [Ingress, Egress]
ingress:
- from:
- namespaceSelector:
matchLabels:
kubernetes.io/metadata.name: omnipos-core
podSelector:
matchLabels:
app: order-service
ports:
- protocol: TCP
port: 8443
egress:
- to:
- ipBlock:
cidr: 0.0.0.0/0
except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16]
ports:
- protocol: TCP
port: 443
```

B. Automated Android POS/KDS Tablet Ringed OTA Release (.github/workflows/android-pos-ota.yml)

Releases automatically deploy to Ring 0 (Lab) immediately, then promote to Ring 1 (2% Canary Stores) → Ring 3 (100% Fleet) gated strictly to 02:00–05:00 local store hours with automatic rollback if crash rate exceeds 0.5%.
```yaml
name: Android POS/KDS Tablet Ringed OTA Release
on:
push:
tags: ["pos-android-v*"]
permissions:
id-token: write
contents: read
jobs:
build-and-ota-rollout:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- uses: actions/setup-java@v4
with:
distribution: temurin
java-version: "21"
- name: Build & Sign Release APK
working-directory: android-pos-client
run: |
./gradlew assembleRelease
$ANDROID_HOME/build-tools/35.0.0/apksigner sign 
--ks ${{ secrets.ANDROID_KEYSTORE_PATH }} 
--ks-pass env:KEYSTORE_PASSWORD 
--out app/build/outputs/apk/release/omnipos-tablet-signed.apk 
app/build/outputs/apk/release/app-release-unsigned.apk
- uses: aws-actions/configure-aws-credentials@v4
with:
role-to-assume: arn:aws:iam::111122223333:role/OmniPOS-Android-ArtifactUploader
aws-region: us-east-1
- name: Upload to S3 & Trigger MDM Ring 1 Canary (02:00-05:00 Local Store Window)
run: |
APK_KEY="releases/omnipos-tablet-${{ github.ref_name }}.apk"
aws s3 cp android-pos-client/app/build/outputs/apk/release/omnipos-tablet-signed.apk 
s3://omnipos-tablet-ota-artifacts/${APK_KEY} --sse aws:kms
curl -X POST "${{ secrets.MDM_API_ENDPOINT }}/v1/deployments" 
-H "Authorization: Bearer ${{ secrets.MDM_API_TOKEN }}" 
-H "Content-Type: application/json" 
-d '{
"app_package": "com.omnipos.tablet",
"version_code": "${{ github.run_number }}",
"artifact_url": "omnipos.internal'"${APK_KEY}"'",
"device_group": "ring-1-canary-50-stores",
"install_policy": "MAINTENANCE_WINDOW",
"window_start_local": "02:00",
"window_end_local": "05:00",
"auto_rollback_crash_threshold_pct": 0.5
}'
```



9. 1M-Scale Observability, Log Masking & Regional Promo Caching


A. Grafana Alloy Edge PII & Payment Terminal Redaction (observability/alloy-config.river)

Drops verbose DEBUG logs (~75% volume savings) and redacts card reader serials (TERM-XXXX-XXXX-1234), tokens, and phone numbers in memory before logs reach Loki S3 storage:
hcl loki.process "filter_and_redact" { stage.json { expressions = { level = "level", store_id = "store_id", region = "region", trace_id = "trace_id" } } stage.labels { values = { level = "", region = "" } } stage.drop { source     = "level" expression = "^(debug|trace)$" } stage.replace { expression = "(TERM-[0-9]{4}-[0-9]{4}-)([0-9]{4})" replace    = "TERM-****-****-$2" } stage.replace { expression = "(?i)(authorization|api[_-]?key|token|secret)([\"':=\\s]+)([a-zA-Z0-9._-]+)" replace    = "$1$2[REDACTED]" } stage.replace { expression = "(\\+?[0-9]{1,3}[-.\\s]?)(\\(?[0-9]{3}\\)?[-.\\s]?[0-9]{3}[-.\\s]?)([0-9]{4})" replace    = "$1***-***-$3" } forward_to = [loki.write.loki_s3.receiver] } 

B. Hierarchical Regional / City / Store Promotions Lookup

• Lookup Precedence: Global Base → Region Override → City Override → Store Override (most specific wins).
• Caching Path: CloudFront Edge (60s TTL) → ElastiCache Valkey (<1ms HGETALL promo:REGION:CITY:STORE) → DynamoDB BatchGetItem.
• Real-Time Invalidation: Back-office promo updates trigger a DynamoDB Stream update to Valkey and push a lightweight PROMO_VERSION_BUMP MQTT event to affected stores (omnipos/stores/<store_id>/config).



10. P1 Incident & Blast-Radius Containment Runbooks


Runbook 01: Quarantine a Noisy Store / Rogue Tablet Fleet (Zero Global Impact)

1. Identify the store_id flooding errors in Grafana Loki (30 sec):
   logql topk(5, sum by (store_id) (rate({cell="prod-cell-01", level="error"}[2m])))    
2. Quarantine the store in AWS IoT Core (1 min): Tablets in that store automatically switch to Local Store LAN KDS Mode so kitchen tickets continue flowing while AWS APIs stay protected:
   bash aws iot add-thing-to-thing-group \ --thing-group-name "quarantine-throttled-stores" \ --thing-name "pos-tablet-store-1042-01"    

Runbook 02: Emergency Canary Rollback

bash kubectl argo rollouts abort order-service -n omnipos-core kubectl argo rollouts undo order-service -n omnipos-core 

Runbook 03: Multi-Region Aurora Global Failover (< 1 min RTO)

bash aws rds failover-global-cluster \ --global-cluster-identifier omnipos-global-aurora \ --target-db-cluster-identifier arn:aws:rds:us-west-2:111122223333:cluster:omnipos-orders-aurora-west 