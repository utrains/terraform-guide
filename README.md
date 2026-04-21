# Terraform Beginners Guide

<img alt="Terraform" src="https://www.datocms-assets.com/2885/1629941242-logo-terraform-main.svg" width="600px">  

<!-- ![tf word cloud](./imgs/01-tf-word-cloud.png)  -->

- ### [00-Terraform-Basics](00-Terraform-Basics) - Terraform Definitions and more
- ### [01-Terraform-Installation](01-Terraform-Installation) - Install Terraform

- ### [02-Terraform-Configuration](01-Terraform-Configuration) - Configure Terraform

- ### [03-Terraform-Terminologies](03-Terraform-Terminologies)

    - **Provider** : Define the providers like AWS, Azure, GCP
    - **Resource** : Infrastructure Resources to be created, ex: VPC, S3, EC2
    - **Data Sources** (optional) : Pull the data from the provider
    - **Variable**: Give user option to enter the value for defined resources
    - **Arguments** : Inputs
    - **Attributes** : Outputs
    - **Meta-Arguments** : Terraform specific Inputs ex: count, for_each,depends_on

- ### [04-Terraform-Top-Level-Blocks](04-Terraform-Top-Level-Blocks) - Terraform Top Level Blocks
    - **Terraform Block** (>0.13 version) or Terraform Settings Block or Terraform Configuration Block 
    - **Provider Block**
    - **Resource Block**
    - **Input Variables Block**
    - **Output Values Block**
    - **Local Values Block**
    - **Data Sources Block**
    - **Modules Block**


- ### [05-Terraform-Commands](05-Terraform-Commands) - Basic Terraform Commands
    - *`terraform init`*
    - *`terraform validate`*
    - *`terraform plan`*
    - *`terraform apply`* or *`terraform apply -auto-approve`*
    - *`terraform destroy`* or *`terraform destroy -auto-approve`*

- ### [06-Terraform-VPC-Demo](06-Terraform-VPC-Demo) - Simple Demo to Create AWS VPC using Terraform

- ### [07-Terraform-Resources](07-Terraform-Resources) - Understanding Resource behavior
    - ***created***
    - ***destroyed*** 
    - ***updated***

- ### [08-Terraform-Resource-Meta-Arguments](08-Terraform-Resource-Meta-Arguments) - Terraform Meta-Arguments
    1. [***`count`***](08-Terraform-Resource-Meta-Arguments/08-01-count/)
    2. [***`for_each`***](08-Terraform-Resource-Meta-Arguments/08-02-for_each/) 
    3. [***`depends_on`***](08-Terraform-Resource-Meta-Arguments/08-03-depends_on/)
    4. [***`provider`***](08-Terraform-Resource-Meta-Arguments/08-04-provider/) 
    5. [***`lifecycle`***](08-Terraform-Resource-Meta-Arguments/08-05-lifecycle/)

- ### [09-Terraform-Variables](09-Terraform-Variables) - Terraform Variables
    1. [**Terraform Variables with `default` Option**](09-Terraform-Variables/)
    2. [**Overriding `default` Variable values with `-var` Option**](09-Terraform-Variables/)
    3. [**Overriding `default` Variable values with `Environment Variables` Options**](09-Terraform-Variables/)
    4. [**Overriding `default` Variable values with `terraform.tfvars` file**](09-Terraform-Variables/09-01-Terraform-Variables-tfvars/)
    5. [**Overriding `default` Variable values with different `.tfvars` using *`-var-file`* Option**](09-Terraform-Variables/09-02-Terraform-Variables-tfvars-var-file/)
    6. [**Terraform Variables type *list***](09-Terraform-Variables/09-03-Terraform-Variables-list/)
    7. [**Terraform Variables type *map***](09-Terraform-Variables/09-04-Terraform-Variables-map/)
    8. [**Custom Validation Rules**](/09-Terraform-Variables/09-05-Custom-Validation-Rules/)
    9. [**Sensitive Variables**](/09-Terraform-Variables/09-06-Sensitive-Variables/)

- ### [10-Terraform-Outputs](10-Terraform-Outputs) - Terraform Output Values

- ### [11-Terraform-Data-Sources](11-Terraform-Data-Sources) - Terraform Data Sources

- ### [12-Terraform-State](12-Terraform-State) - Terraform State

- ### [13-Terraform-Show](13-Terraform-Show) - Terraform Show (need to update)

- ### [14-Terraform-Refresh](14-Terraform-Refresh) - Terraform Refresh Desired and Current state sync

- ### [15-Terraform-State-Commands](15-Terraform-State-Commands) - Inspect, Modify, and Manage the Terraform state

- ### [16-Terraform-Workspaces](16-Terraform-Workspaces) - Manage multiple sets of infrastructure (dev, uat, pre, and prd) with the same Terraform configuration

- ### [17-Terraform-Modules](17-Terraform-Modules) - Reusable terraform codes

- ### [18-Terraform-Import](18-Terraform-Import) - Bring Existing Infrastructure Under IaC

- ### [19-Terraform-Debug](19-Terraform-Debug) - Debugging Terraform

- ### [20-Terraform-Exam-Cheat-Sheet](20-Terraform-Exam-Cheat-Sheet) - Cheat Sheet for Terraform Certification

- ### [99-Terraform-Example-Codes](99-Terraform-Example-Codes) - Sample Terraform codes for more practice

<!--
    - [Simple EC2 Creation](99-Terraform-Example-Codes/01-ec2-creation/)
    - [Simple EC2 Creation Using Data Blocks](99-Terraform-Example-Codes/01.1-ec2-creation-data-blocks/)
    - [S3 Static Website Hosting](99-Terraform-Example-Codes/02-s3-static-website/)
    - [S3 Static Website Hosting multi Env](99-Terraform-Example-Codes/02.1-s3-static-website-env/)

-->



## Project Work and Example Codes

1. [Simple EC2 Creation](99-Terraform-Example-Codes/01-ec2-creation/)
2. [Simple EC2 Creation Using Data Blocks](99-Terraform-Example-Codes/01.1-ec2-creation-data-blocks/)

3. [Static Website Using S3](99-Terraform-Example-Codes/02-s3-static-website)

4. [Static Website Using S3 Multi Env](99-Terraform-Example-Codes/02.1-s3-static-website-env)

5. Create Simple Web Server (TBD)
    - AWS Components
        - EC2
        - Security Group to allow port 22
        - Security Group to allow port 80, 443
    - Use Terraform variables where ever possible.

## Important Links
- Website: https://www.terraform.io
- Forums: [HashiCorp Discuss](https://discuss.hashicorp.com/c/terraform-core)
- Documentation: [https://www.terraform.io/docs/](https://www.terraform.io/docs/)
