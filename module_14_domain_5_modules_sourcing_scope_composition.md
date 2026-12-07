# Module 14 - Domain 5: Modules: Sourcing, Scope, Composition

**Where a module comes from, what crosses its boundary, and when not to write one.**

| Domain | Course Weight | Module |
| ----- | ----- | ----- |
| Domain 5 of 8 | 10% | Module 14 of 27 |

> *"A module is a directory containing Terraform files. Nothing more. You have been writing one all along."*

## 1. Root and Child

* The **root module** is the directory where you run Terraform. Every configuration has exactly one.

* A **child module** is any module called by another, through a `module` block.

* Child modules can call further children. The relationships form a tree with the root at the top.

* Terraform reads only the current directory. Subdirectories are separate modules, not part of this one.

* So a module is not a special file or a keyword. It is a directory, viewed from outside.

```text
project-root/              # <-- Root module (where you run terraform commands)
├── main.tf
├── variables.tf
└── modules/
    └── network/           # <-- Child module (ignored unless called via a module block)
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

```bash
# Running Terraform in project-root makes it the root module
cd project-root
terraform init
terraform plan
```

> **ON THE EXAM:** Module 8's point again: Terraform reads every `.tf` file in one directory and no further. That is what makes a directory a module.

## 2. The `module` Block

* `module`, then a name you choose, which becomes part of the address for everything inside.

* `source` is the only required argument. It tells Terraform where to find the code.

* `version` applies to registry sources only. Module 15 covers it.

* Every other argument sets one of the module's input variables. There is no separate `inputs` block.

* Changing `source` requires `terraform init` again. Module installation is one of `init`'s three jobs.

```hcl
module "web_cluster" {
  # Required argument
  source  = "terraform-aws-modules/ec2-instance/aws"
  
  # Optional meta-argument (registry sources only)
  version = "~> 5.0"

  # Meta-arguments available on module blocks
  count      = 1
  depends_on = [aws_vpc.main]
  providers = {
    aws = aws.west
  }

  # All other arguments map directly to input variables in the child module
  name          = "web-server"
  instance_type = "t3.micro"
}
```

```bash
# Required whenever you add a module or modify its 'source' argument
terraform init
```

> **ON THE EXAM:** `count`, `for_each`, `depends_on` and `providers` are also available on a `module` block. Everything else is an input variable.

## 3. Where a Module Can Come From

| Source Type | Notes |
| ----- | ----- |
| **Local paths** | Must begin `./` or `../`. Not downloaded, read in place |
| **Terraform Registry** | `NAMESPACE/NAME/PROVIDER`. Supports the `version` argument |
| **Private registry** | The same, with a hostname in front |
| **GitHub and Bitbucket** | Recognised shorthand, no prefix needed |
| **Generic Git and Mercurial** | `git::` or `hg::` prefix, with a `ref` argument |
| **HTTP URLs, S3 and GCS buckets** | Archive files fetched over HTTP or from object storage |

```hcl
# 1. Local path
module "local_net" {
  source = "./modules/network"
}

# 2. Public Terraform Registry
module "public_vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.5.1"
}

# 3. Private Registry
module "private_vpc" {
  source  = "app.terraform.io/acme-corp/vpc/aws"
  version = "1.2.0"
}

# 4. GitHub Shorthand
module "gh_module" {
  source = "github.com/acme-corp/terraform-aws-s3?ref=v1.0.0"
}

# 5. Generic Git
module "git_module" {
  source = "git::https://git.internal.corp/infra/rds.git?ref=v2.4.1"
}

# 6. S3 Bucket Archive
module "s3_module" {
  source = "s3::https://s3-eu-west-1.amazonaws.com/acme-tf-modules/redis.zip"
}
```

> **ON THE EXAM:** Only registry sources support the `version` argument. Every other source pins by `ref`, by URL, or not at all.

## 4. Local Paths

* A local path must begin with `./` or `../`, which is how Terraform tells it apart from a registry address.

* Write a bare directory name and Terraform will try the public registry instead, and fail confusingly.

* Local paths are not installed. The files are already on disk, so Terraform just reads them where they are.

* Edit a local module and the change is live on the next plan, which makes development fast.

* So no `version` argument, and no copy in the modules cache. Whatever is on disk is what runs.

```hcl
# CORRECT: Leading './' signals a local filesystem path
module "app_security" {
  source = "./modules/security-group"
}

# INCORRECT: Missing './' causes Terraform to treat this as a registry lookup
module "broken_security" {
  source = "modules/security-group"
}
```

```bash
# Inspecting the module manifest shows local modules point directly to source disk paths
cat .terraform/modules/modules.json
# {"Modules":[{"Key":"","Source":"","Dir":"."},{"Key":"app_security","Source":"./modules/security-group","Dir":"modules/security-group"}]}

# Editing ./modules/security-group/main.tf takes effect immediately without re-running init
terraform plan
```

> **ON THE EXAM:** The leading dot-slash is not decoration. Without it the string is a registry address, and that is a whole different lookup.

## 5. An Absolute Path Is Not a Local Path

* Terraform does not treat an absolute filesystem path as a local path. Not a leading slash, not a drive letter.

* It treats it like a remote module and copies it into the local module cache.

* So edits stop taking effect immediately, and `init` must be re-run to pick them up.

* HashiCorp recommends against absolute paths, because they couple your configuration to one machine's layout.

* Relative paths are portable. Absolute ones work on your laptop and nowhere else.

```hcl
# ANTI-PATTERN: Absolute path behaves like a remote download, not a live local directory
module "shared_db" {
  source = "/Users/alex/projects/terraform/modules/database"
}
```

```bash
# Terraform copies the directory into .terraform/modules/shared_db during init
terraform init

# If you edit /Users/alex/projects/terraform/modules/database/main.tf:
terraform plan   # <-- Does NOT see your edits!
terraform init   # <-- Required to recopy the updated files into .terraform/modules/
terraform plan   # <-- Now sees your edits
```

> **ON THE EXAM:** Two things that look like local paths, and only one behaves like one. The relative prefix is what triggers the local behaviour.

## 6. Registry and Git Sources

* **Public registry:** three parts — namespace, name and target provider — separated by slashes.

* **Private registry:** the same three parts with a hostname in front, making four.

* GitHub and Bitbucket are detected automatically from the address. No prefix required.

* Generic Git needs the `git::` prefix, and should always carry a `ref` argument.

* Without `ref`, you get the default branch, whatever it happens to contain today.

```hcl
# Public Registry: <NAMESPACE>/<NAME>/<PROVIDER>
module "consul" {
  source  = "hashicorp/consul/aws"
  version = "~> 0.11.0"
}

# Private Registry: <HOSTNAME>/<NAMESPACE>/<NAME>/<PROVIDER>
module "internal_app" {
  source  = "tfe.acme.internal/platform/app-service/aws"
  version = "2.1.0"
}

# GitHub shorthand (no git:: needed) with tag ref
module "github_pinned" {
  source = "github.com/hashicorp/example?ref=v1.2.0"
}

# Generic Git with git:: prefix and commit SHA ref
module "git_pinned" {
  source = "git::https://example.com/vpc.git?ref=51d462976d84fdea54b47d80dcabbf680badcdb8"
}
```

> **ON THE EXAM:** A Git source with no `ref` is the module equivalent of a provider with no version constraint. It works until somebody merges something.

## 7. Sub-directories, With a Double Slash

* When a source is a repository or archive, the module may live in a sub-directory of it.

* A double slash (`//`) marks where the package ends and the path within it begins.

* The sub-directory portion must come before any arguments, such as `ref`. Order matters.

* Terraform still downloads the whole package, and then reads only that sub-directory.

* HashiCorp recommends putting each reusable module in the root of its own repository where possible.

```hcl
# Monorepo structure:
# repo-root/
# └── modules/
#     ├── networking/
#     └── compute/

# CORRECT: Repository URL -> '//' -> sub-directory path -> '?ref=' query parameter
module "monorepo_networking" {
  source = "git::https://git.acme.io/infra-monorepo.git//modules/networking?ref=v1.4.0"
}

# INCORRECT: Query parameter placed before the '//' sub-directory separator
module "broken_monorepo" {
  source = "git::https://git.acme.io/infra-monorepo.git?ref=v1.4.0//modules/networking"
}
```

> **ON THE EXAM:** This is how a monorepo of modules is consumed. One repository, many modules, each addressed after the double slash.

## 8. Reading a Source Address

| Source | What Terraform Does |
| ----- | ----- |
| `./modules/vpc` | Reads the directory in place. No install |
| `modules/vpc` | Looks on the public registry, and fails |
| `/opt/shared/vpc` | Treated as remote. Copied to the module cache |
| `terraform-aws-modules/vpc/aws` | Public registry. Accepts a `version` argument |
| `app.terraform.io/acme/vpc/aws` | Private registry. Also accepts `version` |
| `git::https://git.acme.io/tf.git//vpc?ref=v2.1` | Git, sub-directory `vpc`, pinned to tag `v2.1` |

```bash
# See what Terraform resolved and where each module is cached on disk
terraform init
ls -la .terraform/modules/
```

> **ON THE EXAM:** The last row shows the full ordering: package, then double slash and path, then the `ref` argument.

## 9. HashiCorp’s Guidance on Choosing

* **Local file paths** for closely related modules, used mainly to factor out repeated code in one repository.

* **A native module registry** for modules intended to be shared by multiple calling configurations.

* Other sources exist so you can distribute modules using infrastructure you already have.

* Local paths across repository boundaries are fragile, because they depend on where somebody cloned things.

* The deciding question: is this shared beyond this repository?

```hcl
# Single repository reuse -> Use a relative local path
module "frontend_service" {
  source = "./modules/ecs-service"
  name   = "frontend"
}

module "backend_service" {
  source = "./modules/ecs-service"
  name   = "backend"
}

# Multi-repository / cross-team sharing -> Use a module registry with version constraints
module "org_vpc" {
  source  = "app.terraform.io/acme/vpc/aws"
  version = "~> 3.0"
}
```

> **ON THE EXAM:** Factoring out repetition within one repository, or distributing to other teams. Those are different problems with different answers.

## 10. Interacting With Inputs and Outputs

* A caller sets inputs as arguments in the `module` block, matching the child's variable names.

* A caller reads outputs as `module`, the module name, then the output name (`module.<NAME>.<OUTPUT>`).

* Outputs chain. One module's output becomes another module's input, which is how flat composition works.

* A missing required input is an error at plan time, naming the module and the variable.

* A module’s variable descriptions and output descriptions are its documentation. The registry publishes them.

```hcl
# --- Child Module: ./modules/network/variables.tf ---
variable "cidr_block" {
  description = "The IPv4 CIDR block for the VPC."
  type        = string
}

# --- Child Module: ./modules/network/outputs.tf ---
output "vpc_id" {
  description = "The ID of the created VPC."
  value       = aws_vpc.this.id
}

# --- Root Module: ./main.tf ---
module "network" {
  source     = "./modules/network"
  cidr_block = "10.0.0.0/16" # Sets input variable
}

module "compute" {
  source = "./modules/compute"
  vpc_id = module.network.vpc_id # Chains output from 'network' into 'compute'
}

output "deployed_vpc_id" {
  value = module.network.vpc_id # Exposes child output from root module
}
```

> **ON THE EXAM:** Chaining outputs into inputs creates the dependency between two modules, exactly as a resource reference does.

## 11. Scope: What Crosses the Boundary

* Nothing is shared implicitly. A module cannot see the caller's variables, locals or resources.

* **In:** `module` block arguments, which set the child's input variables. That is the only route.

* **Out:** declared outputs. Undeclared internals are unreachable, as Module 8 established.

* Provider configurations are the exception. Default ones are inherited automatically.

* Aliased provider configurations are not inherited and must be passed with the `providers` meta-argument.

```hcl
# --- Root Module: ./providers.tf ---
provider "aws" {
  region = "us-east-1" # Default provider (inherited automatically by child modules)
}

provider "aws" {
  alias  = "dr"
  region = "us-west-2" # Aliased provider (NOT inherited automatically)
}

# --- Child Module: ./modules/replica/versions.tf ---
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      configuration_aliases = [aws.backup] # Declares that this module expects an aliased provider
    }
  }
}

# --- Root Module: ./main.tf ---
module "replica" {
  source = "./modules/replica"

  # Explicitly map root providers to child provider names
  providers = {
    aws        = aws    # Default provider
    aws.backup = aws.dr # Aliased provider passed explicitly
  }
}
```

> **ON THE EXAM:** One exception to ‘nothing is shared’, and it is providers. That asymmetry is examinable and easy to forget.

## 12. Composition

* **Flat composition:** a root module calls several children and wires them together.

* Deep nesting makes values travel through layers of pass-through variables.

* Each layer must declare, accept and forward every value.

* Flatter trees are easier to read and produce shorter resource addresses.

* Deep nesting also makes plan output harder to read, as addresses grow.

```hcl
# RECOMMENDED: Flat composition in the root module
module "vpc" {
  source = "./modules/vpc"
  cidr   = "10.0.0.0/16"
}

module "database" {
  source     = "./modules/rds"
  subnet_ids = module.vpc.private_subnets
}

module "app" {
  source      = "./modules/ecs"
  subnet_ids  = module.vpc.public_subnets
  db_endpoint = module.database.endpoint
}
```

```bash
# Flat composition produces clean, readable resource addresses in plan/state:
# module.vpc.aws_vpc.main
# module.app.aws_ecs_service.this

# Deep nesting produces unwieldy addresses and pass-through boilerplate:
# module.platform.module.compute_tier.module.ecs_cluster.aws_ecs_service.this
```

> **ON THE EXAM:** The cost of nesting is not performance. It is that every layer becomes a place where a value must be declared and forwarded.

## 13. The Standard Module Structure

* `main.tf`, `variables.tf`, `outputs.tf` at the root of the module. Convention, not requirement.

* A `README` describing what it does, and a `LICENSE` if it is published.

* An `examples` directory showing how to call it. These are separate root modules, not part of the module.

* A `modules` subdirectory for nested modules the main one uses.

* The registry reads this structure to generate documentation automatically.

```text
terraform-aws-s3-bucket/
├── README.md
├── LICENSE
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   └── bucket-policy/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── examples/
    ├── basic/
    │   └── main.tf
    └── complete/
        └── main.tf
```

> **ON THE EXAM:** Filenames still carry no meaning to Terraform. They carry meaning to the registry, to tooling, and to the next person.

## 14. When Not to Write a Module

* A thin wrapper around a single resource adds a layer and removes nothing.

* If every variable is passed straight through, the module is a rename, not an abstraction.

* It also constrains callers, who can now only use the arguments you chose to expose.

* A module earns its place when it encapsulates a decision: several resources wired together correctly.

* The test: does calling this module save the caller from knowing something they would otherwise need to know?

```hcl
# ANTI-PATTERN: Thin pass-through wrapper around a single resource
variable "bucket_name" { type = string }
variable "acl"         { type = string }

resource "aws_s3_bucket" "this" {
  bucket = var.bucket_name
  acl    = var.acl
}

# GOOD MODULE: Encapsulates organizational standards across multiple resources
resource "aws_s3_bucket" "this" {
  bucket = "${var.team}-${var.purpose}-data"
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "AES256" }
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

> **ON THE EXAM:** Modules are for encapsulating decisions, not for hiding resource types. A wrapper with no opinion is overhead with a version number.

## 15. Reading the Scenario

| The Wording Says | It Is Pointing At |
| ----- | ----- |
| Edits to the module are not taking effect | An absolute path, cached like a remote module |
| Terraform looked for it on the registry | A local path missing its `./` prefix |
| Shared across several repositories | A registry, not a relative path |
| Different results on different machines | A Git source with no `ref` argument |
| The module lives in a monorepo folder | A double slash before the `ref` argument |
| Every variable is passed straight through | A thin wrapper. Probably should not be a module |

> **ON THE EXAM:** Most sourcing questions are decided by one character: the leading dot, the double slash, or the missing `ref`.

## 16. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A developer is building a new networking module. Her root configuration references it with a source of `/home/dev/work/modules/networking`, an absolute path on her machine.

She edits the module, reruns plan, and sees no change. Running init again picks the edit up. She expected local modules to update immediately.

**What is happening?**

* **A.** Local modules are cached in state and require `-refresh` to update

* **B.** An absolute path is not treated as a local path. Terraform copies it into the module cache

* **C.** The module needs a `version` argument before edits are detected

* **D.** Plan does not read modules. Only apply reinstalls them

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Cached in state:** Modules are installed into the `.terraform` directory, not state. State records infrastructure bindings, as Module 4 established.

* **B | Absolute is not local (CORRECT):** HashiCorp documents that an absolute path is treated similarly to a remote module and copied into the local module cache.

* **C | Needs a version:** The `version` argument applies to registry sources only, and would be rejected here. It has nothing to do with detecting edits.

* **D | Only apply reinstalls:** Neither plan nor apply installs modules. Installation is one of `init`'s three jobs, which is exactly why `init` fixed it.

```hcl
# Fix: Replace the absolute path with a relative path
module "networking" {
  # source = "/home/dev/work/modules/networking" # <-- Cached on init
  source   = "../modules/networking"              # <-- Read live on every plan
}
```

> **THE SIGNAL:** Change the source to a relative path and the fast edit-and-plan loop returns. One character of prefix decides the behaviour.

### Worked Scenario 2 of 4

**Scenario:**
Nine teams across four repositories all deploy a similar service. Each repository has copied a set of module directories and references them with relative paths such as `../../shared/service`. Fixes are applied inconsistently, and two repositories have diverged. The platform team wants one authoritative copy with controlled adoption.

**What should they do?**

* **A.** Move the modules to one repository and reference them by absolute path from each consumer

* **B.** Publish the modules to a private registry and reference them with a version constraint

* **C.** Keep relative paths but add a script that copies the canonical module into each repository

* **D.** Combine all four repositories into a monorepo so relative paths resolve

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Absolute paths:** Requires every machine and every runner to have the same filesystem layout, which is precisely what HashiCorp warns against.

* **B | A private registry (CORRECT):** This is the documented purpose of a registry: modules shared by multiple calling configurations, with versioning and controlled adoption.

* **C | A copying script:** Automates the divergence rather than removing it. Every repository still holds its own copy, now with a script to maintain as well.

* **D | Merge into a monorepo:** Restructures four teams' repositories to solve a distribution problem. It also removes their ability to adopt changes independently.

```hcl
# Each team upgrades on their own schedule using version constraints
module "service" {
  source  = "app.terraform.io/acme-platform/service/aws"
  version = "~> 2.1.0"
}
```

> **THE SIGNAL:** The phrase ‘controlled adoption’ is the tell. Only a versioned source lets a team choose when to take a change.

### Worked Scenario 3 of 4

**Scenario:**
A configuration sources a module from a generic Git repository with a `git::` prefix and no `ref` argument. It has worked for a year.

A pipeline run in a fresh working directory now produces a plan proposing changes nobody made. The same configuration on an engineer's laptop, initialised months ago, plans no changes.

**What is the cause, and the fix?**

* **A.** The dependency lock file was not committed, so module versions diverged

* **B.** With no `ref`, each `init` takes the default branch as it is then. Pin with a `ref` to a tag

* **C.** The laptop's state is stale and should be refreshed

* **D.** Git sources require `terraform init -upgrade` on every run to stay consistent

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Missing lock file:** The lock file tracks providers only, as Module 3 established. It has never recorded module versions, so committing it would change nothing here.

* **B | No `ref`, so the branch moved (CORRECT):** Without a `ref`, `init` takes the default branch as it stands at that moment. The two environments installed at different times.

* **C | Stale state on the laptop:** Both environments share the same remote state. What differs is the module code each has installed, which state knows nothing about.

* **D | Always use `-upgrade`:** Would guarantee everyone tracks the moving branch, making the problem universal rather than intermittent.

```hcl
# Fix: Pin the Git source to an immutable tag or commit hash via ?ref=
module "core_infra" {
  # source = "git::https://git.acme.io/core.git"           # <-- Tracks moving default branch
  source   = "git::https://git.acme.io/core.git?ref=v3.2.0" # <-- Pinned to tag v3.2.0
}
```

> **THE SIGNAL:** Module 3's finding, arriving as an incident. Providers are locked and modules never were, so an unpinned module is genuinely unpinned.

### Worked Scenario 4 of 4

**Scenario:**
A team has written a module containing exactly one storage bucket resource. It declares eleven input variables, each passed straight through to the corresponding resource argument, and one output returning the bucket name.

A reviewer is asked whether this should be published to the private registry.

**What is the strongest response?**

* **A.** Yes. Every resource should be wrapped in a module for consistency

* **B.** Probably not. It adds a layer and a release cycle while encapsulating no decision

* **C.** Yes, but only after adding `count` so it can be made conditional

* **D.** No. Modules containing a single resource are rejected by the registry

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Wrap everything:** Consistency for its own sake. It also restricts callers to the eleven arguments chosen, where the resource offers many more.

* **B | It encapsulates nothing (CORRECT):** Eleven pass-through variables is a rename, not an abstraction. A module should save the caller from knowing something.

* **C | Add `count` first:** Improves a module that should not exist. Conditional creation works equally well on the resource directly.

* **D | The registry rejects it:** Invents a rule. Single-resource modules are perfectly valid and sometimes correct, when they encode defaults or policy.

> **THE SIGNAL:** A single-resource module is fine when it encodes an opinion: enforced encryption, naming, logging. Pure pass-through encodes nothing.

## 17. Module 14 Recap

* **A module is a directory of Terraform files.** The root module is one, and every configuration has it.

* **Local paths must begin `./` or `../`**, and are read in place rather than installed.

* **An absolute path is not a local path.** It is cached like a remote module.

* **Local paths for factoring out repetition; a registry for sharing across configurations.**

* **Nothing crosses the boundary except inputs and outputs**, apart from default provider configurations.

* **A Git source with no `ref` is unpinned**, and the lock file will not save you.

```bash
# Key CLI commands for working with modules:
terraform init            # Downloads/installs remote & absolute-path modules into .terraform/modules
terraform init -upgrade   # Updates modules to the newest versions allowed by version constraints
terraform get             # Downloads and updates modules without initializing backends or providers
```

> **ON THE EXAM:** A module should encapsulate a decision. Eleven pass-through variables around one resource encapsulates nothing.
