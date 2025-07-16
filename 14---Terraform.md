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
