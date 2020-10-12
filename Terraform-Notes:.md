## Terraform CLI Commands:

### `terraform init`

> ### Usage: terraform init [options] [DIR]

* Initialize a new or existing Terraform working directory by creating initial files, loading any remote state, downloading modules, etc. 
* This is the first command that should be run for any new or existing Terraform configuration per machine. 
* This sets up all the local data necessary to run Terraform that is typically not committed to version control. 
* This command is always safe to run multiple times. 

### Init Terraform and Don’t Ask Any Input

> `$ terraform init -input=false`

### Change Backend Configuration During the Init
> `$ terraform init -backend-config=cfg/s3.dev.tf -reconfigure`
* reconfigure is used in order to tell Terraform to not copy the existing state to the new remote state location.


### `terraform get -update=true`

* When you use modules, the first thing you’ll have to do is to do a  terraform get . 
* This pulls modules into the .terraform directory. 
* Once you do that, unless you do another terraform get -update=true, you’ve essentially vendored those modules.


### `terraform plan` 
> Usage: terraform plan [options] [DIR]
 Generates an execution plan for Terraform.

  This execution plan can be reviewed prior to running apply to get a
  sense for what Terraform will do. Optionally, the plan can be saved to
  a Terraform plan file, and apply can take this plan file to execute
  this plan exactly.

### `terraform apply`

> Usage: terraform apply [options] [DIR-OR-PLAN]

  Builds or changes infrastructure according to Terraform configuration
  files in DIR.

  By default, apply scans the current directory for the configuration
  and applies the changes appropriately. However, a path to another
  configuration or an execution plan can be provided. Execution plans can be
  used to only execute a pre-determined set of actions.

Apply and Auto Approve
`terraform apply -auto-approve`

Apply and Define New Variables Value

`terraform apply -auto-approve -var tags-repository_url=${GIT_URL}`

### `terraform apply -var-file=foo`

-var-file=foo - Set variables in the Terraform configuration from a variable file. If a terraform.tfvars or any .auto.tfvars files are present in the current directory, they will be automatically loaded. terraform.tfvars is loaded first and the .auto.tfvars files after in alphabetical order. Any files specified by -var-file override any values set automatically from files in the working directory. This flag can be used multiple times.

Apply Only One Module

`terraform apply -target=module.s3`


### `terraform destroy`
> Usage: terraform destroy [options] [DIR]

  Destroy Terraform-managed infrastructure.

-target option allows to destroy only one resource, for example, an S3 bucket :
 terraform destroy -target aws_s3_bucket.my_bucket

### `terraform taint`
> Usage: terraform taint [options] <address>

  Manually mark a resource as tainted, forcing a destroy and recreate
  on the next plan/apply.



### `terraform console`

`Usage: terraform console [options] [DIR]`

  Starts an interactive console for experimenting with Terraform
  interpolations.

  This will open an interactive console that you can use to type
  interpolations into and inspect their values. This command loads the
  current state. This lets you explore and test interpolations before
  using them in future configurations.


### `terraform graph --help`
> Usage: terraform graph [options] [DIR]

`terraform graph | dot –Tpng > graph.png`

  Outputs the visual execution graph of Terraform resources according to
  configuration files in DIR (or the current directory if omitted).

  The graph is outputted in DOT format. The typical program that can
  read this format is GraphViz, but many web services are also available
  to read this format.


### `terraform validate`
> Usage: terraform validate [options] [dir]

  Validate the configuration files in a directory, referring only to the
  configuration and not accessing any remote services such as remote state,
  provider APIs, etc.


### `terraform providers`

> Usage: terraform providers [dir]

  Prints out a tree of modules in the referenced configuration annotated with
  their provider requirements.

  This provides an overview of all of the provider requirements across all
  referenced modules, as an aid to understanding why particular provider
  plugins are needed and why particular versions are selected.


