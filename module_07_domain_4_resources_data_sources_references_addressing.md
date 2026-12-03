# Module 07 - Domain 4: Resources, Data Sources, References, Addressing

**The two block types that touch infrastructure, and the syntax that wires them together.**

| Domain | Course Weight | Module | 
| ----- | ----- | ----- | 
| Domain 4 of 8 | 24% | Module 7 of 27 | 

> *"A resource block says Terraform owns this. A data block says somebody else does, and I need to look at it."*

## 1. The `resource` Block

* `resource`, then two labels: the resource type, then a name you choose.

* The type comes from a provider. Its first word is how Terraform picks the plugin, as in Module 2.

* The name is local to the module and has no meaning to the provider. It appears nowhere in your cloud account.

* Together they form the resource address: the type, a dot, then the name.

* Two resources in one module cannot share a type and name. That pair must be unique.

```hcl
# Resource type: aws_instance (provider: aws)
# Local name:    web_server
# Address:       aws_instance.web_server
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
}
```

> **ON THE EXAM:** The name is for you and for the dependency graph. Providers never see it, so renaming a resource means Terraform thinks you deleted one and made another.

## 2. Arguments or Attributes?

| Arguments | Attributes | 
| ----- | ----- | 
| **What you write in** | **What comes back out** | 
| Values you supply in the block | Values the provider reports | 
| Required or optional, per the provider | Include everything you supplied, plus more | 
| Known before anything is created | Computed ones are unknown until apply | 
| Changing one may update or replace | Referenced by other resources | 

```hcl
resource "aws_s3_bucket" "logs" {
  # ARGUMENTS (supplied by you)
  bucket        = "my-app-logs-bucket-2026"
  force_destroy = true
}

output "bucket_details" {
  # ATTRIBUTES (exported by the resource, including computed ones)
  value = {
    name = aws_s3_bucket.logs.bucket # Reflects your input argument
    arn  = aws_s3_bucket.logs.arn    # Computed attribute (known after apply)
  }
}
```

```text
# What Terraform shows during `terraform plan` for computed attributes:
  + arn = (known after apply)
```

* **The Tiebreaker:** `(known after apply)` in a plan means a computed attribute. The provider decides it, so Terraform genuinely cannot say in advance.

## 3. The Four Things Terraform Can Do to a Resource

| Action | Symbol | When Terraform Chooses It |
|---|---|---|
| **Create** | `+` | It is in configuration and has no binding in state |
| **Update in place** | `~` | An argument changed, and the provider can change it live |
| **Replace** | `-/+` | An argument changed that the provider cannot change live (*forces replacement*) |
| **Replace (create first)** | `+/-` | Like Replace, but with `create_before_destroy = true` |
| **Destroy** | `-` | It has a binding in state and is no longer in configuration |
| **No action** | (none) | Configuration, state and reality all agree |
| **Read** | `<=` | A data source is read |
| **Move** | text line | The address in state changes, the real resource stays untouched |
| **Import** | text line | An existing resource is bound to an address |
| **Forget** | text line | The resource is removed from state but not destroyed |
| **Forced Replace** | `-/+` | Replace forced via `-replace` |

**Plan legend**

```
+     create
~     update in place
-     destroy
-/+   destroy, then create
+/-   create, then destroy
<=    read (data source)
```

---

**What happens if you rename the local name?**

```hcl
# before
resource "aws_instance" "web" { ... }

# after
resource "aws_instance" "app" { ... }
```

Terraform identifies a resource by its **address** (`aws_instance.web`), not by its properties. The address is the key in the state file. If you change the label, Terraform sees:

- `aws_instance.web` has a binding in state but is **no longer** in configuration → **Destroy** (`-`)
- `aws_instance.app` is in configuration but has **no** binding in state → **Create** (`+`)

The plan shows two separate actions (`-` and `+`), not a single `-/+` replace. The real resource (e.g. the EC2 instance) would be destroyed and recreated even though nothing about it changed. That can mean data loss, downtime and new IDs/IPs.

Fix this with a `moved` block or `terraform state mv` (see action 8, Move).

---

**1. Create `+`**

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-company-logs"
}
```

```
# aws_s3_bucket.logs will be created
+ resource "aws_s3_bucket" "logs" {
    + bucket = "my-company-logs"
    ...
  }
Plan: 1 to add, 0 to change, 0 to destroy.
```

**2. Update in place `~`**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abc"
  instance_type = "t3.micro"

  tags = {
    Name = "web"
    Env  = "prod"   # newly added
  }
}
```

```
~ resource "aws_instance" "web" {
    ~ tags = {
        + "Env"  = "prod"
          "Name" = "web"
      }
  }
Plan: 0 to add, 1 to change, 0 to destroy.
```

**3. Replace `-/+`**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0NEW"   # previously ami-0abc
  instance_type = "t3.micro"
}
```

```
-/+ resource "aws_instance" "web" {
      ~ ami = "ami-0abc" -> "ami-0NEW" # forces replacement
      ~ id  = "i-123" -> (known after apply)
    }
Plan: 1 to add, 0 to change, 1 to destroy.
```

**4. Replace, create first `+/-`**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0NEW"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

```
+/- resource "aws_instance" "web" {
      ~ ami = "ami-0abc" -> "ami-0NEW" # forces replacement
    }
```

Useful for zero downtime. Caution: unique names (e.g. bucket names) can collide, because old and new resource briefly exist at the same time.

**5. Destroy `-`**

You remove the block from configuration:

```hcl
# resource "aws_s3_bucket" "logs" { ... }   <- deleted
```

```
- resource "aws_s3_bucket" "logs" {
    - bucket = "my-company-logs" -> null
  }
Plan: 0 to add, 0 to change, 1 to destroy.
```

Or destroy everything: `terraform destroy`. A single resource: `terraform destroy -target=aws_s3_bucket.logs`.

**6. No action**

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-company-logs"   # unchanged
}
```

```
No changes. Your infrastructure matches the configuration.
```

**7. Read `<=`**

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*-24.04-amd64-server-*"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

```
 <= data "aws_ami" "ubuntu" {
      ...
    }
```

Normally the data source is read during plan and does not appear as an action. `<=` appears when its arguments depend on values that are not yet known, so reading is only possible during apply.

**8. Move**

```hcl
resource "aws_instance" "app" {   # previously: "web"
  ami           = "ami-0abc"
  instance_type = "t3.micro"
}

moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

```
# aws_instance.web has moved to aws_instance.app
  resource "aws_instance" "app" { ... }
Plan: 0 to add, 0 to change, 0 to destroy.
```

Also works for module refactoring:

```hcl
moved {
  from = aws_instance.app
  to   = module.compute.aws_instance.app
}
```

Imperative alternative:

```bash
terraform state mv aws_instance.web aws_instance.app
```

The `moved` block is declarative, documented in code, and applies automatically for teammates and CI (Terraform 1.1+). `state mv` is a manual step that anyone with state access would have to run separately.

**9. Import**

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "bucket-that-already-exists"
}

resource "aws_s3_bucket" "legacy" {
  bucket = "bucket-that-already-exists"
}
```

```
# aws_s3_bucket.legacy will be imported
  resource "aws_s3_bucket" "legacy" { ... }
Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
```

Generate the configuration automatically:

```bash
terraform plan -generate-config-out=generated.tf
```

Imperative alternative:

```bash
terraform import aws_s3_bucket.legacy bucket-that-already-exists
```

`import` blocks require Terraform 1.5+.

**10. Forget (remove from state)**

```hcl
removed {
  from = aws_s3_bucket.logs

  lifecycle {
    destroy = false
  }
}
```

```
# aws_s3_bucket.logs will no longer be managed by Terraform, but will not be destroyed
Plan: 0 to add, 0 to change, 0 to destroy.
```

The resource block must be removed from configuration for this to work. Requires Terraform 1.7+. Imperative alternative:

```bash
terraform state rm aws_s3_bucket.logs
```

**11. Forced Replace**

```bash
terraform apply -replace="aws_instance.web"
```

```
-/+ resource "aws_instance" "web" {
      # (replaced by -replace flag)
    }
```

This replaces the deprecated `terraform taint aws_instance.web`.

---

**Lifecycle rules that influence actions**

```hcl
resource "aws_db_instance" "main" {
  # ...

  lifecycle {
    prevent_destroy       = true             # plan fails with an error on destroy/replace
    create_before_destroy = true             # replace becomes +/-
    ignore_changes        = [tags, password] # these changes trigger no action
    replace_triggered_by  = [aws_security_group.db.id] # forces replace when the reference changes
  }
}
```

**Other triggers**

- **Drift (refresh):** If reality changed outside Terraform, Terraform detects it during refresh. Depending on the configuration, this leads to an update or a replace to restore the desired state.
- **`prevent_destroy`:** Not an action itself. It blocks destroy and replace and makes the plan fail.
- **`ignore_changes`:** Changes to the listed arguments do not cause update or replace.

---

**Key takeaway:** Move, Import and Forget only change the mapping between an address and a real resource in state, never the resource itself. That makes them the safe tools for refactoring.

> **ON THE EXAM:** The provider decides which attributes force replacement, not Terraform. That is why the same change is trivial on one resource type and destructive on another.

## 4. The `data` Block

* `data`, then the data source type, then a name you choose. Same shape as a resource.

* The address is different. It carries a `data` prefix: `data`, the type, then the name.

* Forgetting that prefix is one of the most common syntax errors in the language.

* Data sources are provided by the same providers, and are declared in the registry alongside resources.

* A data source creates nothing and destroys nothing. It appears in state only as a cached read.

```hcl
# Data source type: aws_ami
# Local name:       ubuntu
# Address:          data.aws_ami.ubuntu
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}
```

> **ON THE EXAM:** Resource address: `type.name`. Data source address: `data.type.name`. That extra segment is examinable.

## 5. `resource` or `data`?

| Use a `resource` When | Use a `data` When | 
| ----- | ----- | 
| **Terraform owns the object** | **Something else owns it** | 
| You want it created and managed | Created by another team or another config | 
| Its lifecycle is yours to control | Created outside Terraform entirely | 
| Destroying the config destroys the object | You need its attributes, not control of it | 
| It appears in state as a binding | Destroying the config leaves it untouched | 

```hcl
# Platform team owns this VPC -> use a data source
data "aws_vpc" "shared" {
  tags = {
    Name = "shared-platform-vpc"
  }
}

# Our team owns this security group -> use a resource
resource "aws_security_group" "app_sg" {
  name   = "app-tier-sg"
  vpc_id = data.aws_vpc.shared.id
}
```

* **The Tiebreaker:** Ask what should happen on destroy. If the answer is ‘that object must survive’, it is a data source.

## 6. When Data Sources Are Read

* Terraform tries to read data sources during the plan phase, so their values are available in the plan.

* It defers the read until apply when an argument refers to something it cannot predict.

* That happens when the data block depends on a managed resource configured to change in the current plan.

* It also happens when a custom condition on the block depends on such a resource. Module 12 covers those.

* Terraform says so in the plan: `will be read during apply`, with the reason in brackets.

```hcl
resource "aws_subnet" "app" {
  vpc_id     = data.aws_vpc.shared.id
  cidr_block = "10.0.1.0/24"
}

# Because aws_subnet.app is being created in this plan, its ID is unknown.
# Terraform defers reading this data source until apply.
data "aws_subnet" "selected" {
  id = aws_subnet.app.id
}
```

```text
# Output from `terraform plan`:
  # data.aws_subnet.selected will be read during apply
  # (depends on a resource or a module with changes pending)
 <= data "aws_subnet" "selected" {
      + id   = (known after apply)
      + cidr = (known after apply)
    }
```

> **ON THE EXAM:** A deferred read is contagious. Anything referencing that data source becomes unknown at plan time too.

## 7. `depends_on` on a Data Source, and Why to Avoid It

* Adding `depends_on` to a data block forces Terraform to wait for the named object before reading.

* If that dependency has changes pending, the read is pushed to apply and its attributes show as `known after apply`.

* Every resource consuming that data source becomes partially unknown in the plan too.

* So the plan becomes far less informative, which defeats the reason plans exist.

* Prefer an implicit dependency through an attribute reference. Reserve `depends_on` for what references cannot express.

```hcl
# ANTI-PATTERN: Explicit depends_on forces deferred read whenever bucket changes
data "aws_iam_policy_document" "bad_example" {
  depends_on = [aws_s3_bucket.logs]

  statement {
    actions   = ["s3:GetObject"]
    resources = ["arn:aws:s3:::my-app-logs-bucket-2026/*"]
  }
}

# BEST PRACTICE: Implicit dependency via attribute reference keeps plan clear
data "aws_iam_policy_document" "good_example" {
  statement {
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.logs.arn}/*"]
  }
}
```

> **ON THE EXAM:** `depends_on` guarantees ordering. It never guarantees the data source will find what it is looking for.

## 8. References Create Dependencies

* Writing one resource's attribute inside another creates an implicit dependency.

* Terraform builds the graph from those references, and derives creation order from the graph.

* This is the mechanism. It is why Module 1 said Terraform never needs you to write the order of operations.

* Hardcode an identifier as a literal string and no dependency exists. Terraform may build them in any order.

* Destroy runs the graph in reverse, using the dependency metadata state retains, as in Module 4.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  # Implicit dependency: Terraform knows aws_vpc.main must be created first
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

```bash
# Visualize the generated dependency graph in DOT format:
terraform graph
```

> **ON THE EXAM:** A reference is not just a way to read a value. It is how you tell Terraform that one thing must exist before another.

## 9. Reference Syntax

| To Refer To | You Write | 
| ----- | ----- | 
| **A resource attribute** | `aws_instance.web.id` | 
| **A data source attribute** | `data.aws_ami.ubuntu.id` | 
| **An input variable** | `var.region` | 
| **A local value** | `local.common_tags` | 
| **A child module output** | `module.network.vpc_id` | 
| **The current workspace name** | `terraform.workspace` | 

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id       # Data source attribute
  instance_type = var.instance_type            # Input variable
  subnet_id     = module.network.public_subnet # Child module output

  tags = merge(
    local.common_tags,                         # Local value
    {
      Name = "web-${terraform.workspace}"      # Current workspace name
    }
  )
}
```

> **ON THE EXAM:** Six shapes cover almost everything. Only data sources and module outputs need a prefix segment.

## 10. Addressing an Instance, and a Module

* With `count`, instances are addressed by number in square brackets, starting at zero.

* With `for_each`, instances are addressed by their key in square brackets, as a string.

* A resource address names the resource as a whole. A resource instance address names one instance.

* Inside a module, prefix with `module` and the module name, and repeat for nesting.

* The same syntax is used by `-target`, by the state commands, and by `moved` and `import` blocks.

```hcl
# 1. Addressed by index (count) -> aws_instance.server[0], aws_instance.server[1]
resource "aws_instance" "server" {
  count         = 2
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}

# 2. Addressed by map key (for_each) -> aws_s3_bucket.env["dev"], aws_s3_bucket.env["prod"]
resource "aws_s3_bucket" "env" {
  for_each = toset(["dev", "prod"])
  bucket   = "my-org-data-${each.key}"
}

# 3. Module instance address example:
# module.network.module.subnets.aws_subnet.private[0]
```

```bash
# Using the exact same address syntax across Terraform CLI commands:
terraform plan -target='aws_s3_bucket.env["prod"]'
terraform state show 'aws_instance.server[0]'
terraform state mv 'module.network.aws_vpc.main' 'module.core_net.aws_vpc.main'
```

> **ON THE EXAM:** Learn this syntax once. It reappears in `-target`, `terraform state mv`, and the `moved`, `removed` and `import` blocks.

## 11. Values That Are Not Resources

* `path.module` is the filesystem path of the module where the expression is written.

* `path.root` is the path of the root module. `path.cwd` is the current working directory.

* Use `path.module` when a module reads a file it ships with, so it works wherever the module is used.

* `terraform.workspace` gives the current workspace name, which lets configuration vary by environment.

* These are named values, not resources. They have no attributes and create no dependencies.

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  # Reads a script bundled inside this module's directory, regardless of caller location
  user_data = file("${path.module}/scripts/bootstrap.sh")

  tags = {
    Environment = terraform.workspace
  }
}
```

> **ON THE EXAM:** `path.module` and `path.root` differ the moment your code lives in a child module. That difference is the whole point.

## 12. Cycles, and What They Mean

* If A references B and B references A, Terraform reports a cycle and refuses to plan.

* The graph must be acyclic. There is no ordering that satisfies a loop, so Terraform cannot proceed.

* Usually the fix is to notice that one direction is not really needed, and remove that reference.

* Sometimes the answer is a separate association resource that references both, rather than each other.

* `depends_on` can create cycles too, and is a common cause when it is added carelessly.

```hcl
# BROKEN: Circular dependency between two security groups
# resource "aws_security_group" "web" {
#   ingress {
#     security_groups = [aws_security_group.db.id] # Web depends on DB
#   }
# }
# resource "aws_security_group" "db" {
#   ingress {
#     security_groups = [aws_security_group.web.id] # DB depends on Web -> CYCLE!
#   }
# }

# FIXED: Separate rule resource breaks the cycle by referencing both
resource "aws_security_group" "web" {
  name = "web-sg"
}

resource "aws_security_group" "db" {
  name = "db-sg"
}

resource "aws_vpc_security_group_ingress_rule" "db_from_web" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = aws_security_group.web.id
  from_port                    = 5432
  to_port                      = 5432
  ip_protocol                  = "tcp"
}
```

> **ON THE EXAM:** A cycle error is a modelling problem, not a syntax problem. Terraform is telling you the relationship you described is impossible.

## 13. Getting a Value From Somewhere Else

| A Data Source When | `terraform_remote_state` When | 
| ----- | ----- | 
| **The platform can tell you** | **Another configuration knows** | 
| Query the provider by name or tag | Reads another configuration's outputs | 
| Always current at plan time | Only exposes declared outputs | 
| No coupling to another state file | Requires access to that backend | 
| Works for anything Terraform did not create | Couples the two configurations together | 

```hcl
# Option A (Preferred): Query the cloud provider directly
data "aws_vpc" "network" {
  tags = { Name = "prod-vpc" }
}

# Option B: Read outputs from another Terraform state file
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-org-terraform-states"
    key    = "networking/terraform.tfstate"
    region = "us-east-1"
  }
}

# Consuming the remote state output:
# vpc_id = data.terraform_remote_state.network.outputs.vpc_id
```

* **The Tiebreaker:** Prefer a data source. Remote state couples two configurations and exposes whatever that state contains to whoever can read it.

## 14. A Scope Note on Provisioners

* Provisioners run scripts on a local or remote machine as part of create or destroy.

* HashiCorp documents them under the heading **provisioners are a last resort**, and means it.

* They are invisible to the plan. Terraform cannot predict or show what a script will do.

* Better answers: `cloud-init` or user data for bootstrapping, and a configuration management tool afterwards.

* `terraform_data` is the built-in replacement for the old `null_resource` pattern.

```hcl
# Last-resort provisioner inside a resource
resource "aws_instance" "legacy" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo ${self.private_ip} >> private_ips.txt"
  }
}

# Modern built-in replacement for null_resource (triggers actions on value change)
resource "terraform_data" "replacement_trigger" {
  input = var.app_version
}
```

> **ON THE EXAM:** Provisioners are not named in the 004 objectives. Know what they are, know they are discouraged, and do not expect them to be the answer.

## 15. Reading the Scenario

| The Wording Says | It Is Pointing At | 
| ----- | ----- | 
| The object must survive when we destroy this config | A data source, not a resource | 
| Resources were created in the wrong order | A hardcoded value where a reference belongs | 
| Plan is full of ‘known after apply’ unexpectedly | A deferred data source read | 
| Another team owns the network we deploy into | A data source first, remote state second | 
| A module reads a file it ships with | `path.module`, never `path.root` | 
| Terraform reports a cycle | Two resources referencing each other. Remove one direction | 

> **ON THE EXAM:** Ownership decides resource against data. References decide ordering. Those two questions settle most of this module.

## 16. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A team deploys application servers into a subnet created by the networking team in a separate configuration. To avoid coupling, an engineer looks up the subnet identifier in the console and writes it into the configuration as a literal string.

The deployment works for months. Then a new region is added, and in that region Terraform occasionally attempts to create a security group rule before the security group it belongs to exists, and the apply fails intermittently.

**What is the underlying cause?**

* **A.** Terraform’s parallelism is too high and should be reduced with `-parallelism=1`

* **B.** Hardcoded identifiers create no references, so no dependency exists and ordering is undefined

* **C.** Security group rules must always be declared before security groups in the file

* **D.** The subnet data is stale and the configuration should be re-initialised

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Reduce parallelism:** Would make the failure rarer by serialising work, and the order would still be arbitrary. It hides an undefined ordering rather than defining it.

* **B | No reference, no dependency (CORRECT):** Terraform derives ordering from references. A literal string carries the right value and declares no relationship at all.

* **C | Declaration order matters:** Terraform is declarative. Position in the file has no effect on ordering; only the dependency graph does.

* **D | Stale data, re-init:** `init` handles backend, providers and modules. It has nothing to do with resource ordering, and no data source is involved here.

```hcl
# Broken: Hardcoded ID creates no graph edge
resource "aws_security_group_rule" "allow_http" {
  type              = "ingress"
  from_port         = 80
  to_port           = 80
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = "sg-0123456789abcdef0" # Hardcoded literal!
}

# Fixed: Attribute reference guarantees aws_security_group.web is created first
resource "aws_security_group_rule" "allow_http" {
  type              = "ingress"
  from_port         = 80
  to_port           = 80
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.web.id
}
```

> **THE SIGNAL:** It worked for months because Terraform happened to choose a workable order. Nothing changed except the luck.

### Worked Scenario 2 of 4

**Scenario:**
A configuration manages an application stack. It must deploy into a shared VPC that predates Terraform and is managed by a central platform team, who tag it with a known name.

A junior engineer writes a `resource` block for the VPC so that the configuration is complete and self-documenting, then runs `plan`.

**What will happen, and what should be done?**

* **A.** Terraform will adopt the existing VPC automatically, since the tag matches

* **B.** Terraform will plan to create a second VPC. Use a data source to look up the existing one

* **C.** Terraform will error, because a resource cannot be declared for an object that already exists

* **D.** Terraform will plan correctly, but the VPC will be destroyed on the next apply

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Adopts it automatically:** Terraform never adopts existing objects by matching attributes. Module 4 explained why tags were rejected as an identity mechanism.

* **B | Creates a second one (CORRECT):** Nothing is in state for that resource, so Terraform plans a create. The platform team owns the VPC, so it is a data source.

* **C | Terraform errors:** Terraform has no idea the object exists. It compares configuration with state, and state is empty here, so a create is the honest answer.

* **D | Destroyed next apply:** Mixes up the failure. The danger with a wrongly declared resource is destroying somebody else's object later, and that requires importing it first.

```hcl
# Wrong: Attempts to create a duplicate VPC
# resource "aws_vpc" "shared" {
#   cidr_block = "10.0.0.0/16"
#   tags       = { Name = "shared-vpc" }
# }

# Right: Queries the existing VPC without taking ownership
data "aws_vpc" "shared" {
  tags = {
    Name = "shared-vpc"
  }
}
```

> **THE SIGNAL:** Apply the destroy test. If this configuration were destroyed, should the shared VPC go with it? Obviously not. So it is a data source.

### Worked Scenario 3 of 4

**Scenario:**
A configuration creates a cluster, then uses a data source to read the cluster's generated endpoint, which several downstream resources consume. An engineer adds `depends_on` to the data block, reasoning that the cluster must exist before it can be read.

The next plan shows the data source as `will be read during apply`, and every downstream resource now shows its arguments as `known after apply`. Reviewers say the plan has become useless.

**What should the engineer do?**

* **A.** Keep `depends_on` and accept it, since ordering correctness matters more than plan readability

* **B.** Remove `depends_on` and reference a cluster attribute in the data block, creating an implicit dependency

* **C.** Add `depends_on` to the downstream resources as well, so ordering is explicit throughout

* **D.** Run plan with `-refresh=false` so the data source is read from cache instead

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Accept the trade:** Presents a false choice. An implicit dependency gives the same ordering guarantee without deferring the read, so nothing has to be traded.

* **B | Reference an attribute instead (CORRECT):** A reference establishes ordering and keeps the value predictable, which is HashiCorp's stated preference over `depends_on`.

* **C | `depends_on` everywhere:** Spreads the cause rather than removing it. More explicit dependencies on changing resources means more of the plan becoming unknown.

* **D | Plan with `-refresh=false`:** Refresh concerns re-reading existing state. It does not make a deferred data source resolve, and it would hide external changes as well.

```hcl
# Before: Explicit depends_on defers the read whenever the cluster changes
data "aws_eks_cluster" "main" {
  name       = "prod-cluster"
  depends_on = [aws_eks_cluster.main]
}

# After: Referencing the resource's name attribute creates an implicit dependency
data "aws_eks_cluster" "main" {
  name = aws_eks_cluster.main.name
}
```

> **THE SIGNAL:** `depends_on` with a changing dependency defers the read. Everything downstream inherits that unknown, which is why the plan emptied out.

### Worked Scenario 4 of 4

**Scenario:**
A shared module ships a startup script alongside its Terraform files and reads it when configuring instances. The module author tests it from the module's own directory and everything works.

A consuming team adds the module to their root configuration and the apply fails, reporting that the script file cannot be found.

**What is the most likely cause?**

* **A.** The module reads the file using `path.root`, which resolves to the caller's directory

* **B.** Shared modules cannot include files other than `.tf` files

* **C.** The consuming team must run `terraform get` before the file becomes available

* **D.** The file must be passed in as an input variable; modules cannot read files at all

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | `path.root` instead of `path.module` (CORRECT):** In the author's own directory the two are identical, so the bug is invisible until somebody calls the module from elsewhere.

* **B | Only `.tf` files allowed:** Modules routinely ship scripts, templates and policy documents. Nothing restricts a module directory to Terraform files.

* **C | Run `terraform get`:** `terraform get` installs modules, and `init` already does it. The module was clearly installed, since Terraform reached the point of reading the file.

* **D | Pass the file in:** Modules can read files perfectly well. Passing the content in would work and would push a detail onto every consumer for no reason.

```hcl
# Broken when called from a root module: looks in the caller's directory
# user_data = file("${path.root}/init.sh")

# Fixed: always resolves relative to the module's own directory
user_data = file("${path.module}/init.sh")
```

> **THE SIGNAL:** Testing a module from its own directory cannot catch this class of bug, because that is the one place both paths agree.

## 17. Module 7 Recap

* **`resource` means Terraform owns it. `data` means somebody else does.**

* **Data source addresses carry a `data` prefix.** Three segments, not two.

* **References create dependencies.** A hardcoded identifier gives no ordering.

* **Data reads defer to apply when they depend on something changing.**

* **`depends_on` on a data block is usually wrong.** Prefer an attribute reference.

* **`path.module` for anything a module ships.** `path.root` breaks elsewhere.

> **ON THE EXAM:** Arguments go in, attributes come out, and computed attributes are why plans say `known after apply`.
