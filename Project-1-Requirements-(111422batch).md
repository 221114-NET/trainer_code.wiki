
# Overview – ERS Project Requirements 

* This project is an expense reimbursement system, designed to allow each associate to demonstrate their understanding of the fundamentals of software development. 
* Employee expense reimbursement software allows you to input expenses for approval through one application. 
* You are building an API (Application Programming Interface) for employees to submit reimbursement requests and managers to approve or deny the submitted requests. 
* Your presentation on **December 9th** will involve you demonstrating how to query your API using HTTP queries through either Swagger or Postman.
* The entire project is mapped over 3 weeks. DUE December 9th, 2022.

***

# Project Set-Up
### Ensure that these steps are completed before any feature development takes place.
1. Set up a GitHub Repository for the project 
    Use the naming convention **_FnameLnameRevatureProject1_**
2. Understand the use-cases (below) of the ERS system.
    It is imperative that a developer begins with a plan for the user experience and an outline of the functionality requirements.
https://user-images.githubusercontent.com/59934835/203174470-3f9d8953-a8cc-46d2-8e55-913c4a698ae3.png

***

# Checklist for Feature Development: 
### Developing features should follow a generalized process: 
* Understand what this feature is meant to do.
* Outline a plan to implement this feature's functionality.
* Start by writing a test method for the method. 
* Complete the development of this feature.
* Verify that the test passes.
* Validate the required functionality works.
* Commit and push the code to a GitHub repository.

***

# The Project Presentation: 
* You should cover the technologies utilized, architecture diagram, ERD diagram, list of features Implemented, outstanding defects/issues, challenges faced, and give a thorough project demo. 
* The Demo will be a maximum of 5 minutes.
* Ensure that you are dressed in business professional attire and can articulate how you built the application you are presenting. 
* You will need to show that HTTP requests can reach the API and the appropriate functionality and endpoints exist through postman or swagger. 

***

# Functional Requirements
* The main goal is to build the application into a working API that satisfies all the core functionality required. 
## Core Minimum Viable Product (MVP) User Stories
* As an Employee or Manager, I can register with a unique email and password combination.
* As an Employee or Manager, I can log into the application with a unique email and password combination.
    You must ensure the email is not already registered.
    New Accounts default to an employee role.
    Registration requires at least an email and password.
    https://drive.google.com/drive/folders/1xcT_tf9ZunLrJ8jGtwemT5JhRZlpbo56?usp=sharing
* As an employee, I can submit a new reimbursement ticket with a type (travel, food, car rental, etc), a dollar amount, a description, and a default status of "Pending"
    https://drive.google.com/drive/folders/1nYBaFxs5tkwMHO0lvW7pceTuw0wfBgqH?usp=sharing
* As a manager, I can "approve" or "reject" tickets submitted by employees  
    Tickets cannot change status after processing
* As a manager, I can access a queue of pending tickets that only managers can see.
    Tickets should be removed from the queue once approved/denied by a manager.
* As an Employee, I can view all my own previous reimbursement ticket submissions.
    Employees should be able to filter the list by status (pending, approved, or denied).
    The ticket list must display the reimburseent details.
* As an employee, I can edit my user account information.

# Testing
* You must create at least 10 passing unit tests.





