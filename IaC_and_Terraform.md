# IaC: Infrastructure as Code
1. manage infrastructure with configuration files
2. build, change, and manage your infrastructure in a safe, consistent, and repeatable way by defining resource configurations that you can version, reuse, and share.

# Terraform
1. It is one of IaC tools
2. It is developed by HashiCorp
3. define resources and infrastructure in human-readable, declarative configuration files, and manages your infrastructure's lifecycle. 
4. TCL (terraform configuration language) is declarative and defines the desired end-state of our infrastructure
5. Terraform then can compute dependencies automatically and create, destroy them in correct order


## Advantages:
- can manage infrastructure on multiple cloud platforms.
- human-readable configuration language helps you write infrastructure code quickly
- Terraform's state allows you to track resource changes throughout your deployments.
- commit your configurations to version control to safely collaborate on infrastructure.

## What are Providers in Terraform?
- Terraform plugins called providers let Terraform interact with cloud platforms and other services via their application programming interfaces (APIs). 

- there are over 1,000 providers to manage resources on Amazon Web Services (AWS), Azure, Google Cloud Platform (GCP), Kubernetes, Helm, GitHub, etc.

- We can find providers at [Terraform Registry](https://registry.terraform.io/browse/providers)

- We can also write our own providers

- providers define individual units of infrastructure. 

- we can compose them in modules and resuse them


## Deployment with infrastructure
- Scope - Identify the infrastructure for your project.
- Author - Write the configuration for your infrastructure.
- Initialize - Install the plugins Terraform needs to manage the infrastructure.
- Plan - Preview the changes Terraform will make to match your configuration.
- Apply - Make the planned changes.

## State and Tracking
Terraform keeps track of your real infrastructure in a state file, which acts as a source of truth for your environment
