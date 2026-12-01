# Module 15 - Domain 5: Terraform Modules: Module Versioning and the Registry

**The `version` argument, publishing requirements, and why module pinning matters more than provider pinning.**

| Domain | Course Weight | Module | 
| ----- | ----- | ----- | 
| Domain 5 of 8 | 10% | Module 15 of 27 | 

> *"Providers are constrained and then locked. Modules are constrained only. The constraint is all you get."*

## 1. The `version` Argument

* `version` goes in the `module` block, alongside `source`. It uses the same operators as providers.

* It works only with registry sources, public or private. Nothing else accepts it.

* Put `version` on a Git or local source and Terraform errors. Those pin by `ref`, or not at all.

* Recall the operators from Module 3: equals, not equals, the comparisons, and the pessimistic form.

* Constraints from every module are combined, and Terraform selects the newest release satisfying all of them.

```hcl
# Valid: registry source with version constraint operators
module "network_core" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.1.0"

  name = "prod-vpc"
  cidr = "10.0.0.0/16"
}

# Invalid: version is rejected on non-registry sources (Git / local)
module "network_git_error" {
  source  = "git::https://example.com/vpc.git"
  version = ">= 1.0.0" # Error: version argument is not supported for non-registry sources
}
```

> **ON THE EXAM:** Registry sources support `version`. Git sources support `ref`. Local paths support neither, because there is nothing to select from.

## 2. Which Pin Does Which Source Take?

| Source | How You Pin It | 
| ----- | ----- | 
| **Public registry** | `version` argument. Full operator set | 
| **Private registry** | `version` argument. Identical behaviour | 
| **Generic Git** | `ref` argument, naming a tag, branch or commit | 
| **GitHub or Bitbucket shorthand** | `ref` argument, same as generic Git | 
| **HTTP, S3 or GCS archive** | The URL itself. Point it at a versioned artefact | 
| **Local path** | Nothing. Whatever is on disk is what runs | 

```hcl
# Public registry
module "from_public_registry" {
  source  = "terraform-aws-modules/s3-bucket/aws"
  version = ">= 4.0.0, < 5.0.0"
}

# Generic Git pinned to a tag or commit SHA
module "from_generic_git" {
  source = "git::https://github.com/org/terraform-module-app.git?ref=v1.2.0"
}

# GitHub shorthand pinned to a ref
module "from_github_shorthand" {
  source = "org/app/aws"
  version = "2.3.1" # Public/private registry shorthand
}

# GitHub shorthand using Git protocol with ref
module "from_github_git_ref" {
  source = "github.com/org/terraform-module-app?ref=8f3c1a2"
}

# HTTP / S3 / GCS archive pointing to a versioned bundle
module "from_archive" {
  source = "https://releases.example.com/terraform/modules/compute-v1.4.2.tar.gz"
}

# Local path (no version or ref)
module "from_local" {
  source = "../modules/local-helper"
}
```

> **ON THE EXAM:** Only the first two accept `version`. Everything else pins by naming one specific thing, or does not pin at all.

## 3. The Consequence of No Lock File

* Terraform never records which module version it selected. There is no module entry in the lock file.

* So on every `init`, it re-resolves and takes the newest release that satisfies your constraint.

* Two machines initialising on different days can therefore run different module code.

* HashiCorp's own remedy: use an exact version constraint if you need the same version every time.

* A pessimistic constraint is not a pin. It still allows the rightmost component to move.

```hcl
# Drift risk: allows any 5.1.x release
module "drifting_module" {
  source  = "terraform-aws-modules/iam/aws"
  version = "~> 5.1.0"
}

# Reproducible: exact version constraint
module "pinned_module" {
  source  = "terraform-aws-modules/iam/aws"
  version = "5.1.2"
}
```

```shell
# Inspect .terraform.lock.hcl: providers appear, modules do not
grep -E 'provider "|module "' .terraform.lock.hcl
```

> **ON THE EXAM:** This is Module 3's finding, restated as advice. Providers are reproducible by default; modules are reproducible only if you pin them.

## 4. How Strict Should a Module Pin Be?

| Exact Version | Pessimistic Constraint | 
| ----- | ----- | 
| **Reproducible, and manual** | **Convenient, and drifting** | 
| Every environment runs the same code | Patches arrive automatically | 
| Upgrades are a deliberate commit | No commit needed to take a fix | 
| Diffs show exactly what changed | Two environments may differ | 
| You must remember to move forward | A plan can change with no code change | 

```hcl
# Strict / reproducible across staging and prod
module "database_prod" {
  source  = "terraform-aws-modules/rds/aws"
  version = "6.5.0"
}

# Automatic patch updates within minor version 6.5.x
module "database_dev" {
  source  = "terraform-aws-modules/rds/aws"
  version = "~> 6.5.0"
}
```

* **The Tiebreaker:** The trade is different from providers, because there is no lock file underneath to make the loose option safe.

## 5. `init`, and Moving a Module Version

* `terraform init` installs modules into the `.terraform` directory. One of its three jobs, from Module 5.

* Changing a `source` or a `version` requires `init` again. `plan` will stop and tell you so.

* `terraform init -upgrade` re-resolves modules as well as providers against current constraints.

* `terraform get` installs modules only, without touching the backend or providers.

* Plain `init` does not reinstall a module that is already present and still satisfies the constraint.

```shell
# Standard initialisation (installs modules if missing or constraints changed)
terraform init

# Re-resolve and upgrade both modules and providers to newest matching versions
terraform init -upgrade

# Download/update modules only, without re-initialising backend or providers
terraform get
terraform get -update
```

> **ON THE EXAM:** `-upgrade` means both things at once: newest matching providers, and newest matching modules. It is not provider-only.

## 6. Publishing to the Public Registry

* GitHub, and the repository must be public. This applies to the public registry only.

* Named `terraform`, then the provider, then the name. Three parts, separated by hyphens.

* A repository description, which becomes the module's one-sentence summary.

* The standard module structure, so the registry can inspect it and generate documentation.

* Release tags in `x.y.z` form, optionally prefixed with a `v`. At least one is needed to publish.

```text
terraform-<PROVIDER>-<NAME>/
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
├── modules/
│   └── submodule-a/
└── examples/
    └── complete/
```

```shell
# Create and push a valid semantic version tag to trigger publishing
git tag v1.0.0
git push origin v1.0.0
```

> **ON THE EXAM:** Five requirements, and the naming one catches people. The name segment may contain further hyphens; the first two parts may not.

## 7. Releasing a New Version

* Push a properly formed Git tag. That is the entire release process for a public module.

* The registry notices the tag and publishes that version. No separate upload step exists.

* Tags that do not parse as a semantic version are ignored, silently.

* So a release named `release-2024-q3` will never appear, and nothing will tell you why.

* Versions are immutable once published. Fixing a mistake means publishing a new version.

```shell
# Recognized semantic version tags
git tag v1.1.0 && git push origin v1.1.0
git tag 1.1.1 && git push origin 1.1.1

# Ignored silently by the registry (not semver x.y.z)
git tag release-2024-q3 && git push origin release-2024-q3
```

> **ON THE EXAM:** Publishing initially is a one-off setup. After that, a version is a tag, which is why tag discipline becomes release discipline.

## 8. What the Registry Gives You Back

* Generated documentation from your variables, outputs and `README`. Descriptions become the docs.

* A browsable version history, and a usage example you can copy.

* Inputs, outputs, dependencies and provider requirements, all parsed from the source.

* Submodules and examples are parsed too, which is why the standard structure is a requirement.

* All of it is available through the UI and the API.

```hcl
variable "environment" {
  description = "Target deployment environment (e.g., dev, staging, prod)"
  type        = string
}

output "vpc_id" {
  description = "ID of the provisioned VPC"
  value       = aws_vpc.main.id
}
```

> **ON THE EXAM:** The structure requirement is not bureaucracy. The registry reads those directories to produce everything on this slide.

## 9. The Private Registry

* HCP Terraform and Terraform Enterprise both provide a private module registry for an organisation.

* The public GitHub requirement does not apply. That one is specific to the public registry.

* Publishing from version control with tag-based releases still requires `x.y.z` release tags.

* The address gains a hostname, so a private module reference has four parts instead of three.

* Modules can be marked no-code ready, for provisioning without writing configuration. Module 23.

```hcl
# Four-part private registry address: <HOSTNAME>/<ORG>/<MODULE>/<PROVIDER>
module "private_network" {
  source  = "app.terraform.io/acme-corp/network/aws"
  version = "2.0.0"
}
```

> **ON THE EXAM:** Private registry modules use the `version` argument exactly as public ones do. Only the address and the hosting differ.

## 10. The Advantage People Miss

* The private registry downloads and stores the module source code itself.

* It serves downloads and controls access using HCP Terraform API tokens.

* So consumers do not need access to the module's source repository, even running from the CLI.

* With a Git source, every consumer needs credentials for that repository. Every pipeline too.

* That difference is often the real reason to move from Git sources to a private registry.

```shell
# Authenticate CLI to HCP Terraform / Terraform Enterprise using an API token
terraform login app.terraform.io

# Initialise configuration consuming private registry modules via API token
terraform init
```

> **ON THE EXAM:** Versioning is the obvious benefit. Decoupling module consumption from source repository permissions is the quieter one.

## 11. Reading the Scenario

| The Wording Says | It Is Pointing At | 
| ----- | ----- | 
| Terraform rejected the `version` argument | The source is not a registry. Use `ref` instead | 
| The same config gave different results | An unpinned module, re-resolved on `init` | 
| Every environment must run identical code | An exact version constraint. There is no lock file | 
| The module never appeared in the registry | Naming, or a tag that is not a semantic version | 
| Consumers need repo credentials to `init` | A Git source. A private registry removes that | 
| A fix was published but nobody picked it up | An exact pin, working as intended | 

> **ON THE EXAM:** Half these questions are decided by remembering there is no module lock file. The other half by the five publishing requirements.

## 12. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A regulated team must be able to demonstrate that the code deployed to production is byte-for-byte the code that was reviewed. They pin every provider with a pessimistic constraint and commit the dependency lock file.

They use registry modules with the same pessimistic constraints, reasoning that the approach worked for providers.

**What is wrong with this, and what should change?**

* **A.** Nothing. The lock file records module selections alongside providers

* **B.** Modules are not locked. Use exact version constraints for the modules

* **C.** Switch the modules to Git sources, which are locked by commit hash

* **D.** Run `terraform init -upgrade` before every apply so all environments match

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | The lock file covers modules:** It does not, and never has. HashiCorp states the lock file tracks only provider dependencies.

* **B | Pin modules exactly (CORRECT):** With no lock file underneath, an exact constraint is the only mechanism that guarantees the same module version every time.

* **C | Use Git sources:** A `ref` can name a commit, so this can work. It also loses the `version` argument and the registry, to solve something an exact pin solves already.

* **D | `-upgrade` everywhere:** The opposite of what they need. It re-resolves to the newest matching release every time, maximising the drift they are trying to eliminate.

> **THE SIGNAL:** The reasoning that failed them is the reasonable one: what worked for providers should work for modules. The lock file is the difference.

### Worked Scenario 2 of 4

**Scenario:**
An engineer prepares a module for the public registry. The repository is public on GitHub, follows the standard module structure, and has a description. She tags the release as `release-2026-03` and clicks publish.

The registry accepts the repository but shows no available versions.

**What is the problem?**

* **A.** The repository must be named with a `terraform` prefix, provider and name

* **B.** Release tags must be a semantic version, optionally prefixed with `v`. Other tags are ignored

* **C.** A module needs at least three released versions before any are shown

* **D.** The publish step requires a signed tag for verification

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Naming:** A real requirement, and ruled out here: the registry accepted the repository, which it would not have done had the name been wrong.

* **B | The tag is not a version (CORRECT):** The registry identifies versions from tags in `x.y.z` form, optionally prefixed with `v`. Anything else is ignored silently.

* **C | Three versions needed:** Invents a rule. One release tag is enough, and at least one is required to publish initially.

* **D | Signed tags:** Provider releases involve signing. Module publishing has no such requirement.

> **THE SIGNAL:** The registry accepted the repository and found no versions. That split tells you the naming passed and the tags did not.

### Worked Scenario 3 of 4

**Scenario:**
A platform team distributes modules from a private Git repository. Every consuming team needs a deploy key, and every pipeline needs credentials for that repository. Onboarding a new team takes two days, mostly spent on access requests.

They already use HCP Terraform for their runs.

**What would most reduce the onboarding burden?**

* **A.** Make the module repository readable by everyone in the organisation

* **B.** Publish the modules to the HCP Terraform private registry

* **C.** Vendor the modules into each consuming repository with a sync job

* **D.** Move to local path sources so no credentials are needed

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Open the repository:** Reduces the requests and grants write-adjacent visibility to everyone, and still requires each pipeline to hold VCS credentials.

* **B | Use the private registry (CORRECT):** The registry stores the source and serves downloads via API tokens, so consumers need no access to the module repository at all.

* **C | Vendor with a sync job:** Module 14’s divergence problem, deliberately reintroduced. Every consumer holds a copy that can drift.

* **D | Local path sources:** Local paths cannot cross repository boundaries in any reliable way, and they support no `version` argument at all.

> **THE SIGNAL:** The registry decouples module consumption from source repository permissions. That is often the real reason teams adopt it.

### Worked Scenario 4 of 4

**Scenario:**
A configuration sources a module from a generic Git repository with a `ref` argument pinning it to a tag. An engineer adds a `version` argument set to a pessimistic constraint, wanting the same behaviour registry modules have.

`terraform init` fails.

**Why, and what achieves the intent?**

* **A.** The `version` argument works only with registry sources. Change the `ref`, or move to a registry

* **B.** The `version` and `ref` arguments conflict. Remove `ref` and keep `version`

* **C.** Git sources need a `version_constraint` argument rather than `version`

* **D.** The constraint syntax differs for modules; only exact versions are allowed

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Registry sources only (CORRECT):** A registry publishes a list of versions to choose among; a Git URL does not. Achieving range-based selection means publishing to a registry.

* **B | They conflict:** Implies `version` would work alone on a Git source. It would not. The source type is what makes it invalid, not the combination.

* **C | `version_constraint`:** Invents an argument. There is no such thing on a `module` block.

* **D | Only exact versions:** Backwards. Registry modules accept the full operator set; the problem is that this source is not a registry.

> **THE SIGNAL:** A constraint needs a set of candidates to choose from. A registry publishes one; a Git `ref` names a single commit and nothing else.

## 13. Module 15 Recap

* **`version` works with registry sources only.** Git pins by `ref`; local paths pin not at all.

* **Modules are never recorded in the lock file**, so a constraint is all the pinning you get.

* **Use an exact version where reproducibility matters.** That is HashiCorp's own advice.

* **Five publishing requirements:** public GitHub, three-part name, description, standard structure, `x.y.z` tags.

* **The private registry stores the source**, so consumers need no repository access.

* **A release is a tag.** Tags that are not semantic versions are ignored silently.

> **ON THE EXAM:** `terraform init -upgrade` re-resolves modules as well as providers. It is not a provider-only flag.