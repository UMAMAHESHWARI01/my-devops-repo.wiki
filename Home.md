Welcome to the my-devops-repo wiki!

Step to create a Three-Tier-Architecture :

At First, We should know what are the components of a Three-Tier-Architecture and why do we need them:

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
Look for templates of above mentioned components, modify the templates as per your project requirements.

After modifying the code, Run aws configure cmd to configure your aws account 

You need to enter following details after running the command
![image](https://github.com/user-attachments/assets/36c59329-de6f-47ef-8fda-8ac36c644970)

Please ensure you have an AMI created manually in AWS management console as it is needed to run the project. 

Now, run terraform init
         terraform plan
         terraform apply

After successful implementation you can see the results like this:

![Instances](https://github.com/user-attachments/assets/caf687e9-61c3-4d41-8b2d-24349be12876)
![Securitygroups](https://github.com/user-attachments/assets/41ccf907-b2ba-4b5f-b6eb-20d002d5cb5f)
![AWS3TierSubnets](https://github.com/user-attachments/assets/ac68b30d-f674-444f-a6bf-a94d2763cb78)

Run terraform destroy to delete/destroy the architecture:

after destroying:

![afterterraformdestroy](https://github.com/user-attachments/assets/85f6a13c-e653-4259-b48c-87096614b226)




