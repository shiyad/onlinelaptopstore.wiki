# Project Description: Online Laptop Store
## Overview
The Online Laptop Store is a comprehensive web application designed to allow users to search, view, and purchase laptops. The platform is built using a modern technology stack that includes SQL 2016, ASP.NET Core 3 API, Angular 9, AutoMapper, and Dto. It leverages Elasticsearch and Kibana for efficient and scalable search capabilities and data visualization. The application supports server-side pagination and allows users to export search results to PDF and Excel using Crystal Reports or Telerik Reports.

## Features
* User Search Functionality
* Users can search for laptops using the following criteria:

* Name: Search laptops by their name.
* Color: Filter laptops based on color.
* Create Date: Specify a date range (from – to) to find laptops created within that period.
* Price Range: Define a price range (from – to) to filter laptops within a specific budget.
* Data Management

**The application utilizes a robust data management system with the following components:**

Product Table: The primary table storing laptop details, with the following fields:
Id
Name
Color
Description
Price
Model Number
Create Date
Video
Company Name
Category
Product Images: Each product has up to four associated images.

## Database

Seeding Data: The application includes seed data with a minimum of 10,000 records to ensure a comprehensive dataset for search and analysis.
Database: SQL 2016 is used for data storage, with a code-first approach for database schema management.
Search and Reporting

Elasticsearch: Implemented for high-performance full-text search and analytics.
Kibana: Integrated for data visualization and analytics dashboard.
Server-side Pagination: Ensures efficient data handling and reduces load times by processing pagination on the server side rather than the client side.

Export Functionality: Users can export search results to PDF and Excel formats using either Crystal Reports or Telerik Reports, providing flexibility and convenience.

## Technology Stack

Backend: ASP.NET Core 3 API
Frontend: Angular 9
Database: SQL 2016
Mapping: AutoMapper
Data Transfer Objects (Dto): Used for efficient data handling and transfer.
Search: Elasticsearch
Visualization: Kibana
Reporting: Crystal Reports or Telerik Reports

## Project Setup

The project code and database scripts are available on GitHub:

Project Code: [Online Laptop Store GitHub Repository](https://github.com/shiyad/onlinelaptopstore.git)
Database and Seed Data: [SQL Script for Database and Seeds](https://github.com/shiyad/onlinelaptopstore/blob/master/OnlineLaptopStoreSQLScript.sql)
Getting Started

## Clone the Repository:

`git clone https://github.com/shiyad/onlinelaptopstore.git`

Setup Database:

Run the SQL script from the provided repository to set up the database and seed data.

* Configure Elasticsearch and Kibana:
* Ensure Elasticsearch and Kibana are installed and running.
* Configure the application to connect to your Elasticsearch instance.
* Set up Kibana for data visualization and ensure it is connected to the Elasticsearch instance.
* Run the Backend:
* Navigate to the API project directory and build the project.
* Run the ASP.NET Core API.
* Run the Frontend:
* Navigate to the Angular project directory.
* Install dependencies using npm install.
* Run the Angular application using ng serve.

## Conclusion

The Online Laptop Store is a fully-featured, scalable, and efficient platform designed to meet the needs of users looking to search and purchase laptops. With advanced search capabilities, server-side pagination, and comprehensive export options, it provides a seamless and user-friendly experience. The use of modern technologies and best practices, including Elasticsearch and Kibana for enhanced search and visualization, ensures a robust and maintainable codebase.