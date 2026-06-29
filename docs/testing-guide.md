````md
# Assignment 19 - Verification & Testing

Before running any commands, execute them from the **repository root directory** so the relative paths (`cloudformation/...`) resolve correctly. Also verify that your AWS CLI is configured for account `866934333672` in the `us-east-1` region.

## 1. Validate all CloudFormation templates

```bash
./scripts/validate.sh
```

**Expected result**

```
All templates are valid.
```

---

## 2. Deploy the development environment

```bash
./scripts/deploy.sh dev
```

Verify the following after deployment:

- Four CloudFormation stacks should be visible:
  - `manvith-main-infrastructure-dev`
  - Network nested stack
  - Security nested stack
  - Compute nested stack
- The nested stacks should complete in the following sequence:
  - Network
  - Security
  - Compute
- The parent stack **Outputs** should contain:
  - `VpcId`
  - `SecurityGroupId`
  - `Instance1Id`
- Only one EC2 instance should be running.
- The instance should be a **t2.micro** named `manvith-dev-instance-1`.

> Recommended screenshots:
> - CloudFormation stack hierarchy
> - Parent stack Outputs tab
> - EC2 console showing the single development instance

---

## 3. Perform an infrastructure update

```bash
./scripts/update.sh prod
```

Confirm that the update behaves correctly.

Expected results:

- Stack status becomes **UPDATE_COMPLETE**.
- The compute layer now contains **two EC2 instances**.
- Both instances use the **t3.medium** instance type.
- Instance names should be:
  - `manvith-prod-instance-1`
  - `manvith-prod-instance-2`
- Existing networking resources remain unchanged:
  - VPC
  - Public subnets
  - Internet Gateway
  - Security Group

The resource IDs for these components should match the IDs before the update.

> Tip: Record the VPC ID before updating and compare it afterward to verify no replacement occurred.

---

## 4. Verify rollback behavior

```bash
./scripts/test-rollback.sh prod
```

This script intentionally deploys an invalid compute template to trigger a failure.

Expected behavior:

- A broken template is uploaded.
- CloudFormation attempts the update.
- The update fails due to the invalid EC2 instance type.
- Automatic rollback is initiated.
- The final stack status should be:

```
UPDATE_ROLLBACK_COMPLETE
```

The previously deployed infrastructure should remain operational after the rollback finishes.

> Suggested screenshots:
> - CloudFormation event showing the failed update
> - Final stack status displaying `UPDATE_ROLLBACK_COMPLETE`

---

## 5. Remove all deployed resources

```bash
./scripts/cleanup.sh prod
```

This command deletes the parent stack, automatically removes all nested stacks, and cleans up the associated S3 bucket to avoid unnecessary AWS charges.

---

## Validation Checklist

| Requirement | Verification Step | Evidence |
|--------------|-------------------|----------|
| Nested stacks deploy in dependency order | Step 2 | Network → Security → Compute all reach `CREATE_COMPLETE` |
| Outputs are shared successfully | Step 2 | Network outputs are consumed by Security and Compute stacks |
| Stack updates preserve existing infrastructure | Step 3 | Only EC2 resources change while VPC, subnets, and security resources retain the same IDs |
| Rollback restores previous deployment | Step 4 | Final stack state is `UPDATE_ROLLBACK_COMPLETE` |
````
