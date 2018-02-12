This is a simple proof of concept to display an Azure App Service website communicating with an API project, which communicates to an Azure SQL back-end. The app is a To-Do application based on Microsoft's To-Do List app, but adapted for Azure deploy and to Visual Studio 2017 Preview. 

The project's technology stack is C#, Angular JS, and SQL. 

The tutorial will be broken up into the following sections: 
* **Local Setup:** Locally connect a front-end website to an API, and connect the API to a SQL Server
* **Swagger:** Learn how to use Swagger for API management
* **Dapper:** Learn how to use Dapper to access to database
* **Azure Deployment (manual):** Deploy the front-end, API, and SQL database to Azure manually
* **VSTS Continuous Integration:** Setup a CI Process in VSTS
* **VSTS Continuous Deployment:** Setup a CD Process in VSTS


Prerequisites:
* Visual Studio
* SQL Server
* SQL Server Management Studio
* Basic understanding of coding & installation (I will not be explaining how the code works or teaching how to code, I will explain how to connect the pieces and get it deployed). 