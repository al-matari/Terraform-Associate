# Module 06 - Domain 3: Reading a Plan, `fmt`, `validate`, `show`, `output`, `console`

**The symbols, the summary, and the five commands that inspect rather than change.**

| Domain | Course Weight | Module |
| :--- | :--- | :--- |
| Domain 3 of 8 | 16% | Module 6 of 27 |

> *"The plan is the artefact you approve. If you cannot read it precisely, approval means nothing."*

## 1. The Plan Symbols

| Symbol | Action |
| :--- | :--- |
| **`+`** | Create. This resource does not currently exist |
| **`-`** | Destroy. Terraform will remove this resource |
| **`~`** | Update in place. Changed without destroying and recreating |
| **`-/+`** | Replace. Destroyed, then recreated |
| **`<=`** | Read. A data source will be read during apply, not at plan time |

```text
Terraform will perform the following actions:

  # data.aws_ami.ubuntu will be read during apply
 <= data "aws_ami" "ubuntu" { ... }

  # aws_instance.web will be updated in-place
  ~ resource "aws_instance" "web" { ... }

  # aws_s3_bucket.logs will be created
  + resource "aws_s3_bucket" "logs" { ... }

  # aws_security_group.legacy will be destroyed
  - resource "aws_security_group" "legacy" { ... }

  # aws_db_instance.primary must be replaced
-/+ resource "aws_db_instance" "primary" { ... }
```

> **ON THE EXAM:** The gap between `~` and `-/+` is the difference between a config change and an outage. Read that symbol before anything else.

## 2. Reading a Single Resource Block

* A header line names the resource and the action, such as `will be updated in-place` or `must be replaced`.

* `forces replacement` appears beside the specific attribute causing it. That attribute is the whole story.

* `(known after apply)` means the value cannot be computed yet, because it comes from the provider.

* A destroy may be annotated because it is not in configuration, meaning you deleted the block.

* Changed values are shown as `old -> new`, so you can see exactly what moved.

```hcl
# Example: Changing an immutable attribute (availability_zone) triggers replacement
resource "aws_instance" "app" {
  ami               = "ami-0c55b159cbfafe1f0"
  instance_type     = "t3.medium"
  availability_zone = "eu-central-1b" # Changed from eu-central-1a
}
```

```text
  # aws_instance.app must be replaced
-/+ resource "aws_instance" "app" {
      ~ arn               = "arn:aws:ec2:eu-central-1:123456789012:instance/i-0abc123" -> (known after apply)
      ~ availability_zone = "eu-central-1a" -> "eu-central-1b" # forces replacement
      ~ id                = "i-0abc123" -> (known after apply)
        instance_type     = "t3.medium"
        # (12 unchanged attributes hidden)
    }

  # aws_eip.old_ip will be destroyed
  # (because aws_eip.old_ip is not in configuration)
  - resource "aws_eip" "old_ip" {
      - id        = "eipalloc-0987654321" -> null
      - public_ip = "203.0.113.42" -> null
    }
```

> **ON THE EXAM:** When a plan surprises you, find the line marked `forces replacement`. It names the single attribute responsible.

## 3. The Summary, and What Terraform Tells You Unprompted

* Every plan ends with a count: so many to add, to change, and to destroy.

* If nothing differs, Terraform reports that no actions need to be taken. That is a successful plan.

* Terraform separately reports changes made outside of Terraform that it noticed during the refresh.

* That section is drift. It is the difference between state and reality, not between state and configuration.

* Reading the count first, then the drift note, then the blocks, is a habit worth forming.

```text
Note: Objects have changed outside of Terraform

Terraform detected the following changes made outside of Terraform since the
last "terraform apply" which may have affected this plan:

  # aws_security_group.web has changed
  ~ resource "aws_security_group" "web" {
        id   = "sg-0123456789abcdef0"
        name = "web-sg"
      ~ tags = {
          + "ManualHotfix" = "true"
        }
    }

Unless you have made equivalent changes to your configuration, or ignored the
relevant attributes using ignore_changes, the following plan may include
actions to undo or respond to these changes.

─────────────────────────────────────────────────────────────────────────────

Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_security_group.web will be updated in-place
  ~ resource "aws_security_group" "web" {
        id   = "sg-0123456789abcdef0"
      ~ tags = {
          - "ManualHotfix" = "true" -> null
        }
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

```text
# When configuration, state, and reality all match:
No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration
and found no differences, so no changes are needed.
```

> **ON THE EXAM:** A plan with zero changes and a long drift section is not a quiet plan. Somebody has been editing your infrastructure.

## 4. `terraform fmt`

* Rewrites configuration files to the canonical format and style. A subset of the documented style conventions.

* Intentionally opinionated, with no customisation options. The goal is consistency between codebases, not your favourite style.

* By default it only processes the current directory. Subdirectories need `-recursive`.

* Terraform's own generated configuration conforms to it, so following it keeps everything consistent.

* Works well as a pre-commit hook, which is where HashiCorp suggests putting it.

```hcl
# Before running `terraform fmt` (misaligned equals, inconsistent indentation)
resource "aws_s3_bucket" "example" {
bucket = "my-tf-test-bucket"
  acl    = "private"

    tags = {
      Name = "My bucket"
    Environment = "Dev"
  }
}
```

```bash
$ terraform fmt
main.tf
```

```hcl
# After running `terraform fmt` (canonical two-space indent, aligned equals)
resource "aws_s3_bucket" "example" {
  bucket = "my-tf-test-bucket"
  acl    = "private"

  tags = {
    Name        = "My bucket"
    Environment = "Dev"
  }
}
```

> **ON THE EXAM:** It is a formatter, not a linter. It never tells you your configuration is wrong, only that it is untidy.

## 5. `fmt` Options

| Option | Effect |
| :--- | :--- |
| **`-check`** | Do not write. Exit non-zero if any file needs formatting |
| **`-diff`** | Show what would change, as a diff |
| **`-recursive`** | Process subdirectories too. Off by default |
| **`-list=false`** | Suppress the list of filenames that were or would be changed |
| **`-write=false`** | Do not overwrite files. Implied by `-check` |

```bash
# Preview formatting changes across all subdirectories without modifying files
$ terraform fmt -check -diff -recursive
modules/network/main.tf
--- old/modules/network/main.tf
+++ new/modules/network/main.tf
@@ -1,4 +1,4 @@
 resource "aws_vpc" "main" {
-cidr_block = "10.0.0.0/16"
+  cidr_block = "10.0.0.0/16"
 }

$ echo $?
3
```

> **ON THE EXAM:** `-check` plus `-recursive` is the pipeline combination. It fails the build rather than quietly rewriting the repository.

## 6. The Canonical Format Is Allowed to Change

* The canonical format may change in minor ways between Terraform versions.

* HashiCorp does not consider new formatting rules to be a breaking change.

* So after upgrading Terraform, run `fmt` across your modules as part of adopting the new version.

* New rules are usually expansions of style already documented, so surprises are small.

* This is why a `fmt` check can start failing on a repository nobody has touched.

```bash
# Routine upgrade workflow after bumping the Terraform CLI version
$ terraform version
Terraform v1.10.0

$ terraform fmt -recursive
main.tf
modules/vpc/variables.tf

$ git diff
# Review minor spacing/alignment adjustments introduced by the newer CLI
```

> **ON THE EXAM:** A formatting check that fails after a CLI upgrade is expected behaviour, not a broken pipeline.

## 7. `terraform validate`

* Checks that a configuration is syntactically valid and internally consistent.

* That includes attribute names and value types for resources and modules, and references that do not resolve.

* It does not access remote services. No provider APIs, no remote state, no credentials.

* It works regardless of any provided variables or existing state, so no values are needed.

* Primarily useful for reusable modules, and safe to run automatically on save or in CI.

```hcl
# main.tf containing an unsupported argument and a broken reference
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  invalid_arg   = true
  subnet_id     = aws_subnet.non_existent.id
}
```

```bash
$ terraform validate
╷
│ Error: Unsupported argument
│
│   on main.tf line 4, in resource "aws_instance" "web":
│    4:   invalid_arg   = true
│
│ An argument named "invalid_arg" is not expected here.
╵
╷
│ Error: Reference to undeclared resource
│
│   on main.tf line 5, in resource "aws_instance" "web":
│    5:   subnet_id     = aws_subnet.non_existent.id
│
│ A managed resource "aws_subnet" "non_existent" has not been declared in the
│ root module.
╵
```

> **ON THE EXAM:** Validate answers ‘is this configuration coherent?’ It never answers ‘will this work against my cloud account?’.

## 8. `validate` or `plan`?

| `validate` Answers | `plan` Answers |
| :--- | :--- |
| **Is this configuration coherent?** | **What would happen if I applied this?** |
| Structure, types, names, references | Real state, real provider APIs |
| No credentials needed | Credentials required |
| No state needed, no variables needed | Variable values required |
| Fast, offline, safe on every save | Slower, and the only real answer |

```bash
# Validating a module offline without AWS credentials or .tfvars files
$ unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY
$ terraform validate
Success! The configuration is valid.

# Running plan without credentials or required variables fails immediately
$ terraform plan
╷
│ Error: No valid credential sources found
```

* **The Tiebreaker:** A green `validate` means the code is shaped correctly. It says nothing about whether the change is safe or will succeed.

## 9. Two More Details About `validate`

* Validate requires an initialised working directory, with providers and modules installed. It needs their schemas.

* For CI, initialise without touching the backend: `terraform init -backend=false`, then `validate`.

* `plan` and `apply` validate automatically before doing any other work.

* So `validate` is not a required step in the core workflow. It is a fast, cheap check placed earlier.

* `-json` gives machine-readable output for a pipeline to parse.

```bash
# Standard CI sequence for validating modules without backend access
$ terraform init -backend=false
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Installing hashicorp/aws v5.80.0...
Terraform has been successfully initialized!

$ terraform validate -json
{
  "format_version": "1.0",
  "valid": true,
  "error_count": 0,
  "warning_count": 0,
  "diagnostics": []
}
```

> **ON THE EXAM:** Validate needs `init` but not a backend. That combination is exactly what a module's CI pipeline wants.

## 10. `terraform show`

* With no arguments, prints the current state in human-readable form.

* Given a saved plan file, prints that plan in the same readable form.

* That second form is how a reviewer inspects a plan generated elsewhere, such as by a pipeline.

* `-json` produces machine-readable output, and is the supported way to build tooling.

* Reading the raw state file yourself is not supported. The format is internal and may change.

```bash
# 1. Inspect current state in human-readable form
$ terraform show
# aws_instance.web:
resource "aws_instance" "web" {
    ami           = "ami-0c55b159cbfafe1f0"
    id            = "i-0abc123def456"
    instance_type = "t3.micro"
    public_ip     = "54.194.22.10"
}

# 2. Save a binary plan file and inspect it later (or in a separate CI review job)
$ terraform plan -out=tfplan.binary
$ terraform show tfplan.binary

# 3. Export a plan or state as JSON for policy engines (e.g., OPA / Sentinel)
$ terraform show -json tfplan.binary > tfplan.json
```

> **ON THE EXAM:** `show` is the supported interface to state and to plan files. It is the answer whenever a question involves inspecting either.

## 11. `terraform output`

* Reads root module output values from state. Not from configuration, and not from the provider.

* With no name it prints all of them. With a name it prints one.

* By default a string is printed with quotes, which breaks shell scripts that use the value directly.

* `-raw` prints the bare value with no quotes and no formatting. Use it when piping into something else.

* Outputs marked `sensitive` are redacted in normal output. `-raw` and `-json` will still reveal them.

```hcl
output "lb_hostname" {
  value = aws_lb.main.dns_name
}

output "db_password" {
  value     = random_password.db.result
  sensitive = true
}
```

```bash
# Print all root outputs (sensitive values are redacted)
$ terraform output
db_password = <sensitive>
lb_hostname = "prod-alb-123456.eu-central-1.elb.amazonaws.com"

# Single output includes quotes by default
$ terraform output lb_hostname
"prod-alb-123456.eu-central-1.elb.amazonaws.com"

# Use -raw in shell scripts to omit quotes (also reveals sensitive values!)
$ LB_HOST=$(terraform output -raw lb_hostname)
$ echo "Checking http://$LB_HOST/health"
Checking http://prod-alb-123456.eu-central-1.elb.amazonaws.com/health

# Machine-readable JSON output for automation
$ terraform output -json
{
  "db_password": {
    "sensitive": true,
    "type": "string",
    "value": "s3cr3tP@ssw0rd!"
  },
  "lb_hostname": {
    "sensitive": false,
    "type": "string",
    "value": "prod-alb-123456.eu-central-1.elb.amazonaws.com"
  }
}
```

> **ON THE EXAM:** Outputs come from state, so a value cannot appear until it has been applied. `-raw` exists for scripts; `-json` for tooling.

## 12. `console`, `graph`, and `version`

* `terraform console` is an interactive prompt for evaluating expressions against your configuration graph, and state.

* It is the fastest way to answer ‘what does this function actually return’. Module 9 leans on it.

* `terraform graph` emits the dependency graph in DOT format, for rendering with a graph tool.

* `terraform version` prints the CLI version and the versions of installed providers.

* It also tells you when a newer Terraform release is available.

```bash
# Interactive expression evaluation against configuration and state
$ terraform console
> cidrsubnet("10.0.0.0/16", 8, 2)
"10.0.2.0/24"
> aws_instance.web.public_ip
"54.194.22.10"
> exit

# Non-interactive single expression check via pipe
$ echo 'upper("eu-central-1")' | terraform console
"EU-CENTRAL-1"

# Emit dependency graph in DOT format and render with Graphviz
$ terraform graph
digraph {
  compound = "true"
  newrank = "true"
  subgraph "root" {
    "[root] aws_instance.web (expand)" -> "[root] aws_subnet.public (expand)"
  }
}
$ terraform graph | dot -Tsvg > graph.svg

# Check CLI and provider versions
$ terraform version
Terraform v1.10.0
on linux_amd64
+ provider registry.terraform.io/hashicorp/aws v5.80.0
```

> **ON THE EXAM:** `console` reads state, so it can evaluate expressions against real values rather than hypothetical ones.

## 13. Reading the Scenario

| The Wording Says | It Is Pointing At |
| :--- | :--- |
| Check code without credentials or state | `terraform validate`, after `init -backend=false` |
| Fail the build if code is untidy | `terraform fmt -check -recursive` |
| A reviewer must inspect a plan built by CI | `terraform show` against the saved plan file |
| A script needs an output value with no quotes | `terraform output -raw` |
| Why is this resource being recreated? | The attribute annotated `forces replacement` |
| Somebody changed things in the console | The ‘changes outside of Terraform’ section |

> **ON THE EXAM:** None of these commands change infrastructure. If a scenario needs something changed, none of them is the answer.

## 14. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A team’s pipeline runs `terraform validate` on every pull request and treats a pass as confirmation that the change is safe to merge. Plans are only generated after merge, during deployment.

A change passes `validate`, merges, and then fails at deployment because the configuration references a subnet that does not exist in the target account.

**Why did `validate` not catch this?**

* **A.** Validate was run before `terraform init`, so it had no provider schemas

* **B.** Validate checks configuration only and never contacts provider APIs or remote state

* **C.** Validate skips data sources, which is where the subnet lookup happens

* **D.** Validate requires variable values, and none were supplied in the pipeline

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Run before `init`:** Validate does require an initialised directory, and it would have failed loudly rather than passing. The scenario says it passed.

* **B | Never contacts remote services (CORRECT):** Validate verifies structure, types and references using local schemas. Whether a subnet exists in an account is a question only `plan` can ask.

* **C | Skips data sources:** Invents an exemption. Validate checks data blocks like any other, for attribute names and types. It just cannot execute the lookup.

* **D | Needs variable values:** Backwards. HashiCorp states `validate` works regardless of any provided variables or existing state, which is why it suits reusable modules.

> **THE SIGNAL:** Nothing failed. The pipeline asked a structural question and treated the answer as a contextual one.

### Worked Scenario 2 of 4

**Scenario:**
A repository has passed its formatting check for two years. The pipeline runs `terraform fmt -check -recursive`. Nobody has changed the Terraform code this week.

After the pipeline image was rebuilt and picked up a newer Terraform CLI, the formatting check now fails on forty files across the repository.

**What is the most likely explanation?**

* **A.** The newer CLI applies additional formatting rules. This is expected and not a breaking change

* **B.** The `-recursive` flag behaves differently in newer versions and is now scanning vendor directories

* **C.** The repository was reformatted by a third-party tool during the image rebuild

* **D.** `fmt -check` is non-deterministic and should be replaced with `fmt -diff`

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | New rules in a new CLI (CORRECT):** HashiCorp states the canonical format may change in minor ways between versions and that new rules are not a breaking change.

* **B | `-recursive` changed:** Plausible-sounding and unsupported. Recursive has meant subdirectories since it was introduced, and the count would be far larger.

* **C | A third-party tool:** The image rebuild changed the tool, not the repository. Nothing in the pipeline writes back to source.

* **D | `fmt` is non-deterministic:** It is entirely deterministic for a given version, which is the whole point of a canonical format. `-diff` shows more detail; it changes no outcome.

> **THE SIGNAL:** The planted detail is that nobody changed the code. When inputs are constant and output changes, the tool changed.

### Worked Scenario 3 of 4

**Scenario:**
A deployment script captures a load balancer hostname from Terraform and passes it to a health check command. The script uses `terraform output lb_hostname` and stores the result in a shell variable.

Every health check fails. The logs show the tool attempting to reach a hostname that includes double quotation marks at both ends.

**What should the script use instead?**

* **A.** `terraform output -raw lb_hostname`

* **B.** `terraform show lb_hostname`

* **C.** `terraform console`, piping the output name into it

* **D.** `terraform output -json lb_hostname`, then use the value directly

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | `output -raw` (CORRECT):** `-raw` prints the bare value with no quoting or formatting, which is exactly what a shell variable needs.

* **B | `show` with a name:** `show` prints whole state or a whole plan file. It does not take an output name and cannot select a single value.

* **C | `console` piping:** Console can evaluate the expression, and it is an interactive tool wrapped in a script. `-raw` exists so you do not have to.

* **D | `output -json`:** Closer, and it returns a JSON document that still needs parsing. It would leave the quotes unless something extracted the value.

> **THE SIGNAL:** Default output is formatted for a human reading a terminal. `-raw` is formatted for another program.

### Worked Scenario 4 of 4

**Scenario:**
An engineer changes one tag on a managed database and expects an in-place update. The plan instead shows the database with `-/+` and the header ‘must be replaced’. Elsewhere in the block, one line reads `forces replacement`.

She is under time pressure and the change is considered routine.

**What should she do?**

* **A.** Apply. The plan symbol indicates an update with a brief interruption

* **B.** Read the attribute marked `forces replacement`, because the database will be destroyed and recreated

* **C.** Re-run plan with `-refresh=false`, since stale state is the usual cause of a replacement

* **D.** Apply with `-replace` on the database, which performs the same change more safely

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Apply, it is an update:** Misreads the symbol. `-/+` is destroy then create, not update. For a database that means data loss unless something else protects it.

* **B | Read the `forces replacement` line (CORRECT):** That annotation names the single attribute responsible, which is both the explanation and, usually, the thing to change.

* **C | Plan with `-refresh=false`:** Skips reading reality, so it would hide information rather than add any. Replacement comes from a configuration difference, not from stale data.

* **D | Apply with `-replace`:** Asks for the destruction explicitly. It is the correct tool for a degraded resource and here it would guarantee the outcome she wants to avoid.

> **THE SIGNAL:** Time pressure plus a routine-looking change is when replacement symbols get skimmed. That combination is the actual hazard.

## 15. Module 6 Recap

* **Plus create (`+`), minus destroy (`-`), tilde update in place (`~`), minus-slash-plus replace (`-/+`).** The last one is the one to slow down for.

* **`forces replacement` names the single attribute responsible.** Find it before you argue with the plan.

* **`fmt` is a formatter, not a linter, and it is not recursive by default.**

* **The canonical format may change between versions.** A check failing after an upgrade is expected.

* **`validate` never contacts remote services.** Coherent is not the same as correct or permitted.

* **`show` inspects state and plan files. `output -raw` is for scripts.** Both read from state.

> **ON THE EXAM:** Everything in this module is read-only. If a scenario needs infrastructure changed, none of these commands is the answer.
