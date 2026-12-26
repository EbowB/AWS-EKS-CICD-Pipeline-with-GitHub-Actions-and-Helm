# AWS EKS Microservice CI/CD Deployment

**GitHub Actions | AWS EKS | IAM OIDC | Kubernetes RBAC | Helm**

## Project Overview

This project demonstrates an automated CI/CD pipeline that validates and deploys a containerized application to Amazon Elastic Kubernetes Service (EKS) using GitHub Actions and Helm.

GitHub Actions authenticates to AWS through OpenID Connect (OIDC), assumes a dedicated IAM deployment role, and accesses EKS through an access entry and namespace-scoped Kubernetes RBAC permissions.

The deployment process uses Helm to manage application resources and verify rollout readiness.

## Architecture
[Open the interactive architecture diagram](https://ebowb.github.io/aws-eks-microservice-cicd/architecture.html)

```mermaid
flowchart TD
    D[Developer] --> G[GitHub repository]
    G --> V[GitHub Actions: Helm lint and manifest rendering]
    V -->|Pull request| P[Validation only]
    V -->|Push to main and validation passes| O[GitHub OIDC → AWS STS]
    O --> I[GitHubActions-EKS-Deploy IAM role]
    I --> E[EKS access entry → github-deployers]
    E --> R[Kubernetes RBAC in the default namespace]
    R --> H[Helm upgrade or install]
    H --> K[Deployment → ReplicaSet → WordPress pods]

    subgraph Traffic [Application traffic]
        C[Client] --> L[AWS load balancer]
        L --> S[Kubernetes LoadBalancer Service]
        S --> W[WordPress pods]
    end
```

### Deployment flow

**Code → CI → AWS authentication → EKS deployment**

1. **Source:** Developer pushes code or opens a pull request against GitHub.
2. **Continuous Integration:** GitHub Actions validates the Helm chart and rendered Kubernetes manifests.
3. **AWS Identity:** GitHub Actions obtains an OIDC token, which AWS STS evaluates against the IAM role's trust policy.
4. **EKS Access:** The assumed IAM role is mapped to the `github-deployers` Kubernetes group through an EKS access entry.
5. **Authorization:** Kubernetes RBAC grants the required namespace-scoped deployment permissions.
6. **Deployment:** Helm upgrades or installs the application and waits for rollout readiness.

### Application traffic flow

**Client → AWS Load Balancer → Kubernetes Service → Application Pods**

The Kubernetes Service of type `LoadBalancer` exposes the application through an AWS-managed load balancer.

## Technology Stack

| Technology | Purpose |
|---|---|
| Amazon EKS | Managed Kubernetes orchestration |
| AWS IAM | Identity and access management |
| AWS OIDC / STS | Federated authentication and temporary credentials |
| EKS Access Entries | IAM-to-Kubernetes identity mapping |
| Kubernetes RBAC | Namespace-scoped authorization |
| GitHub Actions | CI/CD automation |
| Helm | Kubernetes application packaging and deployment |
| kubectl | Kubernetes cluster management |
| eksctl | EKS cluster management |
| Git/GitHub | Source control and version management |
| YAML | Workflow, chart, and Kubernetes configuration |

## CI/CD Pipeline

The GitHub Actions workflow consists of two jobs.

### 1. Validate Helm Chart

- Checks out the repository.
- Installs Helm.
- Runs `helm lint` against the application chart.
- Validates rendered Kubernetes manifests using `helm template`.

### 2. Deploy to AWS EKS

Runs after successful validation on pushes to the `main` branch.

- Authenticates to AWS using GitHub OIDC.
- Assumes the `GitHubActions-EKS-Deploy` IAM role.
- Configures Kubernetes access using `aws eks update-kubeconfig`.
- Deploys the application using Helm.
- Waits for deployment readiness.
- Verifies the Kubernetes rollout and retrieves workload information.

Pull requests trigger validation without deploying to the cluster.

## Security Implementation

Security is integrated into the deployment pipeline through federated identity and Kubernetes authorization.

**GitHub OIDC**
- Eliminates the need for long-lived AWS access keys in GitHub Actions secrets.
- Uses a trust policy to restrict which GitHub repository and branch can assume the IAM role.

**AWS IAM**
- Uses a dedicated deployment role: `GitHubActions-EKS-Deploy`.
- Grants the role permission to describe the target EKS cluster.

**EKS Access Entry**
- Maps the IAM role to the Kubernetes group `github-deployers`.

**Kubernetes RBAC**
- Uses a Role and RoleBinding scoped to the `default` namespace.
- Grants the permissions required for Helm release management and application deployment.
- Includes access to Deployments, ReplicaSets, Services, ServiceAccounts, Secrets, and Pods.

**GitHub Actions Permissions**
- Uses restricted workflow permissions.
- Grants `id-token: write` for OIDC authentication and `contents: read` for repository checkout.

## Deployment Configuration

| Configuration | Value |
|---|---|
| AWS Region | `us-east-2` |
| EKS Cluster | `enterprise-cluster` |
| Kubernetes Namespace | `default` |
| IAM Deployment Role | `GitHubActions-EKS-Deploy` |
| Kubernetes Group | `github-deployers` |
| Helm Release | `my-microservice` |
| Helm Chart | `./my-microservice` |
| Service Type | `LoadBalancer` |
| Container Image | `wordpress:latest` |

## Local Development Environment

The project uses Windows with Git Bash for local administration and troubleshooting.

### CLI directory structure

```text
C:\tools\
├── eksctl\
│   └── eksctl.exe
├── kubectl\
│   └── kubectl.exe
└── helm\
    └── helm.exe
```

Add the following directories to the Windows PATH environment variable:

```text
C:\tools\eksctl
C:\tools\kubectl
C:\tools\helm
```

### Verify CLI installations

```bash
eksctl version
kubectl version --client
helm version
```

### Prerequisites

- AWS CLI configured with appropriate AWS access.
- eksctl installed.
- kubectl installed.
- Helm installed.
- Access to the target EKS cluster.

## Deployment Commands

Configure Kubernetes access:

```bash
aws eks update-kubeconfig \
  --region us-east-2 \
  --name enterprise-cluster
```

Validate the Helm chart:

```bash
helm lint ./my-microservice
```

Render Kubernetes manifests:

```bash
helm template my-microservice ./my-microservice \
  --namespace default
```

Deploy the application:

```bash
helm upgrade --install my-microservice ./my-microservice \
  --namespace default \
  --reuse-values \
  --wait \
  --atomic \
  --timeout 10m
```

Verify Kubernetes resources:

```bash
kubectl get deployments,pods,services -n default
```

Check Helm release status:

```bash
helm status my-microservice -n default
```

Retrieve the application endpoint:

```bash
export SERVICE_IP=$(kubectl get svc my-microservice \
  -n default \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

echo "http://$SERVICE_IP:80"
```

## Project Outcomes

Successfully implemented an automated deployment pipeline integrating GitHub Actions with Amazon EKS.

Key practical experience gained:

- Building CI/CD workflows for Kubernetes applications.
- Implementing GitHub OIDC federation with AWS IAM.
- Configuring IAM trust policies and temporary credentials.
- Integrating EKS access entries with Kubernetes RBAC.
- Applying namespace-scoped permissions for deployment automation.
- Managing application releases using Helm.
- Troubleshooting IAM authorization, Kubernetes RBAC, and Helm release failures.
- Verifying application deployment and Kubernetes rollout status.

## Repository Structure

```text
Microservice/
├── .github/
│   └── workflows/
│       └── cicd.yaml
├── k8s/
│   └── rbac/
│       └── github-actions-deployer.yaml
├── my-microservice/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── .gitignore
└── README.md
```

## Project Repository

[GitHub – AWS EKS Microservice CI/CD](https://github.com/EbowB/aws-eks-microservice-cicd)
