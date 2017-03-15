# Architecture

***


## Data Retrieval Endpoints (with example returns)

Note: All endpoints are prefixed by **/api/v1/**

## Batch

### Retrieve all batches in the database

Endpoint: **/batches**

Method: **GET**

    {
      "content": [
        {
          "id": 0,
          "name": "string",
          "persons": [
            {
              "firstName": "string",
              "id": 0,
              "lastName": "string",
              "personRole": {
                "id": 0,
                "title": "string"
              }
            }
          ]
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

## Batch

### Create a new batch

Endpoint: **/batches**

Method: **POST**

JSON input:

    {
      "name": "string"
    }

**OR**
  
    {
      "name": "string",
      "persons": [
        {
          "id": 0
        },
        {
          "id": 0
        }
    }

### Update the name of a batch and/or the members associated with it

Endpoint: **batches/{batchId}**

Method: **PUT**

Path Variables:

    batchId: integer

JSON input:

    {"name": "string"}

**OR**
  
    {
      "name": "string",
      "persons": [
        {"id": 0},
        {"id": 0}
    }

### Delete a batch and all Evaluations associated with it

Endpoint: **batches/{batchID}**

Method: **DELETE**

Path Variables:

    batchId: integer

### Add members to a batch

Endpoint: **batches/{batchId}/members

Method: **POST**

Path Variables:

    batchId: integer

    personsIds: Array[integer]

### Delete members from a batch

Endpoint: **batches/{batchId}/members

Method: **DELETE**

Path Variables:

    batchId: integer

    personsIds: Array[integer]

### Retrieve all Evaluations for a Batch at a given Week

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

## Eval

### Retrieve single Evaluation by ID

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


### Retrieve all Evaluations of a specified Trainee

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


### Retrieve all Evaluations of a specified Trainee at a specified Week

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

### Add new Eval

Endpoint: **evaluations**   

Method: **POST**

### Update Eval by ID

Endpoint: **evaluations/update/{id}**   

Method: **PUT**

### Delete Eval by ID

Endpoint: **evaluations/delete/{id}**

Method: **DELETE**


***

## Person

Format:

    {
      "firstName": "string",
      "id": 0,
      "lastName": "string",
      "personRole": {
        "id": 0,
        "title": "string"
      }
}

### Retrieve a single Person by Id 

Endpoint: **persons/{id}**

Method: **GET**

Example:
**persons/104**

    {
      "id": 104,
      "firstName": "Madison",
      "lastName": "Redd",
      "personRole": {
        "id": 1,
        "title": "trainee"
      }
    }

### Retrieve page-able list of all Persons 

Endpoint: **persons/**

Method: **GET**

Example:

    {
      "content": [
        {
          "id": 100,
          "firstName": "Sharang",
          "lastName": "Wakankar",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
      {
          "id": 102,
          "firstName": "Anthony",
          "lastName": "McDonald",
          "personRole": {
            "id": 1,
            "title": "trainee"
           }
       },
      {
          "id": 104,
          "firstName": "Madison",
          "lastName": "Redd",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
       },
       {
          "id": 103,
          "firstName": "Tembong",
          "lastName": "Fonji",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 105,
          "firstName": "Chris",
          "lastName": "Matheny",
          "personRole": {
            "id": 1,
            "title": "trainee"
           }
         },
        {
          "id": 101,
          "firstName": "Efren",
          "lastName": "Olivas",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
         },
        {
          "id": 107,
          "firstName": "Yannick",
          "lastName": "Hueftle",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 1,
          "firstName": "john",
          "lastName": "doe",
          "personRole": {
            "id": 2,
            "title": "trainer"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 8,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 8,
      "first": true
    }

### Retrieve a page-able list of person/persons by first name and/or last name

Endpoints:   
**persons?firstname={firstname}**  
**persons?lastname={lastname}**  
**persons?firstname={firstname}&lastname={lastname}**

Method: **GET**

Example:
persons?firstname=Efren

    {
      "content": [
        {
          "id": 101,
          "firstName": "Efren",
          "lastName": "Olivas",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 1,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 1,
      "first": true
    }

Example:
persons?lastname=Wakankar

    {
      "content": [
        {
          "id": 100,
          "firstName": "Sharang",
          "lastName": "Wakankar",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 1,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 1,
      "first": true
    }

Example:
persons?firstname=Tembong&lastname=Fonji

    {
      "content": [
        {
          "id": 103,
          "firstName": "Tembong",
          "lastName": "Fonji",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 1,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 1,
      "first": true
    }

### Retrieve persons by their role (trainer or trainee)

Endpoint: **persons?role={role}**

Method: **GET**

Example:
persons?role=1

    {
      "content": [
        {
          "id": 100,
          "firstName": "Sharang",
          "lastName": "Wakankar",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 102,
          "firstName": "Anthony",
          "lastName": "McDonald",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 104,
          "firstName": "Madison",
          "lastName": "Redd",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 103,
          "firstName": "Tembong",
          "lastName": "Fonji",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 105,
          "firstName": "Chris",
          "lastName": "Matheny",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 101,
          "firstName": "Efren",
          "lastName": "Olivas",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        },
        {
          "id": 107,
          "firstName": "Yannick",
          "lastName": "Hueftle",
          "personRole": {
            "id": 1,
            "title": "trainee"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 7,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 7,
      "first": true
    }

Example:
persons?role=2

    {
      "content": [
        {
          "id": 1,
          "firstName": "john",
          "lastName": "doe",
          "personRole": {
           "id": 2,
           "title": "trainer"
          }
        }
      ],
      "totalPages": 1,
      "totalElements": 1,
      "last": true,
      "size": 20,
      "number": 0,
      "sort": null,
      "numberOfElements": 1,
      "first": true
    }


### Add a new person

Endpoint: **persons**

Method: **POST**

Return: The created Person

### Update an existing person

Endpoint: **persons**

Method: **PUT**

Return: The updated Person

### Delete an existing person

Endpoint: **persons**

Method: **DELETE**

Return: String message = {firstName} + " " + {lastName} + " was deleted."

***

## Questions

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


### Retrieve pageable list of all Questions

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

### Retrieve specific Question or list of Questions by Subject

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

### Add new Question

Endpoint: **questions**   

Method: **POST**

### Update Question by ID

Endpoint: **questions/update/{id}**   

Method: **PUT**

### Delete Question by ID

Endpoint: **questions/delete/{id}**

Method: **DELETE**

***
# Other Data Manipulation Endpoints

Note: All endpoints are prefixed by **/api/v1/**

## EvalComment

### Add new EvalComment

Endpoint: **evaluations/comments**   

Method: **PUT**

### Update EvalComment by ID

Endpoint: **evaluations/comments/update/{id}**   

Method: **PUT**

### Delete EvalComment by ID

Endpoint: **evaluations/comments/delete/{id}**

Method: **DELETE**

***

## QuestionComment

### Add new QuestionComment

Endpoint: **questions/comments**   

Method: **PUT**

### Update QuestionComment by ID

Endpoint: **questions/comments/update/{id}**   

Method: **PUT**

### Delete QuestionComment by ID

Endpoint: **questions/comments/delete/{id}**

Method: **DELETE**