# Welcome to our MongoDB Set-up Tutorial

### By Tom Farrer & John Dunckel 
October 2021

***

We will show you how to get started using MongoDB with a C# console application in Microsoft Visual Studio.  Then we will provide a demonstration for creating CRUD functions in your new application.  This will be for intermediate developers who have some knowledge of C#, but can be new to MongoDB.
Click here for a Video Walk-through


## Table of Contents
Learning Objectives 

Document Databases & Relational Databases

Get Started With MongoDB

## Learning Objectives

1. The difference between a document database and a relational database and when is a good time to use a document database and advantages.  
2. The process to set up a free account with MongoDB.  
3. Create a cloud-based document database in MongoDB.  
4. Create a console application in the Visual studio.  
5. Access the MongoDB database from C# and perform CRUD functions on the database.

## Document Databases & Relational Databases

Before we begin the demonstration we thought that it would be important for you to know the difference between a document database and a relational database, and when to use them.

### Relational Databases
A relational database usually stores data in different tables and allows for a single object to be spread out between multiple tables.
This is used when you want to store structured data. The goal of most relational databases is to break your tables down to the smallest sensible tables.

### Document Databases
A document database usually has one object contained in one table and the database can hold many different kinds of objects.
This is often used when you do not want to worry about a schema or how all of the table relate to each other.  It can also be much more intuitive for developers due to the single table instead of needing to understand how the database is put together.

## Get Started With MongoDB
In order to get started using MongoDB, you have to first sign up for a free account.  To navigate to MongoDB, search for "MongoDB Cloud" and the first result should be MongoDB Atlas. When you select this link you will be sent to their home page and you should see an option to "Start Free", from here you will have to fill in your email and choose a password.  They will ask for your name and you will have to agree to their terms and privacy policy before they send you to your new MongoDB account.

Once you have a new account the first thing you need to do is create an organization.  You should see organizations on the left side of the page and once you select it, you will see that you do not belong to any organizations yet.  Go ahead and create an organization by selecting the button on the main screen and it will ask you for a name and cloud service.  Use the name MongoDBAtlasDemo and leave the cloud service option as the default, which is MongoDB Atlas, and click next.  They will then ask you to add additional members to the organization, but for this demo you can ignore that and select "Create Organization".  

Now that you have created an organization the next step is to add a project to it.  A button on the right side of the page should say "New Project", click to achieve.  They will ask for a project name, we went with MongoDBDemo, and they will ask you to add members to the project.  Ignore the members part and choose to create project.

At this point you should have a project in your organization on your new account.  You should see a "Build a Database" button near the middle of the the page, if you do not then select databases from the left side of the screen, it should be located under "Deployment".  They will ask you what type of database that you want and for this tutorial we want to go with the free version.  After that they will ask what type of cluster you want to create, again we want the free version.  Next you are to choose a cloud provider region, the default should be on AWS free North America, but if you are outside this region, you may want to select a different region.  We will not be dealing with additional settings because we want this to be a free demo, so skip that section and you should see a section that wants a name for your new cluster.  You can leave it as "Cluster0", but we renamed it to DemoCluster.

Finally we have created a cluster, but we do need to set-up database access, this is located on the left side of the screen under the "Security" heading.  After you select "Database Access" you will need to press the "Add New Database User" button.  We want to keep the authentication method as password and add a user name and password.  You do not need to worry about anything else on the add new database user section, you can just click on the "Add User" button.  Now that we have a user, we need to select "Network Access", which is located under "Database Access" on the left side of the screen.  When you click on "Network Access" you will be prompted to add an IP address.  After choosing "Add IP Address" you should see a pop-up window that allows you to "Add Current IP Address".  Click confirm and we should be set-up and ready to use MongoDB!


![MongoDB Home page](https://www.mongodb.com/)
[Tutorial to set up a free MongoDB Atlas account and database](https://www.screencast.com/t/PCm6Ru2gJt3O)
