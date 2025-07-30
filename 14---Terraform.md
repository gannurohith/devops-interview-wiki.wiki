# 🌐 Terraform Scenario-Based Interview Q\&A (5 Years Experience Level)

> These are real-world scenario questions for a mid-to-senior level DevOps engineer familiar with Infrastructure as Code using Terraform.

---

## 🔧 Terraform | Scenario-Based Questions & Answers

### 1. **Scenario:** You manually deleted an EC2 instance managed by Terraform. What happens next?

**Answer:**

* Terraform will still think the resource exists.
* Running `terraform plan` will show that the instance "will be recreated".
* To reconcile:

  ```bash
  terraform apply
  # or run
  terraform refresh
  ```

---

### 2. **Scenario:** You modified infrastructure manually (outside Terraform). How to sync state?

**Answer:**

* Use `terraform refresh` to sync state with actual infrastructure.
* Or better: use `terraform import` to manage those manually-created resources.

---

### 3. **Scenario:** You want to deploy infrastructure in different environments (dev, staging, prod). How?

**Answer:**

* Use **workspaces** or create **separate tfvars files** like `dev.tfvars`, `prod.tfvars`.
* Example:

  ```bash
  terraform workspace new dev
  terraform apply -var-file=dev.tfvars
  ```

---

### 4. **Scenario:** You want to keep secrets like DB passwords out of your `.tf` files. What do you do?

**Answer:**

* Use **environment variables** or secret managers (like AWS Secrets Manager).
* Avoid hardcoding. Use:

  ```hcl
  variable "db_password" {
    sensitive = true
  }
  ```

---

### 5. **Scenario:** You want to provision 5 EC2 instances using the same config. How?

**Answer:**
Use `count`:

```hcl
resource "aws_instance" "web" {
  count = 5
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

---

### 6. **Scenario:** How do you ensure a resource is created **only after** another completes?

**Answer:**

* Use `depends_on`:

  ```hcl
  resource "aws_instance" "app" {
    depends_on = [aws_security_group.allow_ssh]
  }
  ```

---

### 7. **Scenario:** You want to deploy only one resource and skip the rest. How?

**Answer:**
Use `-target`:

```bash
terraform apply -target=aws_s3_bucket.logs
```

---

### 8. **Scenario:** Terraform is stuck or state file is locked. What do you do?

**Answer:**

* Use:

  ```bash
  terraform force-unlock <lock-id>
  ```
* Or wait for automatic timeout (default: 20 minutes).

---

### 9. **Scenario:** You renamed a resource block. What happens during apply?

**Answer:**

* Terraform sees it as **deletion + recreation**.
* To avoid downtime:

  * Use `terraform state mv` to map the old name to the new one.

---

### 10. **Scenario:** You want to destroy everything in a specific workspace. How?

**Answer:**

```bash
terraform workspace select staging
terraform destroy
```

---

### 11. **Scenario:** You want to re-use a VPC module across multiple projects. How?

**Answer:**

* Use `module` block:

  ```hcl
  module "vpc" {
    source = "git::https://github.com/org/vpc-module.git"
    cidr_block = "10.0.0.0/16"
  }
  ```

---

### 12. **Scenario:** You want to keep track of infrastructure changes made by different team members.

**Answer:**

* Use a **remote backend with state locking**, e.g., S3 + DynamoDB for AWS.
* Enable version control of Terraform code via Git.

---

### 13. **Scenario:** How do you protect critical resources from accidental deletion?

**Answer:**

```hcl
lifecycle {
  prevent_destroy = true
}
```

---

### 14. **Scenario:** Terraform plan is clean but apply is failing. What could be the reasons?

**Answer:**

* Insufficient IAM permissions
* Dependency issues not caught in plan
* API throttling
* Resource limit exceeded (e.g., VPC limit, subnet IP exhaustion)

---

### 15. **Scenario:** You want to pass a list of CIDR blocks to a security group. How?

**Answer:**

```hcl
variable "cidr_blocks" {
  type = list(string)
  default = ["10.0.0.0/16", "172.16.0.0/16"]
}

resource "aws_security_group" "example" {
  ingress {
    cidr_blocks = var.cidr_blocks
  }
}
```

---

### 16. **Scenario:** You want to get outputs from one module into another. How?

**Answer:**
Use `output` and `module.<module-name>.output-name`

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

# In another module
vpc_id = module.vpc.vpc_id
```

---

### 17. **Scenario:** How do you ensure naming conventions are consistent?

**Answer:**
Use input variables with `locals`:

```hcl
locals {
  env_prefix = "dev-app"
}

resource "aws_s3_bucket" "example" {
  bucket = "${local.env_prefix}-logs"
}
```

---

### 18. **Scenario:** You want to visualize the current infrastructure plan. What command do you use?

**Answer:**

```bash
terraform graph | dot -Tpng > graph.png
```

---

### 19. **Scenario:** How do you automatically validate Terraform code in a CI pipeline?

**Answer:**

* Use `terraform fmt`, `terraform validate`, `tflint`
* Example GitHub Actions step:

  ```yaml
  - name: Validate Terraform
    run: |
      terraform init
      terraform validate
  ```

---

### 20. **Scenario:** You want to import an existing S3 bucket into Terraform control. How?

**Answer:**

```bash
terraform import aws_s3_bucket.example my-bucket-name
```

Then add the resource manually to `.tf` file.

---

more


# Terraform Scenario-Based Questions (5 Years Experience)

## 1. 🔐 State File Management (Collaboration Scenario)

**Scenario:**  
Your team is working on a shared Terraform project. The `.tfstate` file is stored locally, and multiple team members are applying changes. One day, the `.tfstate` file is accidentally deleted.

**Questions:**  
- What are the risks of using a local state file in a team setup?  
- How would you redesign this setup to support collaboration?  
- How can AWS services be used for secure remote state storage and locking?

**Expected Answer:**  
- Risks: State drift, overwrites, lost state history, concurrency issues.  
- Solution: Use `backend "s3"` with versioning. Enable locking using `DynamoDB`.  
- Benefits: Shared state, history, conflict prevention.

---

## 2. 📦 Using Modules for Multi-Environment Setup

**Scenario:**  
You manage environments like `dev`, `staging`, and `prod`. You want to avoid repeating code for each.

**Questions:**  
- How would you structure Terraform code using modules?  
- How do you pass different variable values for each environment?  
- How can you ensure environment isolation?

**Expected Answer:**  
- Use a root module per environment: `/envs/dev`, `/envs/prod`  
- Reference reusable modules in `/modules`  
- Use `.tfvars` files or `workspace`-based variable injection  
- Isolate state files using different backends or workspaces

---

## 3. 🛠️ Resource Drift & Terraform Plan Discrepancy

**Scenario:**  
A resource (e.g., EC2 instance) was manually modified in AWS. Your next `terraform plan` shows changes you didn’t expect.

**Questions:**  
- What caused this discrepancy?  
- How can you detect and fix such issues?  
- What command shows actual resource changes?

**Expected Answer:**  
- Manual changes cause drift  
- Use `terraform plan` and `terraform refresh`  
- `terraform state show <resource>` to inspect state  
- Either re-import or reapply using `terraform apply`

---

## 4. 🔁 Reusing Infrastructure with Workspaces

**Scenario:**  
You are using the same Terraform configuration to deploy into multiple environments but want to avoid code duplication.

**Questions:**  
- What is the role of workspaces?  
- How do workspaces differ from modules?  
- How would you structure the backend to avoid state collisions?

**Expected Answer:**  
- Workspaces allow multiple states using same config  
- Different from modules (code reuse vs. state separation)  
- Use dynamic S3 key with `${terraform.workspace}` for state separation

---

## 5. 🔄 Terraform Looping for Dynamic Resources

**Scenario:**  
You want to create 3 EC2 instances with different AMI IDs and instance types from a list.

**Questions:**  
- How can you achieve this using Terraform?  
- What’s the difference between `count` and `for_each`?  
- How do you ensure naming and tagging are unique per instance?

**Expected Answer:**  
- Use `for_each` on a map of AMI/type combinations  
- `count` is index-based; `for_each` is key-based  
- Use dynamic interpolation for `name`, `tags`, etc.

---

## 6. 🧪 CI/CD Integration with Terraform

**Scenario:**  
You want to integrate Terraform with Jenkins/GitHub Actions for automated deployments.

**Questions:**  
- What security measures would you take in CI/CD?  
- How do you handle Terraform plan approvals?  
- How do you store sensitive credentials?

**Expected Answer:**  
- Use `terraform init`, `plan`, `apply` stages  
- Store secrets in GitHub Actions Secrets / Jenkins Credentials  
- Use `terraform plan -out=plan.out` and a manual approval before `apply plan.out`

---

## 7. 🔍 Troubleshooting Terraform Apply Failures

**Scenario:**  
A Terraform apply fails halfway due to an IAM permission issue. Some resources are already created.

**Questions:**  
- How do you recover from this failure?  
- How do you avoid partial state corruption?  
- What best practices prevent this?

**Expected Answer:**  
- Fix permission, rerun `terraform apply`  
- Avoid using `-target` unless necessary  
- Use `plan` before apply, test in sandbox

---

## 8. 🚫 Preventing Accidental Resource Deletion

**Scenario:**  
You accidentally removed a critical production resource from your Terraform code and applied it, which deleted the resource in AWS.

**Questions:**  
- How do you prevent such accidents?  
- What Terraform features help avoid this?  
- How would you recover the deleted resource?

**Expected Answer:**  
- Use `lifecycle { prevent_destroy = true }`  
- Use `terraform plan` with `-detailed-exitcode` in CI  
- Restore from backup or recreate using original state

---

## 9. 🔐 Managing Secrets in Terraform

**Scenario:**  
You need to pass a database password to an RDS instance securely without hardcoding it in `.tf` files.

**Questions:**  
- How can secrets be managed securely in Terraform?  
- What are the risks of using plain text variables?  
- Suggest a cloud-native secret store solution.

**Expected Answer:**  
- Avoid plain text in code or state  
- Use `terraform variables` with `sensitive = true`  
- Integrate with AWS Secrets Manager or Vault

---

## 10. 🌍 Multi-Region Deployment

**Scenario:**  
You want to deploy the same stack in multiple AWS regions.

**Questions:**  
- How do you structure code to support multi-region deployment?  
- How would you manage region-specific variables?  
- How can you deploy in parallel to multiple regions?

**Expected Answer:**  
- Use a region loop with `for_each` at the root module  
- Pass `provider` blocks with alias and region-specific configuration  
- Use `-target` or separate pipelines to deploy in parallel

---

**💡 Tip:**  
For real-world Terraform expertise, focus on:
- State management
- Modular architecture
- CI/CD automation
- Error recovery
- Team workflows


# More Terraform Scenario-Based Questions (Advanced Level)

## 11. 🛡️ IAM Policy Misconfiguration Detection

**Scenario:**  
You define IAM policies via Terraform, but a security audit reveals that one policy allows `"Action": "*"` on `"Resource": "*"`.

**Questions:**  
- How can you avoid overly permissive IAM policies in Terraform?  
- What tools or plugins help catch such misconfigurations?  
- How would you fix this in a production-safe way?

**Expected Answer:**  
- Avoid `"*"` by scoping actions/resources  
- Use `terraform-compliance`, `OPA`, or `tfsec` for policy checks  
- Update policy JSON to only required permissions and reapply safely

---

## 12. 🌐 VPC Peering and Dependency Handling

**Scenario:**  
You create VPC peering connections between two VPCs defined in separate Terraform workspaces.

**Questions:**  
- How do you manage cross-workspace dependencies?  
- How do you pass VPC IDs between modules or workspaces?  
- How would you prevent circular dependencies?

**Expected Answer:**  
- Use `terraform_remote_state` data source  
- Outputs from one workspace used as input in another  
- Keep workspaces independent and follow dependency graph rules

---

## 13. 💣 Handling Provider Version Mismatch

**Scenario:**  
A Terraform run fails due to a new incompatible version of the AWS provider.

**Questions:**  
- How do you control provider versions in a team setup?  
- What’s the impact of `required_providers` block?  
- How do you upgrade safely?

**Expected Answer:**  
- Lock provider version in `required_providers`  
- Use `.terraform.lock.hcl` to ensure version pinning  
- Test in non-prod, run `terraform init -upgrade`

---

## 14. 🔄 Blue/Green Deployment Strategy

**Scenario:**  
You want zero-downtime infrastructure updates using Terraform.

**Questions:**  
- How do you implement blue/green deployments using Terraform?  
- What Terraform features help with this?  
- How do you switch traffic safely?

**Expected Answer:**  
- Create both green and blue stacks  
- Use `aws_lb_listener_rule` or Route53 failover policies  
- Switch traffic after verification, destroy old stack after cutover

---

## 15. 🔎 Resource Import and State Syncing

**Scenario:**  
Your company has a lot of manually created infrastructure. You need to bring it under Terraform control.

**Questions:**  
- How do you import existing AWS resources into Terraform?  
- What precautions must be taken before importing?  
- How do you write HCL for imported resources?

**Expected Answer:**  
- Use `terraform import` with correct resource address  
- Write matching `.tf` files before importing  
- Run `terraform plan` to confirm no drift or destroy

---

## 16. 🧱 Terraform and Infrastructure Layer Separation

**Scenario:**  
You want to separate network, compute, and app resources in your Terraform codebase.

**Questions:**  
- How would you structure your code?  
- How do you ensure each layer can be updated independently?  
- How do you share data between layers?

**Expected Answer:**  
- Use modules per layer, with root modules in different folders  
- Use `terraform_remote_state` to pass outputs  
- Define clear boundaries and apply layer-wise

---

## 17. 📋 Terraform Plan Review in GitOps Workflow

**Scenario:**  
You’re using GitOps to deploy infra changes. Every PR must include a Terraform plan output.

**Questions:**  
- How do you automate plan generation in a PR pipeline?  
- How do you ensure plans are approved before apply?  
- What security practices must be followed?

**Expected Answer:**  
- Use GitHub Actions or GitLab CI to generate plan on PR  
- Save `terraform plan -out=plan.tfplan` and require manual approval  
- Mask secrets and use environment-scoped credentials

---

## 18. 🔄 Rollback on Failed Apply

**Scenario:**  
A `terraform apply` partially fails due to service limits or runtime errors.

**Questions:**  
- What’s the state of the infrastructure after failure?  
- How can you recover and rollback?  
- Can Terraform automatically revert changes?

**Expected Answer:**  
- Some resources may be created, some not → partial state  
- Use plan to detect drift, re-apply after fixing issue  
- Terraform doesn’t auto-rollback → need manual fix and reapply

---

## 19. 🚧 Handling Terraform Resource Lifecycle

**Scenario:**  
You want to update a resource without destroying and recreating it, but Terraform plans to destroy it.

**Questions:**  
- How can you prevent unwanted destruction?  
- How do you use `lifecycle` block effectively?  
- What’s the difference between `create_before_destroy` and `prevent_destroy`?

**Expected Answer:**  
- Use `lifecycle { prevent_destroy = true }`  
- Use `ignore_changes` for fields managed outside Terraform  
- `create_before_destroy` ensures order for zero downtime; `prevent_destroy` blocks deletion

---

## 20. ⏱️ Scheduled Resource Management

**Scenario:**  
You want to automatically shut down non-production EC2 instances every evening and start them every morning.

**Questions:**  
- Can you manage this behavior using Terraform alone?  
- What alternatives exist within IaC/Cloud-native tools?  
- How do you avoid conflict with Terraform state?

**Expected Answer:**  
- Terraform is declarative → not ideal for time-based actions  
- Use AWS EventBridge + Lambda or SSM Automation for scheduling  
- Exclude these changes from Terraform-managed resources using `ignore_changes`

---

**🧠 Bonus Tip:**  
To really excel, know how to:  
- Build reusable modules  
- Handle large state and remote backends  
- Work with multiple cloud providers  
- Enforce policy-as-code with Sentinel/OPA  
- Manage secrets and sensitive variables securely


