
# Overview – Employee Reimbursement Service Project Requirements 

* This project is an expense reimbursement system, designed to allow each associate to demonstrate their understanding of the fundamentals of software development. 
* Employee expense reimbursement software allows you to input expenses for approval through one application. 
* You are building an API (Application Programming Interface) for employees to submit reimbursement requests and managers to approve or deny the submitted requests. 
* Your presentation on **December 9th** will involve you demonstrating how to query your API using HTTP queries through either Swagger or Postman.
* The entire project is mapped over 3 weeks. DUE December 9th, 2022.

***

# Project Set-Up
### Ensure that these steps are completed before any feature development takes place.
1. Set up a GitHub Repository for the project. 
  * Use the naming convention **_FnameLnameRevatureProject1_**
2. Understand the use-cases (below) of the ERS system.
  * Functionality requirements.
![Screenshot_20221121_045521](https://user-images.githubusercontent.com/59934835/203179683-36d3fd82-ce14-4050-8266-e32f61c5c7d4.png)
3. Create a User Interaction Diagram, Architecture Diagram, and ERD Diagram.

***

# Checklist for Feature Development: 
### Developing features should follow a generalized process: 
1. Understand what this feature is meant to do.
2. Outline a plan to implement this feature's functionality.
3. Start by writing a test method for the method. 
4. Complete the development of this feature.
5. Verify that the test passes.
6. Validate the required functionality works.
7. Commit and push the code to a GitHub repository.

***

# The Project Presentation: 
* You should cover the technologies utilized, architecture diagram, ERD diagram, list of features Implemented, outstanding defects/issues, challenges faced, and give a thorough project demo. 
* The Demo will be a maximum of 5 minutes.
* Ensure that you are dressed in business professional attire and can articulate how you built the application you are presenting. 
* You will need to show that HTTP requests can reach the API and the appropriate functionality and endpoints exist through postman or swagger. 

***

# Functional Requirements
## The main goal is to build the application into a working API that satisfies all the core functionality required. 
## Core Minimum Viable Product (MVP) User Stories
* As an Employee or Manager, I can register with a unique email and password combination.
  * You must ensure the email is not already registered.
* As an Employee or Manager, I can log into the application with a unique email and password combination.
  * New Accounts default to an employee role.
  * Registration requires at least an email and password.
  * https://drive.google.com/drive/folders/1xcT_tf9ZunLrJ8jGtwemT5JhRZlpbo56?usp=sharing
* As an employee, I can submit a new reimbursement ticket with a type (travel, food, car rental, etc), a dollar amount, a description, and a default status of "Pending"
  * https://drive.google.com/drive/folders/1nYBaFxs5tkwMHO0lvW7pceTuw0wfBgqH?usp=sharing
* As a manager, I can "approve" or "reject" tickets submitted by employees  
  * Tickets cannot change status after processing
* As a manager, I can access a queue of pending tickets that only managers can see.
  * Tickets should be removed from the queue once approved/denied by a manager.
* As an Employee, I can view all my own previous reimbursement ticket submissions.
  * Employees should be able to filter the list by status (pending, approved, or denied).
  * The ticket list must display the reimburseent details.
* As an employee, I can edit my user account information.

# Testing & Logging
* You must create at least 10 passing unit tests.
* You must implement logging through a manually implemented logging class.

# OPTIONAL Stretch Goals for extra credit on the next weekly Quiz
* Implement a "Front-End" Console application to make the queries in an appropriate order.
* Display information to the console derived from the return of the query to the API.
* Make the FE interactive so that the user can input the data (registration, user login, manager login, choose a request to reject/approve).
* Change Roles Feature 
  * Managers can change other users’ roles.
  * Employee to Manager or back to Employee. 
* Upload Receipts Feature 
  * Employees can add profile images or receipts to their reimbursement requests.
  * Upload and store images (in SQL or blob storage).