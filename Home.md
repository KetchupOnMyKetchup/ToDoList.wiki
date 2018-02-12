This is a simple proof of concept to display an Azure App Service website communicating with an API project, which communicates to an Azure SQL back-end. The app is a To-Do application based on Microsoft's To-Do List app, but adapted for Azure deploy and to Visual Studio 2017 Preview. 

The project's technology stack is C#, Angular JS, and SQL. 

The tutorial will be broken up into the following sections: 
* **01 Local Setup:** Locally connect a front-end website to an API, and connect the API to a SQL Server
* **02 Swagger:** Learn how to use Swagger for API management
* **03 Dapper:** Learn how to use Dapper to access to database
* **04 Azure Deployment (manual):** Deploy the front-end, API, and SQL database to Azure manually
* **05 VSTS Continuous Integration:** Setup a CI Process in VSTS
* **06 VSTS Continuous Deployment:** Setup a CD Process in VSTS


**Prerequisites for parts 01-03:**
* Visual Studio
* SQL Server
* SQL Server Management Studio
* Basic understanding of coding & installation (I will not be explaining how the code works or teaching how to code, I will explain how to connect the pieces and get it deployed).

**Prerequisites for parts 04-06:**
* VSTS Account (free)
* Azure Subscription (free 1 month trial available or free with MSDN subscription)
* Basic understanding of DevOps and the Build & Release processes (I will explaining why to do DevOps or what it is, I will explain how to implement it).

**Timing Estimates to complete full tutorial:**
* Senior dev with Azure and VSTS experience: 1 hour
* Senior dev with no Azure and VSTS experience: 2 - 4 hours
* Junior dev: 4 - 8 hours

**Azure Credit Costs for parts 04-06 (total is  per month):**
* Each Basic DB costs  per month
* Basic App Services cost  (free)
* VSTS account costs  for up to 5 Basic users (free) 