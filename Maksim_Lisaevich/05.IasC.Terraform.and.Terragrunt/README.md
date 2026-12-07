# 05. IasC. Terraform and Terragrunt Homework  
## Homework Assignment 1: First configuration and state  
> 3. Run tofu init, tofu fmt, tofu validate, tofu plan and tofu apply. Explain in your README what each command did.

_tofu init_:

- initializes a working directory containing Terraform configuration files
- initializes backend
- installs child modules
- installs plugins (providers)

_tofu fmt_ rewrites configuration files to a canonical format and style

_tofu validate_ validates the configuration files in a directory

_tofu plan_ creates an execution plan, which lets you preview the changes that OpenTofu plans to make

_tofu apply_ executes the actions proposed in a plan

> 4. Run tofu apply a second time without changing the code, and show that the result is 0 added, 0 changed, 0 destroyed — explain what idempotency means here.

It means tofu will not do anything with infrastructure if nothing had been changed in configuration.

> 5. Inspect the state: tofu state list and tofu state show <resource>. Find the generated value inside terraform.tfstate and explain why state must be protected and must not be committed to git.

State must be protected because it may contain sensible information related to infrustructure and this information may be exposed via git.
