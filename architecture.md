# Architecture

***


##Data Retrieval Endpoints (with example returns)

Note: All endpoints are prefixed by **/api/v1/**


###Retrieve specified Batch by ID

Endpoint: **batches/{id}**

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