````md
# AWS CloudFormation Nested Stack Deployment

This project demonstrates a **modular CloudFormation architecture** using nested stacks. A single parent template coordinates three child templates responsible for networking, security, and compute resources. The deployment supports multiple environments through parameters and conditions while also demonstrating stack update and rollback capabilities.

- **Infrastructure as Code:** AWS CloudFormation
- **AWS Account / Region:** `866934333672` / `us-east-1`
- **Resource naming convention:** All resources use the `manvith-` prefix and include the tag `Owner: manvith`.

## Project layout

```
manvith-assignment-19-nested-stacks/
├── cloudformation/
│   ├── main-infrastructure.yaml    # Parent template
│   ├── network-stack.yaml          # VPC, public subnets, Internet Gateway
│   ├── security-stack.yaml         # Security Group and Network ACL
│   └── compute-stack.yaml          # EC2 deployment with environment conditions
├── scripts/
│   ├── validate.sh                 # Validate CloudFormation templates
│   ├── deploy.sh                   # Upload templates and create stack
│   ├── update.sh                   # Update existing deployment
│   ├── test-rollback.sh            # Verify rollback with a failed update
│   └── cleanup.sh                  # Remove AWS resources
├── docs/
│   ├── architecture.md             # Architecture overview
│   └── testing-guide.md            # Deployment and validation steps
├── screenshots/                    # Store deployment screenshots
├── .gitignore
└── README.md
```

## Deployment flow

The parent stack coordinates the nested stacks by consuming outputs from each child stack using `!GetAtt`. These output references also establish the deployment order automatically.

```
network-stack  ──►  security-stack  ──►  compute-stack
   │                    │                    │
   └── VPC/Subnets      └── Security Group   └── EC2 Instances
```

| Environment | EC2 Instance Type | Instance Count |
|-------------|-------------------|----------------|
| dev | `t2.micro` | 1 |
| prod | `t3.medium` | 2 |

The deployment script first uploads the nested stack templates to an S3 bucket named:

```
manvith-cfn-templates-<environment>-<account-id>
```

The bucket URL is then passed to the parent template through the `TemplateBaseUrl` parameter, allowing CloudFormation to locate each nested template without embedding fixed URLs in the templates.

## Getting started

```bash
# Execute these commands from the repository root

./scripts/validate.sh            # Validate CloudFormation templates
./scripts/deploy.sh dev          # Deploy the development environment
./scripts/update.sh prod         # Update to the production configuration
./scripts/test-rollback.sh prod  # Test automatic rollback
./scripts/cleanup.sh prod        # Delete all deployed resources
```

For detailed verification steps and expected results, refer to **docs/testing-guide.md**.

## Project validation

- [x] Automatic deployment of nested stacks in dependency order
- [x] Successful sharing of outputs between nested stacks
- [x] Incremental stack updates without recreating networking resources
- [x] Automatic rollback after an intentionally failed deployment
````
