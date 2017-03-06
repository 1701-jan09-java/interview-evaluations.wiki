# Architecture

***


##Data Retrieval Endpoints (with example returns)

Note: All endpoints are prefixed by **/api/v1/**


###Retrieve specified Batch by batch id or Batch name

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

    [
      {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe",
      "personRole": {
      "id": 1,
      "title": "trainee"
        }
      }
    ]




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


###Retrieve single Evaluation by ID

Endpoint: **evaluations/{id}**

Method: GET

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


###Retrieve all Evaluations of a specified Trainee

Endpoint: **trainees/{id}**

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


###Retrieve all Evaluations of a specified Trainee at a specified Week

Endpoint: **trainees/{id}/week/{num}**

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