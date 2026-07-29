# Lab M4.03 - Terraform Remote State & Backends

> Implementing shared, secure, and locked remote state with S3 + DynamoDB for team collaboration.

**Course:** Cloud Engineering Bootcamp - Week 4 | **Lab:** M4.03 Remote State & Backends
**Author:** Faramarz Karamizadeh
**Repository:** ce-lab-terraform-remote-state

---

## 📋 Overview

Local `terraform.tfstate` is dangerous for teams:
- ❌ No sharing - each engineer has different view
- ❌ No locking - two `apply` at same time = corruption
- ❌ No encryption / secrets leak in git

In this lab we solved this by:
1.  Creating a central **S3 bucket** for state with versioning + encryption
2.  Creating a **DynamoDB table** for state locking
3.  Migrating from local state to remote backend
4.  Testing locking and versioning recovery

## 🏗️ Architecture

```
┌─────────────────┐
│  Developer A    │───┐
└─────────────────┘   │
                      │     ┌──────────────────────────────┐     ┌─────────────────────┐
┌─────────────────┐   ├───▶│  S3 Backend                  │────▶│ S3 Buckets          │
│  Developer B    │───┘    │  fara-terraform-state-bucket │     │ • fara-local-project│
└─────────────────┘        │  key: main-project/          │     │   -example-bucket   │
                           │  terraform.tfstate           │     │ • another-fara-     │
┌─────────────────┐        │  + Encryption AES256         │     │   example-bucket    │
│ CI/CD Pipeline  │────────│  + Versioning Enabled        │     └─────────────────────┘
└─────────────────┘        └──────────────┬───────────────┘
                                          │
                           ┌──────────────▼───────────────┐
                           │ DynamoDB Lock Table          │
                           │ terraform-state-locks        │
                           │ HashKey: LockID              │
                           │ Prevents concurrent apply    │
                           └──────────────────────────────┘
```

## 📁 Project Structure

```
.
├── backend-setup/           # Phase 1: Backend infra
│   └── main.tf              # S3 state bucket + DynamoDB table
│
├── main-project/            # Phase 2: Main infra using remote backend
│   ├── main.tf              # Provider + S3 resources + backend "s3" config
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tfvars.example
│   └── test-locking.sh      # Locking test script
│
└── README.md
```

## 🔧 Backend Infrastructure (backend-setup)

Deployed first, before main project.

**Resources:**

1.  **S3 Bucket:** `fara-terraform-state-bucket`
    - `prevent_destroy = true` - Protects state from accidental deletion
    - Versioning: `Enabled`
    - Encryption: `AES256` (SSE-S3)
    - Public Access: All blocked (best practice)

2.  **DynamoDB Table:** `terraform-state-locks`
    - Billing: `PAY_PER_REQUEST`
    - Hash Key: `LockID` (Type: S)
    - Purpose: State locking

```hcl
# backend-setup/main.tf - Key parts
resource "aws_s3_bucket" "terraform_state" {
  bucket = "fara-terraform-state-bucket"
  lifecycle { prevent_destroy = true }
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  attribute { name = "LockID" type = "S" }
}
```

Deploy:
```bash
cd backend-setup
terraform init
terraform apply # -> Creates fara-terraform-state-bucket + terraform-state-locks
```

## 🚀 Main Project (main-project)

This project uses the remote backend.

**Resources Created:**
- `fara-local-project-example-bucket` (initial)
- `another-fara-example-bucket` (added in Step 7 to test versioning)

### Backend Configuration

Added to `main-project/main.tf`:

```hcl
terraform {
  backend "s3" {
    bucket         = "fara-terraform-state-bucket"
    key            = "main-project/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-locks"
  }
}
```

### Migration Process (Critical Step)

We started with **local state** then migrated:

```bash
cd main-project
terraform init
terraform apply # Local state created -> terraform.tfstate local

# After adding backend block:
terraform init -migrate-state
# Prompt: Do you want to copy existing state to the new backend? yes

# Verification
aws s3 ls s3://fara-terraform-state-bucket/main-project/
# terraform.tfstate

ls -la
# terraform.tfstate.backup (local backup)
```

## 🔒 State Locking Test

Locking prevents two engineers from corrupting state.

**How it works:** When `terraform apply` runs, it writes an item to DynamoDB with `LockID = fara-terraform-state-bucket/main-project/terraform.tfstate`. Second operation fails until lock released.

**Test Script `test-locking.sh`:**

```bash
#!/bin/bash
echo "Step 1: Start apply in background"
terraform apply &
FIRST_PID=$!
sleep 3

echo "Step 2: Try second plan (should fail with lock error)"
terraform plan

echo "Step 3: Kill first process"
kill $FIRST_PID

echo "Step 4: Verify lock released"
terraform plan
```

Expected error on second run:
```
Error: Error acquiring the state lock
Error message: ConditionalCheckFailedException
Lock Info:
  ID:        fara-terraform-state-bucket/main-project/terraform.tfstate
  Path:      fara-terraform-state-bucket/main-project/terraform.tfstate
  Operation: OperationTypeApply
  Who:       fara@hostname
```

Check lock table manually:
```bash
aws dynamodb scan --table-name terraform-state-locks
```

Force unlock (only if stuck):
```bash
terraform force-unlock <LOCK_ID>
```

## 🔄 State Versioning & Recovery

S3 versioning gives us state history - crucial for recovery.

**Demonstration:**

1. Add second bucket `another-fara-example-bucket`:
```hcl
resource "aws_s3_bucket" "another" {
  bucket = "another-fara-example-bucket"
}
```
2. Apply -> new version of state created in S3

Check versions:
```bash
aws s3api list-object-versions \
  --bucket fara-terraform-state-bucket \
  --prefix main-project/terraform.tfstate \
  --query 'Versions[*].[VersionId,LastModified,IsLatest]' \
  --output table
```

Recover old version:
```bash
aws s3api get-object \
  --bucket fara-terraform-state-bucket \
  --key main-project/terraform.tfstate \
  --version-id <OLD_VERSION_ID> \
  terraform.tfstate.recovered
```

## 🔐 Security Best Practices Implemented

| Practice | Implementation |
|---|---|
| **Encryption at Rest** | `server_side_encryption_configuration` with AES256 |
| **Encryption in Transit** | `encrypt = true` in backend block |
| **Public Access Blocked** | `aws_s3_bucket_public_access_block` |
| **Versioning** | Enabled to recover from accidental delete/corruption |
| **State Locking** | DynamoDB `terraform-state-locks` prevents concurrency |
| **Prevent Destroy** | `lifecycle { prevent_destroy = true }` on state bucket |
| **Git Ignore** | `.gitignore` excludes `*.tfstate`, `.terraform/` |

**.gitignore:**
```
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
*.tfvars
!terraform.tfvars.example
```

## 📤 Outputs

**backend-setup outputs:**
- `s3_bucket_name` = `fara-terraform-state-bucket`
- `dynamodb_table_name` = `terraform-state-locks`

**main-project outputs:**
- `bucket_name` = `fara-local-project-example-bucket`
- `bucket_arn`

## 🧹 Cleanup

**Important:** Destroy in correct order!

```bash
# 1. Destroy main project first (uses remote state)
cd main-project
terraform destroy

# 2. Then destroy backend infra
cd ../backend-setup
terraform destroy
# If prevent_destroy is true, you need to remove that block first or set: terraform state rm + manually delete via console
```

Buckets you created that will be destroyed:
- `fara-local-project-example-bucket`
- `another-fara-example-bucket`
- `fara-terraform-state-bucket` (after removing prevent_destroy)

## 🎯 Key Learnings & Success Criteria

✅ S3 bucket `fara-terraform-state-bucket` created with encryption + versioning  
✅ DynamoDB table `terraform-state-locks` created for locking  
✅ State migrated from local to S3 via `terraform init -migrate-state`  
✅ Lock mechanism tested and working  
✅ Version history enables recovery  
✅ Documentation complete

## 📸 Screenshots for Submission Checklist

- [ ❎] `backend-setup` apply output showing bucket + table created
- [ ❎] `aws s3 ls s3://fara-terraform-state-bucket/main-project/` showing tfstate
- [ ❎] Lock error screenshot from `test-locking.sh`
- [ ❎] `aws s3api list-object-versions` showing multiple state versions
- [ ❎] AWS Console: S3 bucket with versioning enabled
- [ ❎] AWS Console: DynamoDB table `terraform-state-locks`



---
**Submitted by:** Faramarz Karamizadeh | **Date:** July 2026
**Buckets:** `fara-terraform-state-bucket`, `fara-local-project-example-bucket`, `another-fara-example-bucket`
**GitHub:** https://github.com/f-karamizadeh/ce-lab-terraform-remote-state
