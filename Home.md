# Welcome to our MongoDB Set-up Tutorial

By Tom Farrer & John Dunckel 
October 2021

***

We will show you how to get started using MongoDB with a C# console application in Microsoft Visual Studio.  Then we will provide a demonstration for creating CRUD functions in your new application.  This will be for intermediate developers who have some knowledge of C#, but can be new to MongoDB.  We will be looking at MongoDB Atlas, which is a cloud based document database storage solution.  Some advantages of using a could based database are we can can use it for free and we do not need to maintain or have a server.  If this was for a commercial enterprise we would likely want to upgrade our MongoDB accounts, but for what we need it for today, free is great. 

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
[MongoDB Homepage](https://www.mongodb.com/cloud/atlas)

[Tutorial to set up a free MongoDB Atlas account and database](https://www.screencast.com/t/PCm6Ru2gJt3O)

In order to get started using MongoDB, you have to first sign up for a free account.  To navigate to MongoDB, search for "MongoDB Cloud" and the first result should be MongoDB Atlas. When you select this link you will be sent to their home page and you should see an option to "Start Free", from here you will have to fill in your email and choose a password.  They will ask for your name and you will have to agree to their terms and privacy policy before they send you to your new MongoDB account.

Once you have a new account the first thing you need to do is create an organization.  You should see organizations on the left side of the page and once you select it, you will see that you do not belong to any organizations yet.  Go ahead and create an organization by selecting the button on the main screen and it will ask you for a name and cloud service.  Use the name MongoDBAtlasDemo and leave the cloud service option as the default, which is MongoDB Atlas, and click next.  They will then ask you to add additional members to the organization, but for this demo you can ignore that and select "Create Organization".  

Now that you have created an organization the next step is to add a project to it.  A button on the right side of the page should say "New Project", click to achieve.  They will ask for a project name, we went with MongoDBDemo, and they will ask you to add members to the project.  Ignore the members part and choose to create project.

At this point you should have a project in your organization on your new account.  You should see a "Build a Database" button near the middle of the the page, if you do not then select databases from the left side of the screen, it should be located under "Deployment".  They will ask you what type of database that you want and for this tutorial we want to go with the free version.  After that they will ask what type of cluster you want to create, again we want the free version.  Next you are to choose a cloud provider region, the default should be on AWS free North America, but if you are outside this region, you may want to select a different region.  We will not be dealing with additional settings because we want this to be a free demo, so skip that section and you should see a section that wants a name for your new cluster.  You can leave it as "Cluster0", but we renamed it to DemoCluster.

Finally we have created a cluster, but we do need to set-up database access, this is located on the left side of the screen under the "Security" heading.  After you select "Database Access" you will need to press the "Add New Database User" button.  We want to keep the authentication method as password and add a user name and password.  You do not need to worry about anything else on the add new database user section, you can just click on the "Add User" button.  Now that we have a user, we need to select "Network Access", which is located under "Database Access" on the left side of the screen.  When you click on "Network Access" you will be prompted to add an IP address.  After choosing "Add IP Address" you should see a pop-up window that allows you to "Add Current IP Address".  Click confirm and we should be set-up and ready to use MongoDB!

## Set-up Visual Studio
[Tutorial to set up Visual Studio](https://www.screencast.com/t/alV0aAb2)

[Copy the code base and follow along!](https://github.com/dunck2020/The-Training-Module/blob/main/Program.cs)

To start this section you should open Visual Studio and choose to create a new project.  We will be creating a C# Console Application, so you can type Console Application into the "Search for templates" search bar to find the correct template.  We chose to name our new project MongoDemo while keeping all other fields set to their default.


At this point we want to install a couple things using the NuGet Package Manager. At the top of the window you should select "Tools", it is between "Analyze" and "Extensions", and then scroll down to "NuGet Package Manager".  When you hover over it you should see a "Manage NuGet Packages for Solution..." button, which will bring up a new window.  Select browse from the upper left, and type in "MongoDB.driver".  Select the option MongoDB.driver and on the right side you will have to click on the checkbox labeled "Project", then click install.  You will have to agree to a few things, but it should install in no time at all.

Now that you have MongoDB.driver installed you need to put a couple using statements into the project.  In the program.cs file include the "using MongoDB.driver;" and "using MongoDB.BSON;" statements at the beginning of the code.

After that we can delete the initial "Hello World" line and replace it with a couple constants.  These constants are 'const string DATABASE_NAME = "myFirstMongoDatabase";' and "const string CONNECTION_STRING =".  To get your connection string name we have to get back into our MongoDB account.  The default view should be of the cluster that we created, but you may need to go back to "Databases" which is located under "Deployment", and click on the "Connect" button.  We should choose the second option, titled "Connect you application", and select the copy button under "Add your connection string into your application code".  This is what we want to put as our CONNECTION_STRING = line, so the line of code should look like 'const string CONNECTION_STRING = "mongodb+srv://_YourUserName_:_password_@demoCluster.en6pi.mongodb.net/myFirstDatabase?retryWrites=true&w=majority";'.
YourUserName should be your actual username for MongoDB, but you will need to replace password with your actual password. You will also need to replace myFirstDatabase with you cluster name, we suggested the name DemoCluster.  We do need a third constant in our code and that will be 'const string COLLECTION_NAME = "people"'.

These are the constants in our main method thus far...

_**_const string DATABASE_NAME = "myFirstMongoDatabase";_**_

_**_const string CONNECTION_STRING = "mongodb+srv://_YourUserName_:_password_@demoCluster.en6pi.mongodb.net/DemoCluster?retryWrites=true&w=majority";_**_

_**_const string COLLECTION_NAME = "people"_**_


## Connecting and Using Our Application

Now we need to create a class called "MongoConnect".  Within this class we can take advantage of a private interface called IMongoDatabase and name it db.  Then we need a constructor which we need to pass a string called databaseName and a string called connectionString.  This is what it should look like...

___**public class MongoConnect()**___

___**private IMongoDatabase db;**___

___**public MongoConnect(string databaseName, string connectionString){}**___

Now we need to use MongoClient named dbClient to create a new MongoClient in our constructor


and for our interface we will need to set db = dbClient.getDatabase(databaseName).  Our constructor should look like...



_**public MongoConnect(string databaseName, string connectionString)**_

_**{**_

_**MongoClient dbClient = new MongoClient(connectionString)**_

_**db = dbClient.getDatabase(databaseName)**_

_**}**_

Finally we need to connect our code and create our database.  Back to where we first created our constants we need to use our MongoConnect constructor.  If we call MongoConnect DemoMongoDB we can set it to a new MongoConnect giving it the parameters DATABASE_NAME and CONNECTION_STRING.  That should be right under the constants and look like...

_**MongoConnect DemoMongoDB = new MongoConnect(DATABASE_NAME, CONNECTION_STRING)**_

## Adding a Person to Your Database

We will do this by first adding a simple public class underneath our latest class named Person. Give it a public string for FirstName and a public string for LastName.  Then we can go back to the main method and add them with

_** Person person = new Person(FirstName= "Jenny", LastName="Banana");**_

In order to write them to the database we need to create a new void method under our MongoConnect constuctor, named CreateRecord.  We need to pass a parameter for the string collectionName and an object that we will name record.  Inside the method we will have to set a variable called collection to db.getcollection<BsonDocument>(collectionName) and another variable named bsonDoc set to record.ToBsonDocument().  It seems like a good idea to put in a console.writeline here, we just said "inserting document", that way we can see something when we run the program.  Then we need to add it to our collection with collection.insertOne(BsonDoc).  This is what you should have...

_**public void CreateRecord(string collectionName, object record)**_

_**{**_

_**var collection = db.getCollection<BsonDocument>(collectionName);**_

_**var bsonDoc = record.BsonDocument;**_

_**console.writeline("Inserting Document");**_

_**collection.insertOne(BsonDoc);**_

_**console.writeline("Document Inserted");**_

_**}**_

All that is left is to add some code to our main method so that we will create records.  To do this we need to go back to our main method and add

_**demoMongoDb.CreateRecord(COLLECTION_NAME, person);**_

When you run the code it may not look like much but if you refresh your MongoDB, you should have a person named Jenny Banana in your database. 


[Bonus CRUD Functions](https://www.screencast.com/t/UywSrSQd)

## Join us for a live [Kahoot!](https://kahoot.it/) game

### Questions or comments?  

Send me an email at farrert@mail.nmc.edu