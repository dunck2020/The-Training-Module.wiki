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
In order to get started using MongoDB, you have to first sign up for a free account.  For this demonstration we will be using the default option of MongoDB Atlas, so you just have to fill in your email, name, and password, then click on the checkbox to confirm that 
![MongoDB Home page](https://www.mongodb.com/)
[Tutorial to set up a free MongoDB Atlas account and database](https://www.screencast.com/t/PCm6Ru2gJt3O)
