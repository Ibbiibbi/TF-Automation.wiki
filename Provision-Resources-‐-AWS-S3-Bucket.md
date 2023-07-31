# Create an AWS S3 Bucket
This simple project is for using Terraform to create an [AWS S3 Bucket](https://github.com/Ibbiibbi/TF-Automation/wiki/Glossary#aws-s3-bucket). 

## Step 1: Install Terraform
Make sure you have Terraform installed on your system. You can download it from the official website: https://www.terraform.io/downloads.html

## Step 2: Create the Terraform Configuration
Create a new directory for your Terraform project and create a file named main.tf inside it (Example main.tf in github repo for this resource)

## Step 3: Initialize Terraform
Open a terminal or command prompt, navigate to your project directory, and run the following command to initialize Terraform:

```bash 
terraform init
```

## Step 4: Apply the Configuration
Run the following command to apply the Terraform configuration and create the S3 bucket:

```bash
terraform apply
```

Terraform will prompt you to confirm the changes. Type 'yes' and press Enter to proceed.

## Step 5: Verify the S3 bucket
After Terraform finishes creating the resources, you can log in to your AWS account and navigate to the S3 service. You should see the bucket you just created.

## Step 6: Clean Up (Optional)
If you want to remove the resources created by Terraform, run the following command: 

```bash
terraform destroy
```
Terraform will prompt you to confirm the deletion. Type 'yes' and press Enter to proceed. 

# Bash shell automation script example 
An automation script using bash shell scripting to automate the process of initializing Terraform, applying the configuration, and destroying the resources. Using main.tf from the AWS S3 bucket example.

Save the script (terraform_automation.sh) and give it executable permissions: 

```bash
chmod +x terraform_automation.sh
```

Now, you can run this script with the appropriate arguments to execute Terraform commands: 

Usage: 
```bash
./terraform_automation.sh init # Initialize Terraform
./terraform_automation.sh apply # Apply the Terraform configuration
./terraform_automation.sh destroy # Destroy the Terraform resources
```

By using this automation script, you can avoid manual interaction with Terraform commands, making it easier to manage and maintain your Terraform projects. It allows you to execute repetitive tasks consistently and reduces the chances of human errors during the deployment and teardown of resources.

 