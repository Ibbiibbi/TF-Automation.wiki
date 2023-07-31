# Steps to create an AWS S3 bucket

Step 1: Install Terraform
Make sure you have Terraform installed on your system. You can download it from the official website: https://www.terraform.io/downloads.html

Step 2: Create the Terraform Configuration
Create a new directory for your Terraform project and create a file named main.tf inside it (Example main.tf in github repo for this resource)

Step 3: Initialize Terraform
Open a terminal or command prompt, navigate to your project directory, and run the following command to initialize Terraform:

```bash 
terraform init
```

Step 4: Apply the Configuration
Run the following command to apply the Terraform configuration and create the S3 bucket:

```bash
terraform apply
```

Terraform will prompt you to confirm the changes. Type 'yes' and press Enter to proceed.

Step 5: Verify the S3 bucket
After Terraform finishes creating the resources, you can log in to your AWS account and navigate to the S3 service. You should see the bucket you just created.

Step 6: Clean Up (Optional)
If you want to remove the resources created by Terraform, run the following command: 

```bash
terraform destroy
```
Terraform will prompt you to confirm the deletion. Type 'yes' and press Enter to proceed. 
 