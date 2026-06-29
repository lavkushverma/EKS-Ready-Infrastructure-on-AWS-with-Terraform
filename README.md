# 🚀 EKS-Ready Infrastructure on AWS with Terraform

[![Terraform](https://img.shields.io/badge/Terraform-≥1.3.0-7B42BC?logo=terraform)](https://terraform.io)
[![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazon-aws)](https://aws.amazon.com/eks/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> Production-ready Terraform code to provision a **VPC + EKS Cluster + Managed Node Group** on AWS — fully tagged for Kubernetes, multi-AZ, and HA.

---

## 📐 Architecture

```
AWS Region: ap-south-1
│
├── VPC (10.0.0.0/16)
│   ├── AZ-1 (ap-south-1a)
│   │   ├── Public Subnet  → Internet Gateway → Internet
│   │   ├── NAT Gateway
│   │   └── Private Subnet → NAT Gateway → Internet
│   │
│   └── AZ-2 (ap-south-1b)
│       ├── Public Subnet  → Internet Gateway → Internet
│       ├── NAT Gateway
│       └── Private Subnet → NAT Gateway → Internet
│
└── EKS Cluster
    ├── Control Plane (AWS Managed)
    └── Managed Node Group (t3.medium × 2)
```

---

## 📁 Project Structure

```
eks-terraform/
├── modules/
│   ├── vpc/
│   │   ├── main.tf           # VPC, Subnets, IGW, NAT, Route Tables
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── eks/
│       ├── main.tf           # EKS Cluster, Node Group, IAM Roles
│       ├── variables.tf
│       └── outputs.tf
├── main.tf                   # Root module — wires everything together
├── variables.tf              # Input variables
├── outputs.tf                # Key outputs (cluster name, kubeconfig cmd)
├── terraform.tfvars.example  # Example variable values
├── versions.tf               # Provider & Terraform version constraints
├── .gitignore
├── .terraform-docs.yml
├── CONTRIBUTING.md
└── README.md
```

---

## ✅ What's Included

| Component | Details |
|-----------|---------|
| **VPC** | `10.0.0.0/16` CIDR, DNS hostnames + resolution enabled |
| **Subnets** | 2× Public + 2× Private across 2 AZs |
| **Internet Gateway** | Attached to VPC for public subnet egress |
| **NAT Gateways** | One per AZ (high availability) |
| **Route Tables** | Separate public + per-AZ private route tables |
| **EKS Cluster** | Managed control plane, latest Kubernetes |
| **Node Group** | Managed, `t3.medium`, auto-scaling 1–3 |
| **IAM Roles** | Cluster role + Node role with required policies |
| **EKS Tags** | `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb` |

---

## 🔧 Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Terraform | ≥ 1.3.0 | [terraform.io](https://developer.hashicorp.com/terraform/install) |
| AWS CLI | ≥ 2.x | [aws.amazon.com/cli](https://aws.amazon.com/cli/) |
| kubectl | ≥ 1.27 | [kubernetes.io](https://kubernetes.io/docs/tasks/tools/) |

Configure AWS credentials:
```bash
aws configure
# or
export AWS_ACCESS_KEY_ID="your-key"
export AWS_SECRET_ACCESS_KEY="your-secret"
export AWS_DEFAULT_REGION="ap-south-1"
```

---

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/eks-terraform.git
cd eks-terraform
```

### 2. Set variables
```bash
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values
```

### 3. Initialize Terraform
```bash
terraform init
```

### 4. Preview changes
```bash
terraform plan
```

### 5. Apply
```bash
terraform apply
```
> ⏱ Takes ~15–20 minutes (EKS control plane + nodes)

### 6. Configure kubectl
```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-eks-cluster
```

### 7. Verify nodes
```bash
kubectl get nodes
```

---

## ⚙️ Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `region` | `ap-south-1` | AWS region |
| `cluster_name` | `my-eks-cluster` | EKS cluster name |
| `vpc_cidr` | `10.0.0.0/16` | VPC CIDR block |
| `node_instance_type` | `t3.medium` | EC2 instance type for nodes |
| `node_desired_size` | `2` | Desired number of worker nodes |
| `node_max_size` | `3` | Maximum number of worker nodes |
| `node_min_size` | `1` | Minimum number of worker nodes |

See [`variables.tf`](variables.tf) and [`terraform.tfvars.example`](terraform.tfvars.example) for full list.

---

## 📤 Outputs

| Output | Description |
|--------|-------------|
| `vpc_id` | ID of the created VPC |
| `public_subnet_ids` | List of public subnet IDs |
| `private_subnet_ids` | List of private subnet IDs |
| `cluster_name` | EKS cluster name |
| `cluster_endpoint` | EKS API server endpoint |
| `cluster_ca_certificate` | Base64-encoded cluster CA certificate |
| `kubeconfig_command` | Ready-to-run `aws eks update-kubeconfig` command |

---

## 🏷️ Important: EKS Subnet Tagging

When attaching the cluster, subnets must carry:

```hcl
# Public subnets (for ALB / public Load Balancers)
"kubernetes.io/role/elb" = "1"

# Private subnets (for internal Load Balancers / worker nodes)
"kubernetes.io/role/internal-elb" = "1"

# Both subnet types (added automatically by this module)
"kubernetes.io/cluster/<cluster-name>" = "shared"
```

This is handled automatically by the Terraform code in this repo.

---

## 🗑️ Destroy

```bash
terraform destroy
```

> ⚠️ This will delete all resources including the EKS cluster and VPC.

---

## 🔐 Security Notes

- Worker nodes run in **private subnets** — no direct internet access
- NAT Gateways allow outbound internet (for pulling container images)
- No SSH key on nodes by default — use **AWS Systems Manager Session Manager** for shell access
- Restrict EKS API endpoint access in production using `public_access_cidrs`

---

## 🗺️ Roadmap / Optional Enhancements

- [ ] Private EKS cluster (API endpoint private only)
- [ ] VPC Endpoints (ECR, S3, STS, EC2, CloudWatch)
- [ ] IRSA (IAM Roles for Service Accounts)
- [ ] AWS Load Balancer Controller
- [ ] Cluster Autoscaler
- [ ] CloudWatch Container Insights
- [ ] Karpenter node provisioner

---

## 🤝 Contributing

PRs and issues are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 📄 License

[MIT](LICENSE) © 2024
