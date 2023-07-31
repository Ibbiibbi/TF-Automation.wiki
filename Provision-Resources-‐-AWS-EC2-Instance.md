# Provision Resources Section, AWS EC2 Instance

As mentioned in the comments on those commits: The code sets up a simple Terraform configuration for provisioning an [AWS EC2 Instance](https://github.com/Ibbiibbi/TF-Automation/wiki/Glossary#aws-ec2-instance). It uses the AWS provider and creates an instance of type "t2.micro" in the "us-west-2" region.

To use this code, follow these steps:

Step 1. Create a new repository on GitHub and clone it to your local machine.
Step 2. Create the three files mentioned above: main.tf, variables.tf, and terraform.tfvars, and copy the respective code into them.
Step 3. Replace <your_aws_access_key> and <your_aws_secret_key> in terraform.tfvars with your own AWS access key and secret key.
Step 4. Initialize Terraform by running the following command in your project directory: 
```bash
terraform init.
```
Step 5. Apply the Terraform configuration by running: 
```bash
terraform apply.
```
Make sure you have Terraform installed on your machine before running the commands. This code will provision an EC2 instance using the specified AWS credentials. Feel free to modify and enhance it based on your requirements.