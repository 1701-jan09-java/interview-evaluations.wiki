# Requirements

Found some of these terms to be hilarious, but we can change them.

### Definitions
* **assessor** - person who evaluates
* **assessee** - person who is evaluated
* **batch** - group of *assessees* with a certain number of weeks (include startDate and endDate?)
* **evaluation** - a number of *scored* *questions* given by an *assessor* about an *assessee* on a specific week for a batch

### Other definitions
* **tag** - text associated with an evaluation (can be anything: *QC*, *trainer*)
* **tag** - text associated with a *batch week* (can be anything: *spring*, *java*, *angular*)
* **question** - text
* **knowledgeScore** - integer from 0 to 100
* **communicationScore** - integer from 0 to 100
* **score** - consists of both a *knowledgeScore* and a *communicationScore*

### Informal
* An *assessee* can have many evaluations for a certain week
* Different *assessors* can evaluate an *assessee* for a certain week
* Probably do not want a question bank
* *Evaluations* can have many *tags*
* *batch weeks* can have many *tags*

### Thinking out loud

* batch
  * week
    * assessee
      * evaluation
        * question
          * score

### Functional requirements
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

### Other requirements
* endpoints to return data for reports?
* any other useful queries?

### POC Requirements
* Write a standalone UI to depict features of above API