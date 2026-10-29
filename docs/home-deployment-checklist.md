Home Deployment Checklist
Before Deployment
Install Terraform
Install Azure CLI
Install Git
Clone the GitHub repository
Confirm the correct Azure subscription
Create terraform.tfvars from terraform.tfvars.example
Verify that terraform.tfvars is ignored by Git
Validate
Run terraform init
Run terraform fmt
Run terraform validate
Run terraform plan
Review every resource in the plan
Confirm no unexpected resources will be destroyed
Deploy
Run terraform apply
Verify the resource group in Azure
Verify the Storage Account
Verify that the secure-data container is private
After Deployment
Confirm terraform.tfstate is not tracked by Git
Save sanitized deployment evidence
Update the README
Destroy unused lab resources to control cost
