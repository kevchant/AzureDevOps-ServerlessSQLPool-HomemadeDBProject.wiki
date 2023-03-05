Most optimal way to use this repository is to clone(copy) it to your local computer.

Afterwards, you can than work with the files in the IDE of your choice. For example, Azure Data Studio as below:
![Working with Synapse Serverless projects](https://user-images.githubusercontent.com/25753357/222978578-a0e04579-c4c2-497f-9a24-c7ff8fd09b98.jpg)

You can then synchronize your local copy of this repository to one in the Azure Repos service in Azure DevOps for use.

From there you can create a new pipeline by using the existing YAML file called [AzureDevOps-serverless-sql-pool.yml](https://github.com/kevchant/AzureDevOps-ServerlessSQLPool-HomemadeDBProject/blob/main/AzureDevOpsTemplates/AzureDevOps-serverless-sql-pool.yml). I go into more detail about how to do this in a blog post called [Connect a Database Project in Azure Repos to Azure Pipelines](https://www.kevinrchant.com/2022/03/28/connect-a-database-project-in-azure-repos-to-azure-pipelines/). 

Once done you can customize the YAML file used for the pipeline to suit your needs.