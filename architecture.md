# Architecture

***


##Data Retrieval Endpoints (with example returns)

Note: All endpoints are prefixed by **/api/v1/**

##Batch

###Retrieve specified Batch by batch id or batch name

Endpoint: **batches/{id}**

Note: **{id}** represents either **batch id** or **batch name.** Business logic handles this for us.

Method: **GET**

    [
      {
        "batch": {
          "id": 0,
          "name": "string"
        },
        "date": "2017-03-03",
        "evalType": {
          "description": "string",
          "id": 0
        },
        "id": 0,
        "trainee": {
          "firstName": "string",
          "id": 0,
          "lastName": "string"
        },
        "week": 0
      }
    ]


###Retrieve all members (trainees) for a given batch by specifying **batch id**

Endpoint: **batches/{id}/members**

Method: **GET**

    {
     "content": [
     {
        "firstName": "string",
        "id": 0,
        "lastName": "string",
        "personRole": {
          "id": 0,
          "title": "string"
         }
     }
    ],
    "first": true,
    "last": true,
    "number": 0,
    "numberOfElements": 0,
    "size": 0,
    "sort": {},
    "totalElements": 0,
    "totalPages": 0
    }




###Retrieve all Evaluations for a Batch at a given Week

Endpoint: **batches/{id}/week/{num}**

Method: GET

    [
      {
        "batch": {
          "id": 0,
          "name": "string"
        },
        "date": "2017-03-03",
        "evalType": {
          "description": "string",
          "id": 0
        },
        "id": 0,
        "trainee": {
          "firstName": "string",
          "id": 0,
          "lastName": "string"
        },
        "week": 0
      }
    ]

***

##Eval

###Retrieve single Evaluation by ID

Endpoint: **evaluations/{id}**

Method: GET

    {
      "batch": {
        "id": 0,
        "name": "string"
      },
      "comments": [
        {
          "commentText": "string",
          "id": 0
        }
      ],
      "date": "2017-03-09",
      "evalType": {
        "description": "string",
        "id": 0
      },
      "id": 0,
      "questions": [
        {
          "comments": [
            {
              "commentText": "string",
              "id": 0
            }
          ],
          "communicationScore": 0,
          "id": 0,
          "knowledgeScore": 0,
          "questionPool": {
            "dateLastUsed": "2017-03-09",
            "id": 0,
            "maxCommunicationScore": 0,
            "maxKnowledgeScore": 0,
            "questionText": "string",
            "subjectId": {
              "id": 0,
              "subject": "string"
            },
            "useCount": 0
          }
        }
      ],
      "trainee": {
        "firstName": "string",
        "id": 0,
        "lastName": "string",
        "personRole": 0
      },
      "week": 0
    }


###Retrieve all Evaluations of a specified Trainee

Endpoint: **evaluations/trainees/{id}**

Method: GET

    {
      "content": [
        {
          "batch": {
            "id": 0,
            "name": "string"
          },
          "comments": [
            {
              "commentText": "string",
              "id": 0
            }
          ],
          "date": "2017-03-09",
          "evalType": {
            "description": "string",
            "id": 0
          },
          "id": 0,
          "questions": [
            {
              "comments": [
                {
                  "commentText": "string",
                  "id": 0
                }
              ],
              "communicationScore": 0,
              "id": 0,
              "knowledgeScore": 0,
              "questionPool": {
                "dateLastUsed": "2017-03-09",
                "id": 0,
                "maxCommunicationScore": 0,
                "maxKnowledgeScore": 0,
                "questionText": "string",
                "subjectId": {
                  "id": 0,
                  "subject": "string"
                },
                "useCount": 0
              }
            }
          ],
          "trainee": {
            "firstName": "string",
            "id": 0,
            "lastName": "string",
            "personRole": 0
          },
          "week": 0
        }
      ],
      "first": true,
      "last": true,
      "number": 0,
      "numberOfElements": 0,
      "size": 0,
      "sort": {},
      "totalElements": 0,
      "totalPages": 0
    }


###Retrieve all Evaluations of a specified Trainee at a specified Week

Endpoint: **evaluations/trainees/{id}/week/{num}**

Method: GET

    {
      "content": [
        {
          "batch": {
            "id": 0,
            "name": "string"
          },
          "comments": [
            {
              "commentText": "string",
              "id": 0
            }
          ],
          "date": "2017-03-09",
          "evalType": {
            "description": "string",
            "id": 0
          },
          "id": 0,
          "questions": [
            {
              "comments": [
                {
                  "commentText": "string",
                  "id": 0
                }
              ],
              "communicationScore": 0,
              "id": 0,
              "knowledgeScore": 0,
              "questionPool": {
                "dateLastUsed": "2017-03-09",
                "id": 0,
                "maxCommunicationScore": 0,
                "maxKnowledgeScore": 0,
                "questionText": "string",
                "subjectId": {
                  "id": 0,
                  "subject": "string"
                },
                "useCount": 0
              }
            }
          ],
          "trainee": {
            "firstName": "string",
            "id": 0,
            "lastName": "string",
            "personRole": 0
          },
          "week": 0
        }
      ],
      "first": true,
      "last": true,
      "number": 0,
      "numberOfElements": 0,
      "size": 0,
      "sort": {},
      "totalElements": 0,
      "totalPages": 0
    }

###Add new Eval

Endpoint: **evaluations**   

Method: **POST**

###Update Eval by ID

Endpoint: **evaluations/update/{id}**   

Method: **PUT**

###Delete Eval by ID

Endpoint: **evaluations/delete/{id}**

Method: **DELETE**


***

##Person

Format:

    [
      {
        "firstName": "string",
        "id": 0,
        "lastName": "string",
        "personRole": 0
      }
    ]

###Retrieve all Persons 

Endpoint: **persons/**

Method: **GET**

Example:

    [
      {
        "id": 100,
        "firstName": "Sharang",
        "lastName": "Wakankar",
        "personRole": 1
      },
      {
        "id": 101,
        "firstName": "Efren",
        "lastName": "Olivas",
        "personRole": 1
      },
      {
        "id": 102,
        "firstName": "Anthony",
        "lastName": "McDonald",
        "personRole": 1
      },
        "id": 103,
        "firstName": "Taylor",
        "lastName": "Kemper",
        "personRole": 2
      }
    ]

###Retrieve a specified person by first name, last name, and id

Endpoints:   
**persons?firstname={firstname}**  
**persons?lastname={lastname}**  
**persons?id={id}**

Method: **GET**

Example:
persons?firstname=Efren

    [
      {
        "id": 101,
        "firstName": "Efren",
        "lastName": "Olivas",
        "personRole": 1
      }
    ]

Example:
persons?lastname=Wakankar

    [
      {
        "id": 100,
        "firstName": "Sharang",
        "lastName": "Wakankar",
        "personRole": 1
      }
    ]

Example:
persons?id=102

    [
      {
        "id": 102,
        "firstName": "Anthony",
        "lastName": "McDonald",
        "personRole": 1
      }
    ]

###Retrieve persons by their role (trainer or trainee)

Endpoint: **persons?role={role}**

Method: **GET**

Example:
persons?role=1

    [
      {
        "id": 100,
        "firstName": "Sharang",
        "lastName": "Wakankar",
        "personRole": 1
      },
      {
        "id": 101,
        "firstName": "Efren",
        "lastName": "Olivas",
        "personRole": 1
      },
      {
        "id": 102,
        "firstName": "Anthony",
        "lastName": "McDonald",
        "personRole": 1
      }
    ]

Example:
persons?role=2

    [
      {
        "id": 103,
        "firstName": "Taylor",
        "lastName": "Kemper",
        "personRole": 2
      }
    ]

***

##Questions

Format:

    [
        {
          "dateLastUsed": "2017-03-07",
          "id": 0,
          "maxCommunicationScore": 0,
          "maxKnowledgeScore": 0,
          "questionText": "string",
          "subjectId": {
            "id": 0,
            "subject": "string"
          },
          "useCount": 0
        }
    ]


###Retrieve pageable list of all Questions

Endpoint: **questions**

Method: **GET**

    {
      "content": [
        {
          "dateLastUsed": "2017-03-07",
          "id": 0,
          "maxCommunicationScore": 0,
          "maxKnowledgeScore": 0,
          "questionText": "string",
          "subjectId": {
            "id": 0,
            "subject": "string"
          },
          "useCount": 0
        }
      ],
      "first": true,
      "last": true,
      "number": 0,
      "numberOfElements": 0,
      "size": 0,
      "sort": {},
      "totalElements": 0,
      "totalPages": 0
    }

###Retrieve specific Question or list of Questions by Subject

Endpoints:   
**search?searchText={question text}**   
**search?subject={subject name}**   

Method: **GET**

    {
      "content": [
        {
          "dateLastUsed": "2017-03-07",
          "id": 0,
          "maxCommunicationScore": 0,
          "maxKnowledgeScore": 0,
          "questionText": "string",
          "subjectId": {
            "id": 0,
            "subject": "string"
          },
          "useCount": 0
        }
      ],
      "first": true,
      "last": true,
      "number": 0,
      "numberOfElements": 0,
      "size": 0,
      "sort": {},
      "totalElements": 0,
      "totalPages": 0
    }

###Add new Question

Endpoint: **questions**   

Method: **POST**

###Update Question by ID

Endpoint: **questions/update/{id}**   

Method: **PUT**

###Delete Question by ID

Endpoint: **questions/delete/{id}**

Method: **DELETE**

***
##Other Data Manipulation Endpoints

Note: All endpoints are prefixed by **/api/v1/**

##EvalComment

###Add new EvalComment

Endpoint: **evaluations/comments**   

Method: **PUT**

###Update EvalComment by ID

Endpoint: **evaluations/comments/update/{id}**   

Method: **PUT**

###Delete EvalComment by ID

Endpoint: **evaluations/comments/delete/{id}**

Method: **DELETE**

***

##QuestionComment

###Add new QuestionComment

Endpoint: **questions/comments**   

Method: **PUT**

###Update QuestionComment by ID

Endpoint: **questions/comments/update/{id}**   

Method: **PUT**

###Delete QuestionComment by ID

Endpoint: **questions/comments/delete/{id}**

Method: **DELETE**