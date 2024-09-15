Welcome to the my-devops-repo wiki!

Step to create a Three-Tier-Architecture :

We should know what are the components of a Three-Tier-Architecture and why do we need them:

VPC, Subnets, and Security Groups: Provide a secure and isolated environment for your resources.
EC2 Instances: Run the application components.
Load Balancer: Improves scalability and availability.
Database and Storage: Manage data and persistent storage for the application.

Software Requirements:
AWS Account, 
VS Code(or any editor of our choice), 
Hashicorp Terraform Extension,
![image](https://github.com/user-attachments/assets/8eb93637-04db-4155-a6ca-4f29c18519b2)

Create AWS IAM user for Access Key and Secrete Access Key

Steps:
Create a folder in VS code and create 3 files in that folder named: main.tf, var.tf, output.tf
Go to: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
Look for templates of above mentioned components, modify the templates as per your requirements.
