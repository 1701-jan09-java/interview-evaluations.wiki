# Interview Evaluations

### Project description

Interview Evaluations provides the ability for Revature trainers to assess the interview capabilities of individuals undergoing the training program.  This application exposes an easy to use and well documented Restful API that is incorporated into Revature's microservice architecture.

> Found some of these terms to be hilarious, but we can change them.

### Primary definitions
* **assessor** - person who evaluates
* **assessee** - person who is evaluated
* **batch** - group of *assessees* with a certain number of weeks (include startDate and endDate?)
* **evaluation** - a number of *scored* *questions* given by an *assessor* about an *assessee* on a specific week for a batch

### Secondary definitions
* **tag** - text associated with an evaluation (can be anything: *QC*, *trainer*)
* **tag** - text associated with a *batch week* (can be anything: *spring*, *java*, *angular*)
* **question** - text
* **knowledgeScore** - integer from 0 to 100
* **communicationScore** - integer from 0 to 100
* **score** - consists of both a *knowledgeScore* and a *communicationScore*


# Requirements

### Primary requirements
* Develop, Test and Document the Restful API

### Secondary requirements
* Write a standalone UI to depict features of above API (Angular application)
* Create **demo** Wiki
* Create Wikis for best practices
* Create `README.md`
* Create `CONTRIBUTING.md`


# Technologies

### Technology stack
* Spring Boot, Spring Rest, Spring ORM
* Hibernate
* PostgreSQL
* REST
* Swagger
* Git
* Maven
* Jenkins
* SonarQube
* AWS
* Docker
* Kubernetes

### Tools
* Pivotal Tracker
* GitHub
* STS

### UI Technology stack
* Angular
* Bootstrap

# Other

### Notes
* In this architecture, we need to clearly separate domains.  For example, we will only have batchName (assuming it's unique) and we would typically get more information about batches from another microservice.
* An *assessee* can have many evaluations for a certain week
* Different *assessors* can evaluate an *assessee* for a certain week
* Probably do not want a question bank
* An *evaluation* can have a comment (text)
* *Evaluations* can have many *tags*
* *batch weeks* can have many *tags*

### API thoughts
* createEvaluation
* updateEvaluation
* deleteEvaluation
* getAllEvaluations
  * paginated?
  * ordered?
  * byBatchName
  * byAssesseeName
  * byAssessorName
  * byEvaluationTag
* endpoints to return data for reports?
* any other useful queries?

### Thinking out loud (about domain relationships)

* batch
  * week
    * assessee
      * evaluation
        * question
          * score
