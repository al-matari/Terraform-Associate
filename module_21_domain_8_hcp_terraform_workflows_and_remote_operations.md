# Module 21 - Domain 8: HCP Terraform: Workflows and Remote Operations

**Three ways to start a run, three places it can execute, and what you lose by choosing the wrong one.**

| Domain | Course Weight | Module |
| ----- | ----- | ----- |
| Domain 8 of 8 | 12% | Module 21 of 27 |

> *"HCP Terraform is not just a place to keep state. It is a place where runs execute, and most of its features depend on that."*

## 1. What HCP Terraform Adds

* **Managed state**, versioned and encrypted, with locking, and no backend for you to operate.

* **Remote execution**, in a consistent environment rather than on whichever machine ran the command.

* **Secure variable storage**, including secrets, held by the service rather than in files or a pipeline.

* **Run history:** who ran what, when, with which plan, and who approved it.

* **Governance features** layered on the run: policy enforcement, notifications, run tasks. Module 23.

> **ON THE EXAM:** Every item after the first depends on the run happening remotely. State management is the only one that survives local execution.

```bash
# Inspect state remotely managed by HCP Terraform without downloading it locally
terraform state list
terraform state show aws_instance.web
```

## 2. The `cloud` Block

* A `cloud` block inside the `terraform` block, naming an organisation and a workspace. Terraform 1.1 onwards.

* It replaces the older `remote` backend, and cannot coexist with a `backend` block. Module 16.

* No interpolation, exactly like a `backend` block. Partial configuration works the same way.

* Workspaces can be selected by name, or by tags so one configuration maps to several.

* `terraform init` connects the working directory to the service, as it would any backend.

> **ON THE EXAM:** `cloud` and `backend` are mutually exclusive. With HCP Terraform you configure no backend at all, because the service manages state.

```hcl
terraform {
  required_version = ">= 1.1.0"

  cloud {
    organization = "acme-corp"

    workspaces {
      name = "payments-prod-us-east-1"
      # Or match multiple workspaces by tag instead of a fixed name:
      # tags = ["payments", "prod"]
    }
  }
}
```

```hcl
# Partial configuration: leave organization or workspace blank and supply at init time
terraform {
  cloud {
    organization = "acme-corp"

    workspaces {
      name = null
    }
  }
}
```

```bash
# Supply workspace name during initialization when using partial configuration
terraform init -cloud-workspace="payments-staging-us-east-1"
```

## 3. Authenticating

* `terraform login` opens a browser, you authorise, and a token is stored in your CLI configuration.

* The token lands in a credentials file under your home directory, not in the working directory.

* For automation, set the token in an environment variable named after the host instead.

* The token is a credential. It goes in a secret store, never in a repository.

* `terraform logout` removes it again.

> **ON THE EXAM:** Interactive login for a person, an environment variable for a pipeline. The same split as every other credential in this course.

```bash
# Interactive browser login for an engineer's workstation
terraform login
terraform login app.terraform.io

# Remove stored credentials when finished
terraform logout
terraform logout app.terraform.io
```

```bash
# Non-interactive authentication for CI/CD pipelines or automation
export TF_TOKEN_app_terraform_io="your-api-token-here"

# Optional: point Terraform to a custom CLI configuration file location
export TF_CLI_CONFIG_FILE="$HOME/.terraform.d/credentials.tfrc.json"
```

## 4. The Three Workflows

| Workflow | How a Run Starts |
| ----- | ----- |
| **UI and VCS-driven** | A push to the connected repository, or a button. HashiCorp calls this the primary mode |
| **CLI-driven** | `terraform plan` or `apply` from your terminal, executing remotely |
| **API-driven** | Your own tooling uploads a configuration and starts a run |

> **ON THE EXAM:** All three produce the same kind of run in the same environment. What differs is what triggers it.

```bash
# CLI-driven workflow: runs start from your terminal and execute in HCP Terraform
terraform init
terraform plan
terraform apply
```

```bash
# Example API-driven workflow step: uploading a configuration version archive
curl \
  --header "Authorization: Bearer $TF_TOKEN_app_terraform_io" \
  --header "Content-Type: application/vnd.api+json" \
  --request POST \
  --data '{"data":{"type":"configuration-versions","attributes":{"auto-queue-runs":true}}}' \
  "https://app.terraform.io/api/v2/workspaces/ws-EXAMPLE123/configuration-versions"
```

## 5. VCS-Driven or CLI-Driven?

| VCS-Driven | CLI-Driven |
| ----- | ----- |
| **The repository is the source of truth** | **The engineer starts the run** |
| Runs trigger on push automatically | Familiar `terraform plan` and `apply` |
| Speculative plans on pull requests | Output streams to the terminal |
| Nobody applies from a laptop | Fits an existing CI/CD pipeline |
| Configuration comes from a branch | Good first step when migrating |

* **The Tiebreaker:** The deciding question is what should trigger a run: a commit, or a person. Both execute in the same place.

```bash
# VCS-driven workflow: changes flow through Git branches and pull requests
git checkout -b feat/update-security-group
git add main.tf
git commit -m "Restrict SSH ingress to bastion CIDR"
git push -u origin feat/update-security-group
# Opening a pull request triggers a speculative plan in HCP Terraform
```

## 6. The Three Execution Modes

| Mode | Where the Run Happens |
| ----- | ----- |
| **Remote** | On HCP Terraform’s infrastructure. The default for a new workspace |
| **Local** | On your workstation. The workspace stores state only |
| **Agent** | On a lightweight agent you run, inside private or on-premises infrastructure |

> **ON THE EXAM:** Workflow is how a run starts. Execution mode is where it runs. Two independent settings, frequently confused.

```hcl
# Execution mode is configured on the HCP Terraform workspace (or via Terraform/API),
# not inside the `cloud` block itself. Example using the tfe provider:
resource "tfe_workspace" "app" {
  name           = "app-prod"
  organization   = "acme-corp"
  execution_mode = "remote" # "remote" | "local" | "agent"
}
```

## 7. What Local Execution Mode Costs You

* The workspace acts only as a remote backend for state. That is HashiCorp's own description.

* Many features rely on remote execution and are not available: policy enforcement, cost estimation, notifications.

* Workspace variables and variable sets are not evaluated at all in local execution mode.

* So values must come from your own environment, which is exactly what the service was meant to centralise.

* It remains legitimate for debugging, or where a run genuinely must happen on a particular machine.

> **ON THE EXAM:** Choosing Local silently disables most of what HCP Terraform is for. Nothing errors; the features simply stop applying.

```bash
# In local execution mode, workspace variables are ignored and local env vars are used
export TF_VAR_instance_type="t3.small"
export AWS_ACCESS_KEY_ID="local-dev-key"
export AWS_SECRET_ACCESS_KEY="local-dev-secret"

# Terraform runs locally on your workstation while storing/locking state in HCP Terraform
terraform plan
```

## 8. What a Remote Run Actually Does

* Terraform runs on HCP Terraform’s infrastructure, and the progress streams to your terminal.

* HashiCorp’s aim is an experience equivalent to local operations, including the confirmation prompt.

* The service always plans first, then applies that plan's output. The division is enforced, not optional.

* Variables and credentials come from the workspace, so your laptop needs no cloud credentials at all.

* Saved plans work remotely too, for workspaces without a linked repository, from CLI v1.6.

> **ON THE EXAM:** No cloud credentials on the workstation is the quiet security benefit. The engineer authenticates to HCP Terraform, and nothing else.

```bash
# Remote run streams logs to your terminal and prompts for confirmation before applying
terraform apply

# Saved plan workflow (CLI v1.6+) for workspaces without a linked VCS repository
terraform plan -out=tfplan
terraform apply tfplan
```

## 9. Agents

* A lightweight agent you run inside your own network, which polls HCP Terraform for work.

* For infrastructure the service cannot reach: private networks, on-premises systems, isolated environments.

* The connection is outbound, so no inbound access to your network is required.

* You keep policy enforcement, run history and variable management, unlike local execution mode.

* It is a paid feature rather than part of the free offering. Module 23 covers editions.

> **ON THE EXAM:** Agent mode is the answer for unreachable infrastructure. Local mode is not, because it gives up the governance features too.

```hcl
# Configuring an HCP Terraform workspace to execute runs via an agent pool
resource "tfe_workspace" "on_prem_k8s" {
  name           = "on-prem-k8s-prod"
  organization   = "acme-corp"
  execution_mode = "agent"
  agent_pool_id  = tfe_agent_pool.datacenter_pool.id
}
```

```bash
# Running the HCP Terraform agent binary inside the private network (outbound connection)
export TFC_AGENT_TOKEN="your-agent-token"
export TFC_AGENT_NAME="dc-rack-04-agent-01"

tfc-agent
```

## 10. Dynamic Credentials

* Short-lived credentials issued per run, rather than long-lived keys stored as workspace variables.

* HCP Terraform authenticates to your cloud, which trusts it, and the credential expires with the run.

* Nothing long-lived is stored, so there is no key to leak, rotate or forget.

* This is Module 2's advice and Module 13's ephemerality, provided as a managed feature.

* It requires remote execution, since the credential is issued to the run environment.

> **ON THE EXAM:** Storing a long-lived access key as a workspace variable works and is the weaker option. Dynamic credentials remove the secret entirely.

```hcl
# Provider configuration requires no static access keys or secret keys when using dynamic credentials
provider "aws" {
  region = "eu-central-1"
}
```

```bash
# Environment variables automatically injected into remote runs when AWS dynamic credentials
# are enabled on the workspace (for illustration of what the runner receives):
# TFC_AWS_PROVIDER_AUTH=true
# TFC_AWS_RUN_CLIENT_TOKEN=<short-lived-oidc-token>
# TFC_AWS_WORKLOAD_IDENTITY_AUDIENCE=aws.workload.identity
```

## 11. A Workspace Created by `init`

* Name a workspace that does not exist and `init` creates it, telling you it has done so.

* No variables are created by default, unless your organisation has a global variable set.

* HCP Terraform will use `*.auto.tfvars` files if present, but workspace-specific values usually still need setting.

* Execution mode defaults to Remote, and the workspace is not connected to any repository.

* HashiCorp's warning: an automatically created workspace might not be immediately ready to use.

> **ON THE EXAM:** A successful `init` and a working workspace are different things. The first apply often fails on missing variables.

```bash
# Referencing a non-existent workspace in the `cloud` block and running `init` creates it
terraform init
# Output includes notice that the workspace was created with default settings (no workspace vars)

# Attempting apply immediately before configuring required workspace variables often fails
terraform apply
```

## 12. Migrating to HCP Terraform

* Replace the `backend` block with a `cloud` block, then run `terraform init`.

* Terraform offers to migrate existing state into the workspace, as with any backend change.

* Back up your state first. Module 16's advice applies unchanged.

* Set workspace variables before the first run, since the configuration no longer reads your local environment.

* The CLI-driven workflow is the gentlest first step, because the commands you type do not change.

> **ON THE EXAM:** The migration is a backend migration with extra setup. What changes afterwards is where credentials and variables live.

```bash
# 1. Back up existing local state before migrating
cp terraform.tfstate terraform.tfstate.backup.$(date +%F)

# 2. Update configuration from `backend` to `cloud`, then initialize and confirm state migration
terraform init
# Respond "yes" when prompted to copy/migrate existing state to the HCP Terraform workspace

# 3. Run a remote plan/apply once workspace variables and credentials are configured
terraform plan
```

## 13. Reading the Scenario

| The Wording Says | It Is Pointing At |
| ----- | ----- |
| Policies stopped being enforced | Execution mode was set to Local |
| The repository should trigger runs | The VCS-driven workflow |
| Infrastructure we cannot reach from the internet | An agent, not local execution mode |
| Engineers should not hold cloud credentials | Remote execution, and dynamic credentials |
| The first apply failed on missing variables | An auto-created workspace has none |
| Custom tooling starts our deployments | The API-driven workflow |

> **ON THE EXAM:** Separate the two questions: what starts the run, and where it executes. Most confusion here is one being read as the other.

## 14. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
An organisation runs Sentinel policies on every workspace to enforce tagging and instance size limits. One team found remote runs slow to debug and changed their workspace's execution mode to Local.

Three months later an audit finds that team’s workspace has deployed resources violating two policies. No policy failures were recorded, and no runs errored.

**What happened?**

* **A.** The policies were misconfigured and silently passed everything

* **B.** Local execution mode disables remote operations, and policy enforcement depends on them

* **C.** Sentinel policies apply only to VCS-driven workspaces

* **D.** The team used `-auto-approve`, which bypasses policy checks

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Misconfigured policies:** They worked everywhere else in the organisation. One workspace differing points at a workspace setting, not at the policies.

* **B | Local disables remote operations (CORRECT):** HashiCorp lists policy enforcement, cost estimation and notifications as features requiring remote execution.

* **C | VCS-driven only:** Policies apply across workflows. What matters is the execution mode, not what triggered the run.

* **D | `-auto-approve` bypasses:** It skips the interactive confirmation, not the policy stage. A policy failure would still stop the run.

> **THE SIGNAL:** Nothing errored, which is the tell. The policies were not failing; they were never being evaluated.

### Worked Scenario 2 of 4

**Scenario:**
A team manages Kubernetes clusters that sit in a private data centre with no inbound internet access and no route from HCP Terraform’s runners. They want policy enforcement, run history and centrally managed variables.

One engineer suggests setting execution mode to Local so runs happen on a jump host inside the network.

**What should be used instead, and why?**

* **A.** Local execution mode is correct. It is the only way to reach private infrastructure

* **B.** An HCP Terraform agent, which runs inside the network and keeps the governance features

* **C.** Open inbound firewall rules so HCP Terraform's runners can reach the clusters

* **D.** The API-driven workflow, which does not require network access

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Local mode:** Would reach the clusters and would give up the three things they explicitly asked for. Scenario 1 is this decision playing out.

* **B | An agent (CORRECT):** The agent runs inside the network with an outbound connection, and runs remain HCP Terraform runs with policies, history and variables intact.

* **C | Open inbound rules:** Solves a networking constraint by removing it on a private data centre, which is the opposite of what agents exist to avoid.

* **D | API-driven:** Confuses workflow with execution mode. An API-driven run still executes somewhere, and by default that is HCP Terraform’s infrastructure.

> **THE SIGNAL:** Local and Agent both move execution off HCP Terraform’s runners. Only the agent keeps the run under HCP Terraform's control.

### Worked Scenario 3 of 4

**Scenario:**
An engineer adds a `cloud` block naming a workspace that does not exist yet and runs `terraform init`. Terraform reports that it created the workspace, and init succeeds.

She immediately runs `terraform apply`. The run starts remotely and fails, reporting that a required variable has no value. The same configuration applies without issue on her machine.

**What is the explanation?**

* **A.** The workspace is still being provisioned and needs a few minutes

* **B.** A new workspace has no variables. Her local environment supplied them before, and remote runs do not see it

* **C.** The `cloud` block does not support variables and she must switch to a `backend` block

* **D.** `terraform init` must be run a second time to synchronise variables

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Still provisioning:** HashiCorp does warn a new workspace ‘might not be immediately ready’, meaning settings need configuring — not that time alone fixes it.

* **B | No variables, and no local environment (CORRECT):** No variables are created by default, and a remote run executes on HCP Terraform's infrastructure with no sight of her shell.

* **C | `cloud` does not support variables:** Workspace variables are a core feature. The `cloud` block itself takes no interpolation, which is a different restriction.

* **D | Run init twice:** Invents a synchronisation step. Init connects the directory to the workspace; it never uploads environment variables.

> **THE SIGNAL:** The planted detail is that it works locally. That is what proves the value was coming from her environment all along.

### Worked Scenario 4 of 4

**Scenario:**
A regulated team wants their Git repository to be the single source of truth. Every change must be reviewed as a pull request with a plan attached, and nobody should be able to apply from a workstation.

They currently use the CLI-driven workflow with remote execution.

**What should they change?**

* **A.** Nothing. Remote execution already prevents applying from a workstation

* **B.** Move to the VCS-driven workflow, so runs trigger from the repository and pull requests get speculative plans

* **C.** Switch execution mode to Agent, which enforces repository-based runs

* **D.** Move to the API-driven workflow, which is the only one supporting approvals

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Nothing needed:** Remote execution changes where a run happens, not who can start one. An engineer can still type `terraform apply` and trigger a real run.

* **B | VCS-driven workflow (CORRECT):** Runs trigger from the repository, pull requests receive speculative plans, and the branch becomes the source of truth.

* **C | Agent mode:** Execution mode again, answering a question about triggering. An agent changes where a run executes and nothing about what starts it.

* **D | API-driven only:** Invents an exclusivity. Approvals are available across workflows, and the API-driven route would mean building tooling for no reason.

> **THE SIGNAL:** Option A is the sharp one. Remote execution moves the run off the laptop; it does not stop the laptop starting it.

## 15. Module 21 Recap

* **Three workflows: UI and VCS-driven, CLI-driven, API-driven.** What starts a run.

* **Three execution modes: Remote, Local, Agent.** Where it runs.

* **Local mode makes the workspace a state store only**, disabling policies and variables.

* **Agent mode keeps the governance features while running inside your network.**

* **The `cloud` block replaces the `backend` block and takes no interpolation.**

* **A new workspace has no variables**, and remote runs cannot see your local environment.

> **ON THE EXAM:** Remote execution means your workstation holds no cloud credentials. Dynamic credentials go further and store no key at all.