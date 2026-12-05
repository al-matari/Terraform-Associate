# Module 09 - Domain 4: Complex Types, Expressions and Functions

**The type system, the expression forms, and the functions worth recognising by name.**

| Domain | Course Weight | Module | 
| ----- | ----- | ----- | 
| Domain 4 of 8 | 24% | Module 9 of 27 | 

> *"Terraform's type system exists so that mistakes surface at plan time rather than halfway through an apply."*

## 1. The Type System

| Family | Types | 
| ----- | ----- | 
| **Primitive** | `string`, `number`, `bool` | 
| **Collection** | `list`, `set`, `map`. One element type, many elements | 
| **Structural** | `object`, `tuple`. Each attribute or position typed separately | 
| **Special** | `any` accepts anything. `null` means absent | 

```hcl
variable "service_config" {
  type = object({
    name     = string
    replicas = number
    enabled  = bool
  })
}

variable "tuple_example" {
  type = tuple([string, number, bool])
}
```

> **ON THE EXAM:** Collections are homogeneous and structural types are not. That is the line between the two families.

## 2. `list` or `set`?

| `list` | `set` | 
| ----- | ----- | 
| **Ordered, duplicates allowed** | **Unordered, no duplicates** | 
| Elements have positions, indexed from zero | Elements have no position at all | 
| The same value may appear twice | Duplicates collapse into one | 
| Order is preserved and meaningful | Order is not preserved or meaningful | 
| Reordering it is a real change | Reordering it is not a change | 

```hcl
locals {
  ordered_ports = [80, 443, 80]
  unique_teams  = toset(["atlas", "beacon", "atlas"])
}
```

* **The Tiebreaker:** This is the most consequential distinction in the type system, because `count` uses positions and `for_each` uses keys (Module 10).

## 3. `map` or `object`?

| `map` | `object` | 
| ----- | ----- | 
| **Any keys, one value type** | **Fixed keys, each typed** | 
| Keys are arbitrary strings you choose | Attribute names are part of the type | 
| Every value has the same type | Each attribute has its own type | 
| Add keys freely without changing the type | Adding an attribute changes the type | 
| Good for tags and lookup tables | Good for a structured settings block | 

```hcl
variable "labels" {
  type = map(string)
  default = {
    env  = "prod"
    team = "platform"
  }
}

variable "endpoint" {
  type = object({
    host = string
    port = number
    tls  = bool
  })
}
```

* **The Tiebreaker:** If callers invent the keys, it is a `map`. If you fix the keys and they vary in type, it is an `object`.

## 4. Conversion, and `null`

* Terraform converts between primitives where it safely can. The string `"5"` satisfies a `number` constraint.

* It converts between collection types too, so a `list` can become a `set`, losing order and duplicates.

* That conversion is lossy and silent. Converting a `list` to a `set` discards ordering with no warning.

* `null` means the value is absent, which is different from an empty string or an empty list.

* Setting an argument to `null` tells Terraform to use the provider default, as if you had omitted it.

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "coriander-bucket"
  # Passing null omits the argument and falls back to provider default behavior
  force_destroy = null
}
```

```shell
echo 'tonumber("5")' | terraform console
echo 'toset(["b", "a", "b"])' | terraform console
```

> **ON THE EXAM:** `null` is not zero, not empty, and not false. It means ‘no value here’, and providers treat it as omission.

## 5. Operators and the Conditional Expression

* Arithmetic, comparison and logical operators work as you would expect from most languages.

* The conditional expression uses a question mark and a colon: `condition ? true_val : false_val`.

* Both result values are converted to the same type, so returning a string and a number gives you two strings.

* There is no `if` statement in Terraform. The conditional expression is the only branching form.

* Common pattern: choose an instance size or a count based on the environment name.

```hcl
variable "env" {
  type    = string
  default = "staging"
}

locals {
  instance_type = var.env == "prod" ? "m6i.large" : "t3.micro"
  replica_count = var.env == "prod" ? 3 : 1
}
```

> **ON THE EXAM:** Terraform is declarative, so there is no control flow. Conditionals choose between values, they do not choose whether code runs.

## 6. `for` Expressions

* A `for` expression transforms one collection into another, in square brackets or braces.

* Square brackets produce a tuple (`[for ...]`). Braces produce an object (`{for ...}`), and braces need a key and a value.

* An optional `if` clause filters, so you can transform and select at the same time.

* Iterating a map gives you two symbols, the key and the value. Iterating a list gives one.

* This is not a loop that creates resources. It builds a value. Resource repetition is `count` and `for_each`.

```hcl
locals {
  names = ["alpha", "beta", "gamma"]

  upper_names    = [for n in local.names : upper(n)]
  filtered_names = [for n in local.names : n if n != "beta"]
  name_map       = { for n in local.names : n => "${n}.internal" }
}
```

> **ON THE EXAM:** `for` expressions build values. `count` and `for_each` build resources. Confusing the two is a common wrong answer.

## 7. Splat Expressions

* A splat, written as `[*]`, pulls one attribute from every element of a list.

* It is shorthand for a simple `for` expression, and far more readable when it fits.

* It only works over a list. Applied to a single object it will not do what you expect.

* It pairs naturally with `count`, where instances form a list already.

* With `for_each` the instances form a map, so you want `values()` or a `for` expression instead.

---

**1. Basic splat vs. the equivalent `for` expression**

```hcl
variable "users" {
  default = [
    { name = "alice", role = "admin" },
    { name = "bob",   role = "dev"   },
    { name = "carol", role = "dev"   },
  ]
}

output "names_splat" {
  value = var.users[*].name
}

# Equivalent for expression (more verbose)
output "names_for" {
  value = [for u in var.users : u.name]
}
# Both return: ["alice", "bob", "carol"]
```

---

**2. Splat with `count` (instances already form a list)**

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}

output "web_ids" {
  value = aws_instance.web[*].id
}

output "web_private_ips" {
  value = aws_instance.web[*].private_ip
}
```

Without the splat you would write `[for i in aws_instance.web : i.id]`.

---

**3. Splat on a single object (the gotcha)**

Terraform wraps a non-list value in a single-element list, which is rarely what you want:

```hcl
variable "config" {
  default = { name = "app", port = 8080 }
}

output "surprise" {
  value = var.config[*].name
}
# Returns ["app"] (a one-element list), not "app"
```

If you just want the attribute, use `var.config.name`.

This wrapping is intentional for optional (nullable) values: `null` becomes `[]` and a non-null value becomes a one-element list, which is handy with `dynamic` blocks:

```hcl
variable "logging" {
  type    = object({ bucket = string })
  default = null
}

resource "aws_s3_bucket" "this" {
  bucket = "my-bucket"

  dynamic "logging" {
    for_each = var.logging[*]
    content {
      target_bucket = logging.value.bucket
    }
  }
}
```

---

**4. Splat with `for_each` (instances form a map)**

```hcl
resource "aws_instance" "web" {
  for_each      = toset(["a", "b", "c"])
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
}

# This does NOT work as hoped: the resource is a map, not a list
# output "ids" { value = aws_instance.web[*].id }

# Option 1: values() turns the map into a list, then splat
output "ids_values_splat" {
  value = values(aws_instance.web)[*].id
}

# Option 2: for expression producing a list
output "ids_list" {
  value = [for i in aws_instance.web : i.id]
}

# Option 3: for expression keeping the keys (a map)
output "ids_map" {
  value = { for k, i in aws_instance.web : k => i.id }
}
# {"a" = "i-...", "b" = "i-...", "c" = "i-..."}
```

---

**5. Useful splat variations**

```hcl
# Nested attribute access
output "first_ebs_ids" {
  value = aws_instance.web[*].root_block_device[0].volume_id
}

# Splat feeding another resource
resource "aws_lb_target_group_attachment" "web" {
  count            = length(aws_instance.web)
  target_group_arn = aws_lb_target_group.web.arn
  target_id        = aws_instance.web[count.index].id
}

# Splat inside a function
output "ip_list" {
  value = join(",", aws_instance.web[*].private_ip)
}
```

---

**Quick rule of thumb**

| Situation | Use |
|---|---|
| `count` resource or a list variable | `thing[*].attr` |
| `for_each` resource | `values(thing)[*].attr` or a `for` expression |
| Need to keep map keys | `{ for k, v in thing : k => v.attr }` |
| Single object | Plain `thing.attr`, not a splat |
| Optional (nullable) value into a `dynamic` block | `var.opt[*]` |

Terraform also supports the legacy `.*` splat syntax. Prefer `[*]`, as `.*` is the older style and behaves slightly differently when chained with index operations.


> **ON THE EXAM:** Splat suits `count`. `for_each` produces a map, and a splat over a map is a common mistake.

## 8. String Templates and Heredocs

* Interpolation embeds an expression in a string using `${...}`.

* Heredoc syntax carries multi-line strings (`<<EOF`). The indented form (`<<-EOF`) strips leading whitespace.

* Templates support directives with `%{...}`, giving conditionals and repetition inside a string.

* To output a literal `${`, double the dollar sign (`$${`). The same trick works for the percent form (`%%{`).

* For anything longer than a line or two, put it in a file and use `templatefile` instead.
---

**1. Interpolation**

```hcl
locals {
  bucket = "myapp-${var.env}-${var.region}"   # env = "prod", region = "eu-central-1"
  upper  = "APP_${upper(var.env)}"
  math   = "Port is ${8000 + 80}"
}
```

Result:

```
bucket = "myapp-prod-eu-central-1"
upper  = "APP_PROD"
math   = "Port is 8080"
```

---

**2. Heredoc: `<<EOF` vs `<<-EOF`**

```hcl
locals {
  plain = <<EOF
Hello ${var.env}
  keeps indent
EOF

  indented = <<-EOF
    Hello ${var.env}
      keeps relative indent
  EOF
}
```

Result (`plain` and `indented` are identical):

```
Hello prod
  keeps indent
```

---

**3. Conditional**

```hcl
locals {
  log = "level=%{ if var.debug }debug%{ else }info%{ endif }"   # debug = true
}
```

Result:

```
level=debug
```

---

**4. Loop (with `~` to strip stray blank lines)**

```hcl
# servers = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
output "hosts" {
  value = <<-EOT
    %{ for ip in var.servers ~}
    server ${ip}
    %{ endfor ~}
  EOT
}
```

Result:

```
server 10.0.0.1
server 10.0.0.2
server 10.0.0.3
```

Without the `~`, each directive line leaves an empty line behind.

---

**5. Escaping**

```hcl
locals {
  shell = "echo $${HOME}"
  doc   = "Use %%{ if } for conditionals"
}
```

Result:

```
shell = "echo ${HOME}"
doc   = "Use %{ if } for conditionals"
```

---

**6. `templatefile`**

`templates/app.conf.tpl`:

```
listen ${port};
%{ for host in hosts ~}
server_name ${host};
%{ endfor ~}
%{ if enable_ssl ~}
ssl_certificate /etc/ssl/${primary_host}.crt;
%{ endif ~}
```

```hcl
locals {
  conf = templatefile("${path.module}/templates/app.conf.tpl", {
    port         = 443
    hosts        = ["example.com", "www.example.com"]
    primary_host = "example.com"
    enable_ssl   = true
  })
}
```

Result:

```
listen 443;
server_name example.com;
server_name www.example.com;
ssl_certificate /etc/ssl/example.com.crt;
```

Only the variables you pass in are visible inside the template, and the same escaping rules apply.

---

**Quick rule of thumb**

| Need | Use |
|---|---|
| Insert a value | `"text-${expr}"` |
| Multi-line string | `<<-EOF` |
| If/else in a string | `%{ if }...%{ else }...%{ endif }` |
| Loop in a string | `%{ for x in list }...%{ endfor }` |
| Remove blank lines | `~` inside the directive |
| Literal `${` / `%{` | `$${` / `%%{` |
| Longer than a line or two | `templatefile("path", { vars })` |

> **ON THE EXAM:** Heredocs are for readability in configuration. Real templates belong in their own file, rendered with `templatefile`.

## 9. Functions

* Terraform ships a large library of built-in functions, grouped into documented categories.

* Numeric, string, collection, encoding, filesystem, date and time, hash and crypto, IP network, and type conversion.

* You cannot write your own function in the Terraform language. There is no `function` block in HCL.

* Functions are pure. Given the same inputs they return the same output, with no side effects.

* `terraform console` is the right way to learn one. Type the call, see the result, no infrastructure involved.

```hcl
locals {
  subnet_cidr = cidrsubnet("10.10.0.0/16", 8, 2)
  host_ip     = cidrhost(local.subnet_cidr, 10)
}
```

```shell
echo 'cidrsubnet("10.10.0.0/16", 8, 2)' | terraform console
```

> **ON THE EXAM:** Learn the categories rather than memorising signatures. Questions name a task, and you need to know which category solves it.

## 10. Provider-Defined Functions, Since Terraform 1.8

* Providers can now supply functions, not just resources and data sources. Added in Terraform 1.8.

* Called with a namespaced syntax: `provider::<local_name>::<function_name>`.

* Launch examples: `arn_parse` and `arn_build` in AWS, `direxists` in `local`, `rfc3339_parse` in `time`.

* The provider must be declared in `required_providers`, exactly as in Module 2.

* They must be pure and offline. A provider function makes no API calls and has no side effects.

```hcl
locals {
  parsed_arn = provider::aws::arn_parse("arn:aws:s3:::coriander-bucket")
}

output "arn_region" {
  value = local.parsed_arn.region
}
```

> **ON THE EXAM:** The old answer ‘Terraform has only built-in functions’ is now outdated. You still cannot write one in HCL, but providers can ship them.

## 11. Functions Worth Recognising

| Function | What It Does | 
| ----- | ----- | 
| **`lookup(map, key, default)`** | Read a map key, falling back to a default if absent | 
| **`merge(a, b, ...)`** | Combine maps. Later arguments win on conflicts | 
| **`toset` / `tolist` / `tomap`** | Convert between collection types explicitly | 
| **`length` / `keys` / `values`** | Count a collection, or pull out its keys or values | 
| **`file` / `templatefile`** | Read a file. `templatefile` also renders variables into it | 
| **`cidrsubnet` / `cidrhost`** | Calculate subnet ranges and host addresses from a prefix | 

```hcl
locals {
  env_settings = {
    dev  = { retention = 7 }
    prod = { retention = 30 }
  }

  retention_days = lookup(local.env_settings, "staging", { retention = 14 }).retention
  merged_tags    = merge({ Team = "Core" }, { Env = "Prod", Team = "Platform" })
  rendered_script = templatefile("${path.module}/templates/init.sh.tftpl", {
    service_name = "billing"
  })
}
```

> **ON THE EXAM:** `merge` and `lookup` dominate map questions. `templatefile` is the one people reach for `file` instead of.

## 12. `try` and `can`

* `try` evaluates several expressions and returns the first that succeeds without error.

* `can` evaluates one expression and returns `true` or `false`, depending on whether it errored.

* Use `try` to supply a fallback for a value that may be absent or the wrong shape.

* Use `can` inside a `validation` condition, where you need a boolean rather than a value (Module 12).

* Do not wrap large expressions in `try`. It will swallow real errors and hide the cause.

```hcl
variable "raw_port" {
  type    = string
  default = "8080"
}

locals {
  safe_port = try(tonumber(var.raw_port), 80)
  is_valid  = can(tonumber(var.raw_port))
}
```

> **ON THE EXAM:** `try` returns a value, `can` returns a boolean. That is the whole difference, and it decides which one a question wants.

## 13. Working an Example

| Expression | Result | 
| ----- | ----- | 
| `toset(["a", "b", "a"])` | A set of two elements (`"a"`, `"b"`). The duplicate collapses | 
| `length({x = 1, y = 2})` | `2`. `length` counts elements of any collection | 
| `merge({a=1, b=2}, {b=9})` | `a` is `1`, `b` is `9`. The later argument wins | 
| `lookup({a=1}, "z", 0)` | `0`. The key is absent, so the default is returned | 
| `[for s in ["a","b"] : upper(s)]` | A tuple holding `"A"` and `"B"` | 
| `can(tonumber("abc"))` | `false`. The conversion errors, so `can` reports it | 

```shell
terraform console <<'EOF'
toset(["a", "b", "a"])
length({x = 1, y = 2})
merge({a=1, b=2}, {b=9})
lookup({a=1}, "z", 0)
[for s in ["a","b"] : upper(s)]
can(tonumber("abc"))
EOF
```

> **ON THE EXAM:** Every one of these can be checked in `terraform console` in a few seconds. That is the fastest way to make them stick.

## 14. Learning This With `terraform console`

* `terraform console` evaluates expressions interactively against your configuration and state.

* It is the fastest way to settle a question about a function, and it changes nothing.

* It works in an empty directory too, if you only want to try functions on literal values.

* Type an expression, read the result. Ten minutes here beats memorising signatures.

* It also shows you types, so you can see whether something is a list, a set or a tuple.

```shell
terraform console
```

> **ON THE EXAM:** This is the one hands-on habit worth building for Domain 4. The type system stops being abstract once you can inspect it.

## 15. Reading the Scenario

| The Wording Says | It Is Pointing At | 
| ----- | ----- | 
| Adding an item recreated unrelated resources | A list where a set was needed. Positions shifted | 
| The configuration breaks when a key is missing | `lookup` with a default, or `try` | 
| We need to parse a provider identifier | A provider-defined function, if the provider ships one | 
| Variables in the template are not being substituted | `file` was used where `templatefile` was needed | 
| Choose a size based on the environment | A conditional expression. There is no `if` statement | 
| Build a list of names from a list of objects | A splat, or a `for` expression | 

> **ON THE EXAM:** Most function questions describe a task, not a name. Identify the category first, then the function.

## 16. Worked Scenarios

### Worked Scenario 1 of 4

**Scenario:**
A module creates one storage bucket per team, iterating over a variable declared as a list of strings. Teams are listed alphabetically and there are fourteen of them.

A new team named Atlas is added at the front of the list. The plan proposes to destroy and recreate thirteen existing buckets, in addition to creating one.

**What is the cause, and what fixes it?**

* **A.** The provider requires buckets to be created in order. Add `depends_on` between them

* **B.** Instances are tracked by list position. Use a set of strings with `for_each` so they are tracked by value

* **C.** The list must be sorted with the `sort` function before use

* **D.** Bucket names must be globally unique, so Terraform recreates them when any name changes

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Add `depends_on`:** Ordering is not the problem. Terraform is not confused about sequence; it believes thirteen different buckets are now required.

* **B | Track by value, not position (CORRECT):** A list gives positional identity, so inserting at the front shifts every index. A set with `for_each` keys instances by value.

* **C | Sort the list first:** The list was already alphabetical, and Atlas sorts to the front regardless. Sorting cannot rescue an identity scheme based on position.

* **D | Global uniqueness:** True of bucket names and irrelevant here. Only one name was added; the other thirteen are unchanged.

> **THE SIGNAL:** Inserting at the front is the worst case. Appending to the end of a list causes no churn at all, which is why this bug hides for years.

### Worked Scenario 2 of 4

**Scenario:**
A module accepts a map of per-environment settings and reads a key called `backup_retention_days` from it. Three of the four environments define that key. The fourth does not, because backups are handled elsewhere.

The configuration fails for that environment with an error saying the key does not exist.

**What is the cleanest fix?**

* **A.** Use `lookup` with a default value for the missing key

* **B.** Change the variable type to `any`, so the missing key is tolerated

* **C.** Wrap the whole module call in a `try` expression

* **D.** Add the key to every environment with a value of `null`

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | `lookup` with a default (CORRECT):** `lookup` exists for exactly this: read a key, and fall back to a stated default when it is absent. `try` would also work and is less explicit.

* **B | Type `any`:** Relaxes the type constraint, which was never the problem. The key is genuinely missing, and a looser type does not conjure it.

* **C | `try` around the module:** Exactly the misuse HashiCorp warns about. A large `try` swallows every error inside it, so a real failure would vanish silently.

* **D | Add the key as `null`:** Workable and spreads the special case into four files. It also asserts a value exists when the point is that it does not.

> **THE SIGNAL:** `try` and `lookup` would both work. `lookup` states the intent in the expression itself, which is why it is the cleaner answer.

### Worked Scenario 3 of 4

**Scenario:**
A configuration receives a full AWS resource identifier as a string and needs the account number and the region from it. An engineer has written a chain of `split` and `element` calls, with a comment apologising for it.

The team is on Terraform 1.12 and uses a recent version of the AWS provider.

**What should be suggested at review?**

* **A.** Extract the logic into a reusable module so the parsing lives in one place

* **B.** Use the provider-defined function `provider::aws::arn_parse`

* **C.** Define a custom function in a `locals` block and call it where needed

* **D.** Use a data source, since parsing requires querying the provider

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Extract to a module:** Centralises the awkwardness without removing it, and a whole module for a string operation is heavy. Reasonable before 1.8; unnecessary now.

* **B | Use the provider function (CORRECT):** Provider-defined functions arrived in 1.8, and the AWS provider shipped ARN parsing among the first of them.

* **C | Custom function in `locals`:** There is no `function` block in HCL and a local is a value, not a callable. This half of the old rule still holds.

* **D | Use a data source:** Provider functions are pure and offline by design. Parsing a string needs no API call, which is why it is a function and not a data source.

> **THE SIGNAL:** Option C is the answer that used to be closest to right. Providers, not the language, are where Terraform gained extensibility.

### Worked Scenario 4 of 4

**Scenario:**
A module ships a configuration template containing placeholders for a hostname and a port. It reads the template with the `file` function and passes the result to a resource.

The deployed configuration contains the literal placeholder text rather than the values. Nothing errors; the file simply arrives unchanged.

**What is wrong?**

* **A.** `file` reads the file verbatim. `templatefile` is needed to render values into it

* **B.** The template must be renamed with a `.tftpl` extension before `file` will render it

* **C.** The placeholders must be escaped, because `file` strips interpolation syntax

* **D.** The values are not known at plan time, so they render as placeholders

> *PAUSE AND DECIDE*

#### Analysis & Answer

* **A | Use `templatefile` (CORRECT):** `file` returns the contents unchanged. `templatefile` takes a second argument, a map of values, and renders them into the template.

* **B | Rename to `.tftpl`:** That extension is a readable convention that editors recognise. It changes nothing about how a function behaves.

* **C | Escape the placeholders:** Backwards. `file` does not strip anything; it is not looking at the contents at all.

* **D | Unknown at plan time:** Would show as `(known after apply)` in the plan, not as literal placeholder text in a deployed file.

> **THE SIGNAL:** Nothing errors, which is the tell. A wrong function that succeeds is harder to spot than one that fails.

## 17. Module 9 Recap

* **Collections are homogeneous, structural types are not.** That is the line between the families.

* **`list` is ordered with duplicates. `set` is neither.** Positional identity is where resource churn comes from.

* **The conditional expression is the only branching form.** There is no `if` statement.

* **`for` expressions build values. `count` and `for_each` build resources.**

* **`try` returns a value, `can` returns a boolean.** Do not wrap large expressions in `try`.

* **Provider-defined functions exist since 1.8.** You still cannot write one in HCL.

> **ON THE EXAM:** `null` means absent, not empty. Assigning `null` is the same as omitting the argument entirely.
