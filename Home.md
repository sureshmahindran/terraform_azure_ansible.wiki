Welcome to the terraform_azure_ansible wiki!

### Description: 
      This code is to deploy three virtual machine to setup RabbitMQ cluster with Ansible Playbook.

### Brief:

* 1 Virtual Network and 3 subnets
* 3 virtual machines with Centos 7.5 latest

Refer file **variables.tfvars** for variable decalaration

### Commands to Run:

Run the login command for azure
`#az login`

Clone to local directory 
`#git clone https://github.com/sureshmahindran/terraform_azure_ansible`



#terraform initialization

`#terraform init`

`#terraform plan`

`#terraform apply -var-file=variables.tfvars --auto-approve`


