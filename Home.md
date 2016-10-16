# Restaurant management system

***

## Project Idea
The project idea is to develop Restaurant management system for managing restaurant's processes.
This system is very helpfull for cashers and managers in restaurant.

## Frameworks/Tools to be used:
* MS Visual Studio 2015
* .NET framework 4.5.2
* MS SQL Server 2014 Express
* MS SQL Management Studio 2014
* ADO.NET

## Business requirements:
* Taking client's order;
* Managing menu (inserting new items, deleting old ones, updating prices);
* Managing sales reports;

## Application features:
* Get menu groups item;
* Select ordered items;
* Select waiter for order;
* View free/busy/reserved tables;
* Making discount;
* View menu information(changing it);
* View sale's report;
* Open report in Excel;

## Class diagram:
![](https://github.com/Andrii96/RestaurantManagementSystem/blob/master/EntitiesCD.png)
![](https://github.com/Andrii96/RestaurantManagementSystem/blob/master/repositoriesCD.png)

## DataBase Visual Model:
![](https://github.com/Andrii96/RestaurantManagementSystem/blob/master/DBVisualModel.png)

## Instructions:
To deploy the project on your PC do next steps:
* Clone repository to your PC;
* Create DB with name "Restaurant" in SQL Management Studio;
* Open solution in MS Visual Studio and find "Scripts" folder in solution explorer;
* Execute "create.sql" script in SQL Management Studio;
* Execute "procs.sql" script in SQL Management Studio;
* Execute "insert.sql" script in SQL Management Studio;
* Find "App.config" file in "RestaurantManagementClientApp" and type your connection string;

**Login and password you can find in "Login&Password.txt" file.

