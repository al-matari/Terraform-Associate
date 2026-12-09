# Module 22 - Domain 8: HCP Terraform: Workspaces, Projects, Variable Sets

**A workspace is the unit of everything. A project is how you avoid managing two hundred of them one at a time.**

| Domain | Course Weight | Module |
| ----- | ----- | ----- |
| Domain 8 of 8 | 12% | Module 22 of 27 |

## 1. What an HCP Terraform Workspace Holds

* **One Terraform configuration**, from a repository, an upload, or the CLI.

* **One state file**, versioned, with every previous version retained.

* **Its own variable values**, including secrets, stored by the service.

* **Its own run history:** every plan and apply, who started it, and who approved it.

* **Its own permissions**, so who can plan and who can apply are separate questions.

### CLI vs. HCP Workspace Contrast & Configuration

In a CLI-driven workflow, your local configuration connects to an HCP Terraform workspace using the `cloud` block:

```hcl
# backend.tf - Connecting local CLI to an HCP Terraform Workspace
terraform {
  cloud {
    organization = "acme-corp"

    workspaces {
      name = "payments-api-prod"
    }
  }
}
```

```bash
# Authenticate CLI with HCP Terraform
terraform login

# Initialize the HCP Terraform backend (syncs state and workspace settings)
terraform init

# Note: In HCP Terraform, CLI workspace commands map to HCP workspaces,
# NOT just isolated local state files.
terraform workspace list
```

> **ON THE EXAM:** Module 18's contrast: a CLI workspace is a state file, and an HCP workspace is all of this. Learn both definitions.

## 2. Workspace Settings

* **Execution mode:** Remote, Local or Agent. Module 21, and the largest consequences.

* **Terraform version**, pinned per workspace, so upgrades can be staged.

* **VCS connection and branch**, plus a working directory for monorepos.

* **Auto-apply**, which applies a successful plan with no approval. Rarely right for production.

* **Notifications**, and **run tasks** calling an external service during a run.

### Managing Workspace Settings as Code (`tfe` Provider)

Platform teams often manage HCP Terraform itself using the official `hashicorp/tfe` provider:

```hcl
resource "tfe_workspace" "payments_prod" {
  name              = "payments-api-prod"
  organization      = "acme-corp"
  project_id        = tfe_project.payments.id
  terraform_version = "1.9.8"

  # Execution mode: "remote", "local", or "agent"
  execution_mode = "remote"

  # Rarely true for production
  auto_apply = false

  # Monorepo mapping: points this workspace to a specific subfolder
  working_directory = "services/payments-api/terraform"

  vcs_repo {
    identifier     = "acme-corp/infrastructure-monorepo"
    branch         = "main"
    oauth_token_id = var.github_oauth_token_id
  }
}
```

> **ON THE EXAM:** The working directory setting is how a monorepo of configurations maps onto many workspaces from one repository.

## 3. Projects

* **Projects** group workspaces, so their access, variables and settings can be managed collectively.

* Permissions apply at the project level, so a team gets access to a group rather than to each workspace.

* A workspace belongs to one project, and can be moved between them in its settings.

* Variable sets can be scoped to a project, so every workspace in it inherits those values automatically.

* Including **future ones**, which is what makes self-service workflows possible.

### Defining a Project and Team Access (`tfe` Provider)

```hcl
# Create a project boundary for a squad
resource "tfe_project" "payments" {
  organization = "acme-corp"
  name         = "payments-squad"
  description  = "All environments and microservices for the Payments team"
}

# Grant team-level access to the entire project (current and future workspaces)
resource "tfe_team_project_access" "payments_devs" {
  access     = "maintain" # Grants ability to create workspaces, plan, and apply
  team_id    = tfe_team.payments_engineers.id
  project_id = tfe_project.payments.id
}
```

> **ON THE EXAM:** The ‘and future ones’ part is the point. A new workspace in the project inherits credentials and permissions without anyone configuring it.

## 4. Why That Enables Self-Service

* Create a project for a team, and apply a variable set with their cloud credentials to it.

* Grant the team permission to create workspaces within that project.

* Every workspace they create inherits the credentials and the permissions, with no platform team involvement.

* HashiCorp names this directly: broader variable set scope enables self-service workflows.

* Without projects, each new workspace needs credentials and permissions configured by hand.

### Self-Service Developer Workflow

Once the platform team scopes credentials and permissions to `payments-squad`, a developer can create a brand-new workspace and deploy immediately without filing a ticket:

```hcl
# Developer's new service configuration (new-service/main.tf)
terraform {
  cloud {
    organization = "acme-corp"

    workspaces {
      project = "payments-squad"
      name    = "payments-ledger-dev"
    }
  }
}
```

```bash
# Developer creates the workspace via CLI and runs immediately;
# AWS credentials and permissions are inherited automatically from the project.
terraform init
terraform apply
```

> **ON THE EXAM:** This is objective 8c's real point. Projects are not just folders; they are the boundary that permissions and variables attach to.

## 5. Terraform Variables or Environment Variables?

| Terraform Variables | Environment Variables |
| ----- | ----- |
| **Inputs to the configuration** | **Set in the run environment** |
| Correspond to `variable` blocks in your code | Exported into the shell running Terraform |
| Referenced as `var.name` | Used for provider credentials |
| An HCL toggle allows complex types | Also `TF_LOG` and other `TF_` settings |
| The equivalent of a `.tfvars` entry | Not visible to `var.name` |

### Code & Shell Contrast

```hcl
# 1. Terraform Variables (category = "terraform")
# Must be declared in your .tf files and referenced via var.<name>
variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "allowed_cidrs" {
  type = list(string) # Requires the "HCL" toggle enabled in HCP Terraform UI
}

resource "aws_instance" "app" {
  instance_type = var.instance_type
  # ...
}
```

```bash
# 2. Environment Variables (category = "env")
# Exported directly into the remote runner's shell environment;
# NOT declared as variable {} blocks and NOT accessible via var.*
export AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
export AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
export AWS_DEFAULT_REGION="eu-central-1"
export TF_LOG="INFO"
```

* **The Tiebreaker:** Both live in the same workspace screen and behave differently. Credentials belong in the environment category.

## 6. Sensitive Variables

* Either kind can be marked `sensitive`, which is how credentials are stored in a workspace.

* A sensitive value is write-only in the interface. You can replace it; you cannot read it back.

* So the service holds the secret, rather than a file, a pipeline configuration, or somebody's laptop.

* Dynamic credentials go further, storing no long-lived secret at all. Module 21.

* The value still reaches state if a provider returns it. Module 4's rule has not changed.

### Sensitive Variable Declaration & State Behavior

```hcl
variable "db_master_password" {
  type        = string
  description = "Database password stored as a sensitive workspace variable"
  sensitive   = true
}

# Setting a sensitive variable via the tfe provider
resource "tfe_variable" "db_pass" {
  key          = "db_master_password"
  value        = var.initial_db_password
  category     = "terraform"
  workspace_id = tfe_workspace.payments_prod.id
  sensitive    = true # Write-only in UI/API after creation
}

# Warning: If passed into a resource attribute, it is still persisted in state!
resource "aws_db_instance" "main" {
  allocated_storage = 20
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  username          = "admin"
  password          = var.db_master_password # Stored in plaintext inside state JSON
}
```

> **ON THE EXAM:** Storing a secret in a workspace solves distribution, not persistence. That distinction is Module 13’s, and it still applies here.

## 7. Variable Sets

* A reusable collection of Terraform and environment variables, created once and applied to many places.

* Variables in a set behave exactly like workspace variables: available during runs, can be sensitive, support HCL types.

* The obvious use: one set of cloud credentials, applied wherever they are needed.

* Rotating a credential then means editing one variable set, not every workspace.

* They are created at the organisation level, then scoped to where they should apply.

### Creating a Variable Set (`tfe` Provider)

```hcl
# Create the Variable Set at the organization level
resource "tfe_variable_set" "aws_payments_creds" {
  name         = "aws-payments-credentials"
  description  = "Shared AWS IAM credentials for the Payments squad"
  organization = "acme-corp"
}

# Add environment variables to the set
resource "tfe_variable" "aws_access_key" {
  key             = "AWS_ACCESS_KEY_ID"
  value           = var.payments_aws_access_key
  category        = "env"
  sensitive       = true
  variable_set_id = tfe_variable_set.aws_payments_creds.id
}

resource "tfe_variable" "aws_secret_key" {
  key             = "AWS_SECRET_ACCESS_KEY"
  value           = var.payments_aws_secret_key
  category        = "env"
  sensitive       = true
  variable_set_id = tfe_variable_set.aws_payments_creds.id
}
```

> **ON THE EXAM:** The value is in rotation and consistency. One set edited once, instead of the same secret pasted into forty workspaces.

## 8. Variable Set Scopes

| Scope | Applies To |
| ----- | ----- |
| **Global** | All current and future workspaces in the organisation |
| **Project-scoped** | All current and future workspaces in the selected projects |
| **Workspace-scoped** | Only the workspaces you select |

### Scoping Examples (`tfe` Provider)

```hcl
# 1. Global Scope: Applies to ALL current and future workspaces in the org
resource "tfe_variable_set" "org_defaults" {
  name         = "org-global-defaults"
  organization = "acme-corp"
  global       = true
}

# 2. Project Scope: Applies to ALL current and future workspaces in the project
resource "tfe_project_variable_set" "payments_creds_scope" {
  variable_set_id = tfe_variable_set.aws_payments_creds.id
  project_id      = tfe_project.payments.id
}

# 3. Workspace Scope: Applies ONLY to explicitly attached workspaces
resource "tfe_workspace_variable_set" "legacy_override" {
  variable_set_id = tfe_variable_set.legacy_settings.id
  workspace_id    = tfe_workspace.payments_prod.id
}
```

> **ON THE EXAM:** Global and project scopes both include future workspaces. That is what makes them useful, and what makes them worth reviewing.

## 9. Precedence: The Rules That Matter

* Workspace-specific variables always overwrite variables from variable sets with the same key.

* Workspace-scoped and project-scoped sets take precedence over global sets.

* Workspace-specific variables and workspace-scoped sets beat project-scoped sets.

* The pattern: **the more specific the scope, the higher the precedence.**

* So a global default can be overridden for one workspace, which is the intended design.

### Precedence Stack Summary (Highest to Lowest)

```text
1. Priority Variable Set (Highest - overrides everything below)
2. Workspace-specific variable (Defined directly on the workspace)
3. Workspace-scoped Variable Set
4. Project-scoped Variable Set
5. Global Variable Set
6. CLI -var / -var-file / *.auto.tfvars / terraform.tfvars / variable default (Lowest)
```

> **ON THE EXAM:** More specific wins. That is the opposite direction from Module 8's file ordering, and the one exception is on the next slide.

## 10. When Two Sets of the Same Scope Collide

* Two variable sets at the same scope can define the same key. Something has to break the tie.

* HCP Terraform compares the variable set names and uses **lexical order**.

* So a set named starting with `A` wins over one starting with `B`, for a conflicting key.

* Not the most recently edited one. Editing a set does not change which one wins.

* Ordering is by Unicode code point, so it is a genuine string comparison rather than anything cleverer.

### Lexical Tie-Breaker Example

```hcl
# Both sets are attached to the same project and define "aws_region":
resource "tfe_variable_set" "set_a" {
  name         = "01-base-region" # Starts with '0' (ASCII 48) -> WINS
  organization = "acme-corp"
}

resource "tfe_variable_set" "set_b" {
  name         = "override-region" # Starts with 'o' (ASCII 111) -> LOSES
  organization = "acme-corp"
}
```

> **ON THE EXAM:** A conflict resolved by alphabetical order is invisible unless you know the rule. Prefer not creating the conflict.

## 11. Priority Variable Sets

* A variable set can be marked as a **priority set**, which inverts the usual direction.

* Its values overwrite variables with the same key set at more specific scopes.

* Including command line flags, `.auto.tfvars` files and `terraform.tfvars`.

* The use case: an organisation enforcing a value that individual workspaces must not override.

* It does not guarantee the configuration uses the variable. Somebody can hardcode a value instead.

### Priority Variable Set & The Hardcoding Loophole

```hcl
# Enforcing a variable value across the organization
resource "tfe_variable_set" "compliance_tags" {
  name         = "mandatory-cost-center"
  organization = "acme-corp"
  global       = true
  priority     = true # Overwrites workspace variables, .tfvars, and -var flags
}

resource "tfe_variable" "cost_center" {
  key             = "cost_center"
  value           = "CC-9900-GLOBAL"
  category        = "terraform"
  variable_set_id = tfe_variable_set.compliance_tags.id
}
```

```hcl
# Why priority sets are NOT a security control (The Hardcoding Gap):
variable "cost_center" {
  type = string # Receives "CC-9900-GLOBAL" from the priority set
}

resource "aws_s3_bucket" "data" {
  bucket = "acme-untracked-bucket"
  tags = {
    # Engineer ignores var.cost_center and hardcodes a literal string!
    # Priority variable sets cannot prevent this; Sentinel or OPA policies are required.
    CostCenter = "CC-0000-FAKE"
  }
}
```

> **ON THE EXAM:** HashiCorp's own advice: for stricter enforcement use policy checks or run tasks. A priority variable set is not a control.

## 12. Run Triggers

* A **run trigger** links two workspaces, so a successful apply in one queues a run in another.

* The use case: a networking workspace applies, and the workspaces that depend on it re-plan.

* Values usually flow between them through remote state outputs, as in Module 7.

* It queues a run; it does not apply one. Approval still follows the destination workspace's settings.

* This is how a large estate is split into several workspaces without losing the ordering between them.

### Linking Workspaces with Run Triggers & Remote State

```hcl
# 1. Platform configuration: Link upstream networking to downstream app workspace
resource "tfe_run_trigger" "network_to_payments" {
  workspace_id  = tfe_workspace.payments_prod.id   # Destination (queues a plan here)
  sourceable_id = tfe_workspace.core_networking.id # Upstream source (triggers on apply)
}
```

```hcl
# 2. Downstream application configuration (payments-prod/network.tf)
# Consumes outputs produced by the upstream workspace
data "terraform_remote_state" "network" {
  backend = "remote"

  config = {
    organization = "acme-corp"
    workspaces = {
      name = "core-networking-prod"
    }
  }
}

resource "aws_instance" "payment_worker" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.medium"
  subnet_id     = data.terraform_remote_state.network.outputs.private_subnet_ids[0]
}
```

> **ON THE EXAM:** Splitting one configuration into several workspaces was Module 5's advice about `-target`. Run triggers are what keeps them coordinated.

## 13. Reading the Scenario

| The Wording Says | It Is Pointing At |
| ----- | ----- |
| One workspace should differ from the default | A workspace-specific variable. More specific wins |
| Rotate a credential used by forty workspaces | One variable set, edited once |
| Let a team create its own workspaces | A project, with a variable set scoped to it |
| Two sets define the same key | Lexical order of the set names decides |
| Engineers must not override this value | A priority variable set, with its caveat |
| Re-plan downstream when networking changes | A run trigger, plus remote state outputs |

> **ON THE EXAM:** Most questions here reduce to scope. Ask how many workspaces the value should reach, and whether it must be overridable.

## 14. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A platform team creates a global variable set defining `instance_type` as a small size, so every workspace gets a sensible default. Production workspaces need a larger size, so an engineer sets a workspace-specific variable with the same key on each of them.

A colleague worries the global set will override the production values.

**What actually happens?**

* **A.** The global variable set wins, because it is defined at the organisation level

* **B.** The workspace-specific variable wins. Workspace variables always overwrite variable set values

* **C.** The run fails with a conflicting variable definition error

* **D.** Whichever was edited most recently wins

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | The global set wins:** Backwards. Organisation level means broadest scope, and the broadest scope has the lowest precedence unless the set is marked as priority.

* **B | The workspace variable wins (CORRECT):** HashiCorp states workspace-specific variables always overwrite variables from variable sets with the same key.

* **C | A conflict error:** Overriding is the intended design, not an error. HCP Terraform shows which value it will use rather than refusing to run.

* **D | Most recently edited:** The common assumption, and wrong even where a tiebreak is needed. Same-scope conflicts are broken by lexical order of set names.

> **THE SIGNAL:** Set a default broadly, override it narrowly. That is what the precedence order is designed to allow.

### Worked Scenario 2 of 4

**Scenario:**
A new squad needs to manage its own infrastructure. They will create roughly one workspace per service, expected to reach thirty over a year. Each needs the same cloud credentials and the same team permissions.

The platform team currently configures credentials and permissions on each new workspace by hand, which takes about a day per request.

**What should the platform team set up?**

* **A.** A global variable set, so every workspace in the organisation gets the credentials

* **B.** A project for the squad, a variable set scoped to it, and permission to create workspaces there

* **C.** A workspace-scoped variable set listing all thirty workspaces in advance

* **D.** A single shared workspace with CLI workspaces inside it for each service

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | A global variable set:** Would give one squad's credentials to every workspace in the organisation, including other teams’. Broad scope is the wrong tool for a bounded group.

* **B | A project and a scoped set (CORRECT):** Project scope covers current and future workspaces, so each new one inherits credentials and permissions with no ticket.

* **C | List thirty in advance:** They do not exist yet, and the list would need editing on every creation. It reintroduces the manual step it was meant to remove.

* **D | CLI workspaces inside one:** Module 18: a CLI workspace shares one configuration, one credential set and one permission boundary. It is not an environment or a service.

> **THE SIGNAL:** ‘Current and future workspaces’ is the phrase that decides this. Only global and project scopes include workspaces that do not exist yet.

### Worked Scenario 3 of 4

**Scenario:**
Two project-scoped variable sets are applied to the same project. One is named `aws-shared` and defines a region as one value. The other is named `zz-overrides`, created later specifically to change that region, and defines the same key with a different value.

Runs continue to use the original region. The engineer who created `zz-overrides` edits it again, with no effect.

**Why?**

* **A.** Project-scoped sets cannot define the same key twice, so the second is ignored entirely

* **B.** Same-scope conflicts are resolved by lexical order of the set names, and `aws-shared` sorts first

* **C.** Variable sets are cached, and the project must be re-saved to pick up edits

* **D.** The newer set needs to be marked sensitive before it takes effect

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Second set ignored:** It is not ignored, it is applied and then loses the tie. Its other, non-conflicting variables take effect normally.

* **B | Lexical order decides (CORRECT):** HCP Terraform compares variable set names and uses the one with lexical precedence. `'aws-shared'` sorts before `'zz-overrides'`.

* **C | Caching:** Invents a mechanism. Edits take effect on the next run; the edited value is simply losing the same tie every time.

* **D | Mark it sensitive:** Sensitivity controls whether a value can be read back in the interface. It has no bearing on precedence.

> **THE SIGNAL:** Naming a set to sort last is exactly backwards. The correct fix is a workspace-specific variable, or a priority set.

### Worked Scenario 4 of 4

**Scenario:**
A compliance team must ensure every workspace tags resources with a cost centre from an approved list. Engineers currently pass their own value with `-var`, and some workspaces override the organisation default.

The compliance team asks whether a priority variable set will guarantee the tag is correct everywhere.

**What is the accurate answer?**

* **A.** Yes. A priority variable set overrides everything, including `-var`, so the value is guaranteed

* **B.** It will override `-var` and `.tfvars` files, but cannot stop somebody hardcoding a value in the configuration

* **C.** No. Priority variable sets affect only environment variables, not Terraform variables

* **D.** Yes, provided every workspace is moved into a single project first

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Guaranteed:** Overstates it. HashiCorp says a priority set cannot guarantee the configuration uses the variable at all — only what the variable’s value would be.

* **B | Overrides inputs, not code (CORRECT):** HashiCorp's own caveat. For stricter enforcement they recommend policy checks or run tasks.

* **C | Environment variables only:** False. Variable sets hold both kinds, and priority applies to both.

* **D | One project first:** Scope affects reach, not the strength of the override. It also does not address the hardcoding gap.

> **THE SIGNAL:** The gap is real: a priority set controls the variable's value, and a hardcoded literal never reads the variable. Policy is the control.

## 15. Module 22 Recap

* **A workspace holds configuration, state, variables, run history and permissions.**

* **Projects group workspaces so access, variables and settings are managed collectively.**

* **Global and project scopes include future workspaces.** That is what enables self-service.

* **More specific scope wins, and workspace variables always beat variable sets.**

* **Same-scope conflicts are broken alphabetically**, not by which was edited last.

* **A priority set inverts the order**, and still cannot stop a hardcoded value.

> **ON THE EXAM:** Run triggers queue a run in a downstream workspace after an upstream apply. They do not approve it.
