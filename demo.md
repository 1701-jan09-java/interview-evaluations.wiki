# Interview Evaluations Demo
> **Team Half n' Half Wits**

> **March 16th, 2017**

> **12:30 - 1:30pm** Arizona Time

# API
## Introduction

* Project 

  **Interview Evaluations** 

  ![Interview Evaluations](https://github.com/1701-jan09-java/interview-evaluations/blob/master/images/interview-1018333_1280.png?raw=true)

* Purpose

  Build well documented, easy to use REST API

* Layout

  Batch | Person | Evaluation

* Agile Development Methodology
  

## Team member responsibilities


## Technologies
![Technologies Used In This Project](https://github.com/1701-jan09-java/interview-evaluations/blob/master/images/TechStack.png?raw=true)

## Pipeline/DevOps and Deployment Environment

  ![CI Pipeline](https://github.com/1701-jan09-java/interview-evaluations/blob/master/images/DevOpsWikiPicture.png?raw=true)


## Architecture

    Established Domain Classes mapped to each table in Database. 

    Used Spring Data to implement our DAO layer-basic CRUD methods and Spring Key 
    words to establish different "find" methods

    On top of that we utlized a service/businesslogic layer that implements DAO layer.
	    - Also implemented a common Validation Handler Class that 
               validted JSON objects - missing/improper fields

    On top of that we implemented our Rest controllers. The specified that 
    endpoints to be hit and implements our service/business logic layer. 

    These three layers all talk to each other and communicate with the database. 
    All together they make up the RESTful web service. 

  ![Arc](https://github.com/1701-jan09-java/interview-evaluations/blob/master/images/Architecture_image.PNG?raw=true)


## Swagger Endpoints

[Swagger-ui](https://interview-evaluations.revaturelabs.com/swagger-ui.html)

# UI Demo
## Introduction
Anthony

## Technologies
Anthony
![UI Technology Used In This Project](https://github.com/dapperAuteur/interview-evaluations-ang/blob/master/app/images/ui-slide.png?raw=true =250x250)


### Thank You!

---
Don't need this:	
## Batch Page
Fonji
	
## Persons Page
Sharang/Efren
	
## Evals Page
Madison
	
## Questions/Subjects Page
Madison