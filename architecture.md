# Architecture

***


**Data Retrieval Endpoints (with example returns)**

Note: All endpoints are prefixed by **/api/v1/**


**_Retrieve all Batches by ID_**

Endpoint: **batches/{id}**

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


**_Retrieve all Evaluations for a batch at a given week_**

Endpoint: **batches/{id}/week{num}**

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


**_Retrieve single Evaluation by ID_**

Endpoint: **evaluations/{id}**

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


**_Retrieve all Evaluations of a specified Trainee_**

Endpoint: **trainees/{id}**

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


**_Retrieve all Evaluations of a specified Trainee at a specified week_**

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