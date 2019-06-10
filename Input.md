When using validation service, the `/data-ingest/validate` endpoint requires a `POST` body.  This body can only be in JSON format (`Content-Type`: `application/json`) at this point.  HTTP `Content-Type` header is needed when sending the `POST` request.

## JSON
The data will be an array of a single object.  This can be saved in a file, and then pass to the endpoint for validation.  See [[REST API]] for details on how to do a POST request with this data.

### Sample JSON POST body with valid data (the response will have no errors)
```json
placeholder
```
### Sample JSON POST body with invalid data (the response will have errors) - 1 row of data
```json
[
  {
    "identifier": 5220,
    "StartDateTime": {
      "startDateTime-est": "2017-06-12 16:30:00",
      "startDateTime-ver": "2017-06-12 16:30:00",
      "startDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "EndDateTime": {
      "endDateTime-est": "2021-12-31 17:00:00",
      "endDateTime-ver": "2021-12-31 17:00:00",
      "endDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "BeginLocation": {
      "roadName": "I-1175",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.350189,
      "latitude-ver": -44.350189,
      "longitude-est": 28.487378,
      "longitude-ver": 28.487378,
      "milepost-est": 45.0,
      "milepost-ver": 45.0,
      "crossStreet": null
    },
    "EndLocation": {
      "roadName": "I-1175",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.350189,
      "latitude-ver": -44.350189,
      "longitude-est": 28.487378,
      "longitude-ver": 28.487378,
      "milepost-est": 54.0,
      "milepost-ver": 54.0,
      "crossStreet": null
    },
    "wz-Status": null,
    "totalLanes": null,
    "openLanes": null,
    "closedLanes": null,
    "closedShoulders": null,
    "workersPresent": null,
    "RoadRestritions": null,
    "description": "Lanes blocked in both directions between mm 45 - 54 from 8am - 5pm each day for road widening work. Expect delays.",
    "issuingOrganization": "CQT",
    "timeStampCreation": "2017-06-12 16:54:00",
    "timeStampUpdate": "2017-06-12 16:54:00"
  }
]
```

See [[REST API]] to understand how to put together a HTTP POST request.  And see [[Validation Output]] to understand the response using these inputs.