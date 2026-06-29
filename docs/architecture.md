```md
# Assignment 19 - Infrastructure Architecture

## Project structure

Rather than placing all AWS resources into one large CloudFormation template, the infrastructure is divided into **one parent stack** and **three nested stacks**. Each nested stack is responsible for a different layer of the deployment.

```

```
              main-infrastructure.yaml   (PARENT)
                        |
    ----------------------------------------------
    |                   |                        |
```

network-stack.yaml   security-stack.yaml    compute-stack.yaml
(Networking)         (Security)             (Compute)

````

## Deployment workflow

The nested stacks are deployed based on their dependencies.

1. **NetworkStack** is created first because it provisions the networking resources and has no prerequisite stacks.
2. **SecurityStack** starts after the network stack since it requires the VPC information.
3. **ComputeStack** is deployed last because it needs both the subnet IDs from the network stack and the security group from the security stack.

The parent stack connects the nested stacks using output values:

```yaml
!GetAtt <NestedStack>.Outputs.<OutputName>
````

Whenever one stack references another stack's output, CloudFormation automatically builds the dependency graph, eliminating the need for manually adding `DependsOn`.

## Stack communication

| Source Stack   | Output Value      | Destination Stack | Parameter         |
| -------------- | ----------------- | ----------------- | ----------------- |
| network-stack  | `VpcId`           | security-stack    | `VpcId`           |
| network-stack  | `VpcCidr`         | security-stack    | `VpcCidr`         |
| network-stack  | `PublicSubnet1Id` | compute-stack     | `Subnet1Id`       |
| network-stack  | `PublicSubnet2Id` | compute-stack     | `Subnet2Id`       |
| security-stack | `SecurityGroupId` | compute-stack     | `SecurityGroupId` |

## Environment configuration

The templates support both development and production deployments using the `EnvironmentName` parameter.

Inside the compute stack, the following condition determines which resources should be created:

```yaml
Conditions:
  IsProd: !Equals [!Ref EnvironmentName, prod]
```

| Resource Setting    | dev        | prod        |
| ------------------- | ---------- | ----------- |
| EC2 instance type   | `t2.micro` | `t3.medium` |
| Number of instances | 1          | 2           |

The second EC2 instance is created only when `EnvironmentName` is set to `prod` because it uses the `IsProd` condition.

## Parameterized design

To make the templates reusable, configuration values are supplied through parameters instead of being hardcoded.

* VPC and subnet CIDR ranges are parameterized.
* The deployment environment is selected through `EnvironmentName`.
* Nested stack template URLs are passed in as parameters.
* The Amazon Linux AMI is retrieved dynamically from AWS Systems Manager Parameter Store instead of specifying a fixed AMI ID.
* Availability Zones are selected automatically using `!GetAZs` together with `!Select`, allowing the template to work across AWS regions.

## Resource naming

Resources are consistently tagged and named using the `manvith-` prefix together with the selected environment. An `Owner: manvith` tag is also applied to simplify resource management.

Examples include:

* `manvith-dev-vpc`
* `manvith-prod-instance-1`
* `manvith-prod-instance-2`
* `manvith-dev-sg`

```
```
