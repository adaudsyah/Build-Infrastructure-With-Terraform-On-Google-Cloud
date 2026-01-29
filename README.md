# Build Infrastructure with Terraform on Google Cloud  
  
## Overview:  
Using Terraform and acting as a cloud engineer, stand up and track Google Cloud infrastructure quickly and cleanly using Infrastructure as Code (IaC):  
* Create, deploy, and manage infrastructure as code, with a repeatable change history.  
* Import mismanaged VM instances into Terraform state/config and fix the configuration.  
* Provision multiple VM instances.  
* Create a VPC network with two subnetworks.  
* Add a firewall rule to allow connectivity between the VM instances.  
* Create a Cloud Storage bucket to host a remote backend for Terraform state.  
  
## Task:  
 1. Initialize Terraform and configure the remote backend in Google Cloud Storage.  
 2. Import existing/mismanaged resources into state where applicable.  
 3. Define infrastructure, VPC, subnets, firewall rules, VMs, using '*.tf' Terraform files.  
 4. Plan and apply changes, iterate until infrastructure matches desired state.  
  
## Notes:  
* Keep Terraform state remote in Google Cloud Storage to support collaboration and safer state management. Follow 12 Factor App best practice regarding storing config settings.  
* Use imports for resources that already exist so Terraform can track them going forward.