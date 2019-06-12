This section will show you how you can read some of the errors from the API response to fix invalid data that were submitted through the validation service.

## First Pass
Here we pass in the first dataset that composes of two workzone activities in an array.  These data do not comply exactly to the [WZDx JSON schema](https://github.com/18F/usdot-jpo-ode-workzone-data-exchange/blob/master/schema.json).  The following shows how we interpret the response to do a first pass to fix the data.

### Input
This invalid input is passed in as the POST body at https://workzone-validator.app.cloud.gov/data_ingest/api/validate.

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
  },
  {
    "identifier": 5222,
    "StartDateTime": {
      "startDateTime-est": "2017-06-12 16:55:00",
      "startDateTime-ver": "2017-06-12 16:55:00",
      "startDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "EndDateTime": {
      "endDateTime-est": "2021-07-31 17:00:00",
      "endDateTime-ver": "2021-07-31 17:00:00",
      "endDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "BeginLocation": {
      "roadName": "US-0166",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.184075,
      "latitude-ver": -44.184075,
      "longitude-est": 29.452345,
      "longitude-ver": 29.452345,
      "milepost-est": 0.0,
      "milepost-ver": 0.0,
      "crossStreet": null
    },
    "EndLocation": {
      "roadName": "US-0166",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.184075,
      "latitude-ver": -44.184075,
      "longitude-est": 29.452345,
      "longitude-ver": 29.452345,
      "milepost-est": 8.0,
      "milepost-ver": 8.0,
      "crossStreet": null
    },
    "wz-Status": null,
    "totalLanes": null,
    "openLanes": null,
    "closedLanes": null,
    "closedShoulders": null,
    "workersPresent": null,
    "RoadRestritions": null,
    "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
    "issuingOrganization": "CQT",
    "timeStampCreation": "2017-06-12 17:04:00",
    "timeStampUpdate": "2017-06-12 17:04:00"
  }
]
```

### Response
This is the HTTP 200 status response that comes back after submitting the data
```json
{
    "tables": [
        {
            "headers": [],
            "whole_table_errors": [],
            "rows": [
                {
                    "row_number": 0,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "5220 is not of type 'string'",
                            "fields": [
                                "identifier"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "totalLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['all', 'left-lane', 'right-lane', 'left-2-lanes', 'left-3-lanes', 'right-2-lanes', 'right-3-lanes', 'middle-lane', 'middle-two-lanes', 'right-turning-lane', 'left-turning-lane', 'right-exit-lane', 'left-exit-lane', 'right-merging-lane', 'left-merging-lane', 'right-exit-ramp', 'right-second-exit-ramp', 'right-entrance-ramp', 'right-second-entrance-ramp', 'left-exit-ramp', 'left-second-exit-ramp', 'left-entrance-ramp', 'left-second-entrance-ramp', 'sidewalk', 'bike-lane', 'none', 'unknown', 'alternating-flow-lane', 'left-shift-lanes', 'right-shift-lanes']",
                            "fields": [
                                "openLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['all', 'left-lane', 'right-lane', 'left-2-lanes', 'left-3-lanes', 'right-2-lanes', 'right-3-lanes', 'middle-lane', 'middle-two-lanes', 'right-turning-lane', 'left-turning-lane', 'right-exit-lane', 'left-exit-lane', 'right-merging-lane', 'left-merging-lane', 'right-exit-ramp', 'right-second-exit-ramp', 'right-entrance-ramp', 'right-second-entrance-ramp', 'left-exit-ramp', 'left-second-exit-ramp', 'left-entrance-ramp', 'left-second-entrance-ramp', 'sidewalk', 'bike-lane', 'none', 'unknown', 'alternating-flow-lane', 'left-shift-lanes', 'right-shift-lanes']",
                            "fields": [
                                "closedLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['outside', 'inside', 'both', 'none', 'unknown']",
                            "fields": [
                                "closedShoulders"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'boolean'",
                            "fields": [
                                "workersPresent"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'startDateTime' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'endDateTime' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'beginLocation' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'endLocation' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "additionalProperties",
                            "message": "Additional properties are not allowed ('RoadRestritions', 'wz-Status', 'timeStampUpdate', 'StartDateTime', 'timeStampCreation', 'EndLocation', 'BeginLocation', 'EndDateTime' were unexpected)",
                            "fields": []
                        }
                    ],
                    "data": {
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
                },
                {
                    "row_number": 1,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "5222 is not of type 'string'",
                            "fields": [
                                "identifier"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "totalLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['all', 'left-lane', 'right-lane', 'left-2-lanes', 'left-3-lanes', 'right-2-lanes', 'right-3-lanes', 'middle-lane', 'middle-two-lanes', 'right-turning-lane', 'left-turning-lane', 'right-exit-lane', 'left-exit-lane', 'right-merging-lane', 'left-merging-lane', 'right-exit-ramp', 'right-second-exit-ramp', 'right-entrance-ramp', 'right-second-entrance-ramp', 'left-exit-ramp', 'left-second-exit-ramp', 'left-entrance-ramp', 'left-second-entrance-ramp', 'sidewalk', 'bike-lane', 'none', 'unknown', 'alternating-flow-lane', 'left-shift-lanes', 'right-shift-lanes']",
                            "fields": [
                                "openLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['all', 'left-lane', 'right-lane', 'left-2-lanes', 'left-3-lanes', 'right-2-lanes', 'right-3-lanes', 'middle-lane', 'middle-two-lanes', 'right-turning-lane', 'left-turning-lane', 'right-exit-lane', 'left-exit-lane', 'right-merging-lane', 'left-merging-lane', 'right-exit-ramp', 'right-second-exit-ramp', 'right-entrance-ramp', 'right-second-entrance-ramp', 'left-exit-ramp', 'left-second-exit-ramp', 'left-entrance-ramp', 'left-second-entrance-ramp', 'sidewalk', 'bike-lane', 'none', 'unknown', 'alternating-flow-lane', 'left-shift-lanes', 'right-shift-lanes']",
                            "fields": [
                                "closedLanes"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['outside', 'inside', 'both', 'none', 'unknown']",
                            "fields": [
                                "closedShoulders"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'boolean'",
                            "fields": [
                                "workersPresent"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'startDateTime' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'endDateTime' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'beginLocation' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "required",
                            "message": "'endLocation' is a required property",
                            "fields": []
                        },
                        {
                            "severity": "Error",
                            "code": "additionalProperties",
                            "message": "Additional properties are not allowed ('RoadRestritions', 'wz-Status', 'timeStampUpdate', 'StartDateTime', 'timeStampCreation', 'EndLocation', 'BeginLocation', 'EndDateTime' were unexpected)",
                            "fields": []
                        }
                    ],
                    "data": {
                        "identifier": 5222,
                        "StartDateTime": {
                            "startDateTime-est": "2017-06-12 16:55:00",
                            "startDateTime-ver": "2017-06-12 16:55:00",
                            "startDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "EndDateTime": {
                            "endDateTime-est": "2021-07-31 17:00:00",
                            "endDateTime-ver": "2021-07-31 17:00:00",
                            "endDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "BeginLocation": {
                            "roadName": "US-0166",
                            "roadNum": null,
                            "roadDirection": null,
                            "latitude-est": -44.184075,
                            "latitude-ver": -44.184075,
                            "longitude-est": 29.452345,
                            "longitude-ver": 29.452345,
                            "milepost-est": 0.0,
                            "milepost-ver": 0.0,
                            "crossStreet": null
                        },
                        "EndLocation": {
                            "roadName": "US-0166",
                            "roadNum": null,
                            "roadDirection": null,
                            "latitude-est": -44.184075,
                            "latitude-ver": -44.184075,
                            "longitude-est": 29.452345,
                            "longitude-ver": 29.452345,
                            "milepost-est": 8.0,
                            "milepost-ver": 8.0,
                            "crossStreet": null
                        },
                        "wz-Status": null,
                        "totalLanes": null,
                        "openLanes": null,
                        "closedLanes": null,
                        "closedShoulders": null,
                        "workersPresent": null,
                        "RoadRestritions": null,
                        "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
                        "issuingOrganization": "CQT",
                        "timeStampCreation": "2017-06-12 17:04:00",
                        "timeStampUpdate": "2017-06-12 17:04:00"
                    }
                }
            ],
            "valid_row_count": 0,
            "invalid_row_count": 2
        }
    ],
    "valid": false
}
```

### Fixes
Based on the errors, here are the items we fixed:

#### Type
```
"severity": "Error"
"code": "type"
"message": "None is not of type '<data type>'"
```

- This happens mostly to fields that are optional, the data producer decided to put in the fields but give them a value of `null`.  For the first row, we included a valid enum value for each of the item.  For the second row, we removed optional fields, and included a valid enum value for `closedLanes` which is required.

#### Required
```
"severity": "Error",
"code": "required",
"message": "'<field>' is a required property"
```

- This happens when field is misspelled mostly.  We corrected the spelling for row 1.  We removed the data or corrected the spelling.

#### AdditionalProperties
```
"severity": "Error",
"code": "additionalProperties",
"message": "Additional properties are not allowed ('<field1>', '<field2>', ... were unexpected)"
```

- This is the same as the error above.  The corrective actions are the same.


## Second Pass:
Based on what we fixed above, we resubmitted the data to see what other errors will come out from this.  Since in the first pass, there were field names that were misspelled, this means that the JSON object within those fields were not checked thoroughly yet.

### Input:
You can compare this input with the previous set of input to see what have changed.

```json
[
  {
    "identifier": "5220",
    "startDateTime": {
      "startDateTime-est": "2017-06-12 16:30:00",
      "startDateTime-ver": "2017-06-12 16:30:00",
      "startDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "endDateTime": {
      "endDateTime-est": "2021-12-31 17:00:00",
      "endDateTime-ver": "2021-12-31 17:00:00",
      "endDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "beginLocation": {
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
    "endLocation": {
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
    "wz_status": "Active",
    "totalLanes": "4",
    "openLanes": "none",
    "closedLanes": "all",
    "closedShoulders": "unknown",
    "workersPresent": true,
    "roadRestrictions": ["no-trucks", "no-parking", "permitted-oversize-loads-prohibited"],
    "description": "Lanes blocked in both directions between mm 45 - 54 from 8am - 5pm each day for road widening work. Expect delays.",
    "issuingOrganization": "CQT",
    "timestampEventCreation": "2017-06-12 16:54:00",
    "timestampEventUpdate": "2017-06-12 16:54:00"
  },
  {
    "identifier": "5222",
    "startDateTime": {
      "startDateTime-est": "2017-06-12 16:55:00",
      "startDateTime-ver": "2017-06-12 16:55:00",
      "startDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "endDateTime": {
      "endDateTime-est": "2021-07-31 17:00:00",
      "endDateTime-ver": "2021-07-31 17:00:00",
      "endDateTime-cancelled": null,
      "timeConfidenceLevel": null
    },
    "beginLocation": {
      "roadName": "US-0166",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.184075,
      "latitude-ver": -44.184075,
      "longitude-est": 29.452345,
      "longitude-ver": 29.452345,
      "milepost-est": 0.0,
      "milepost-ver": 0.0,
      "crossStreet": null
    },
    "endLocation": {
      "roadName": "US-0166",
      "roadNum": null,
      "roadDirection": null,
      "latitude-est": -44.184075,
      "latitude-ver": -44.184075,
      "longitude-est": 29.452345,
      "longitude-ver": 29.452345,
      "milepost-est": 8.0,
      "milepost-ver": 8.0,
      "crossStreet": null
    },
    "closedLanes": "all",
    "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
    "issuingOrganization": "CQT",
    "timestampEventCreation": "2017-06-12 17:04:00",
    "timestampEventUpdate": "2017-06-12 17:04:00"
  }
]
```

### Response
This is the corresponding response from this updated input.  There are still errors here mostly because it starts revealing errors in the misspelled fields.

```json
{
    "tables": [
        {
            "headers": [],
            "whole_table_errors": [],
            "rows": [
                {
                    "row_number": 0,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "startDateTime",
                                "startDateTime-cancelled"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'number'",
                            "fields": [
                                "startDateTime",
                                "timeConfidenceLevel"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'startDateTime-est': '2017-06-12 16:30:00', 'startDateTime-ver': '2017-06-12 16:30:00', 'startDateTime-cancelled': None, 'timeConfidenceLevel': None} is valid under each of {'required': ['startDateTime-ver']}, {'required': ['startDateTime-cancelled']}, {'required': ['startDateTime-est']}",
                            "fields": [
                                "startDateTime"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "endDateTime",
                                "endDateTime-cancelled"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'number'",
                            "fields": [
                                "endDateTime",
                                "timeConfidenceLevel"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'endDateTime-est': '2021-12-31 17:00:00', 'endDateTime-ver': '2021-12-31 17:00:00', 'endDateTime-cancelled': None, 'timeConfidenceLevel': None} is valid under each of {'required': ['endDateTime-ver']}, {'required': ['endDateTime-cancelled']}, {'required': ['endDateTime-est']}",
                            "fields": [
                                "endDateTime"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "beginLocation",
                                "roadNum"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['northbound', 'eastbound', 'southbound', 'westbound']",
                            "fields": [
                                "beginLocation",
                                "roadDirection"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "beginLocation",
                                "crossStreet"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 45.0, 'milepost-ver': 45.0, 'crossStreet': None} is valid under each of {'required': ['latitude-ver']}, {'required': ['latitude-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 45.0, 'milepost-ver': 45.0, 'crossStreet': None} is valid under each of {'required': ['longitude-ver']}, {'required': ['longitude-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 45.0, 'milepost-ver': 45.0, 'crossStreet': None} is valid under each of {'required': ['milepost-ver']}, {'required': ['milepost-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "endLocation",
                                "crossStreet"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 54.0, 'milepost-ver': 54.0, 'crossStreet': None} is valid under each of {'required': ['latitude-ver']}, {'required': ['latitude-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 54.0, 'milepost-ver': 54.0, 'crossStreet': None} is valid under each of {'required': ['longitude-ver']}, {'required': ['longitude-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'I-1175', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.350189, 'latitude-ver': -44.350189, 'longitude-est': 28.487378, 'longitude-ver': 28.487378, 'milepost-est': 54.0, 'milepost-ver': 54.0, 'crossStreet': None} is valid under each of {'required': ['milepost-ver']}, {'required': ['milepost-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "additionalProperties",
                            "message": "Additional properties are not allowed ('roadDirection', 'roadName', 'roadNum' were unexpected)",
                            "fields": [
                                "endLocation"
                            ]
                        }
                    ],
                    "data": {
                        "identifier": "5220",
                        "startDateTime": {
                            "startDateTime-est": "2017-06-12 16:30:00",
                            "startDateTime-ver": "2017-06-12 16:30:00",
                            "startDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "endDateTime": {
                            "endDateTime-est": "2021-12-31 17:00:00",
                            "endDateTime-ver": "2021-12-31 17:00:00",
                            "endDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "beginLocation": {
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
                        "endLocation": {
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
                        "wz_status": "Active",
                        "totalLanes": "4",
                        "openLanes": "none",
                        "closedLanes": "all",
                        "closedShoulders": "unknown",
                        "workersPresent": true,
                        "roadRestrictions": [
                            "no-trucks",
                            "no-parking",
                            "permitted-oversize-loads-prohibited"
                        ],
                        "description": "Lanes blocked in both directions between mm 45 - 54 from 8am - 5pm each day for road widening work. Expect delays.",
                        "issuingOrganization": "CQT",
                        "timestampEventCreation": "2017-06-12 16:54:00",
                        "timestampEventUpdate": "2017-06-12 16:54:00"
                    }
                },
                {
                    "row_number": 1,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "startDateTime",
                                "startDateTime-cancelled"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'number'",
                            "fields": [
                                "startDateTime",
                                "timeConfidenceLevel"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'startDateTime-est': '2017-06-12 16:55:00', 'startDateTime-ver': '2017-06-12 16:55:00', 'startDateTime-cancelled': None, 'timeConfidenceLevel': None} is valid under each of {'required': ['startDateTime-ver']}, {'required': ['startDateTime-cancelled']}, {'required': ['startDateTime-est']}",
                            "fields": [
                                "startDateTime"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "endDateTime",
                                "endDateTime-cancelled"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'number'",
                            "fields": [
                                "endDateTime",
                                "timeConfidenceLevel"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'endDateTime-est': '2021-07-31 17:00:00', 'endDateTime-ver': '2021-07-31 17:00:00', 'endDateTime-cancelled': None, 'timeConfidenceLevel': None} is valid under each of {'required': ['endDateTime-ver']}, {'required': ['endDateTime-cancelled']}, {'required': ['endDateTime-est']}",
                            "fields": [
                                "endDateTime"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "beginLocation",
                                "roadNum"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "enum",
                            "message": "None is not one of ['northbound', 'eastbound', 'southbound', 'westbound']",
                            "fields": [
                                "beginLocation",
                                "roadDirection"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "beginLocation",
                                "crossStreet"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 0.0, 'milepost-ver': 0.0, 'crossStreet': None} is valid under each of {'required': ['latitude-ver']}, {'required': ['latitude-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 0.0, 'milepost-ver': 0.0, 'crossStreet': None} is valid under each of {'required': ['longitude-ver']}, {'required': ['longitude-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 0.0, 'milepost-ver': 0.0, 'crossStreet': None} is valid under each of {'required': ['milepost-ver']}, {'required': ['milepost-est']}",
                            "fields": [
                                "beginLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "type",
                            "message": "None is not of type 'string'",
                            "fields": [
                                "endLocation",
                                "crossStreet"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 8.0, 'milepost-ver': 8.0, 'crossStreet': None} is valid under each of {'required': ['latitude-ver']}, {'required': ['latitude-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 8.0, 'milepost-ver': 8.0, 'crossStreet': None} is valid under each of {'required': ['longitude-ver']}, {'required': ['longitude-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "oneOf",
                            "message": "{'roadName': 'US-0166', 'roadNum': None, 'roadDirection': None, 'latitude-est': -44.184075, 'latitude-ver': -44.184075, 'longitude-est': 29.452345, 'longitude-ver': 29.452345, 'milepost-est': 8.0, 'milepost-ver': 8.0, 'crossStreet': None} is valid under each of {'required': ['milepost-ver']}, {'required': ['milepost-est']}",
                            "fields": [
                                "endLocation"
                            ]
                        },
                        {
                            "severity": "Error",
                            "code": "additionalProperties",
                            "message": "Additional properties are not allowed ('roadDirection', 'roadName', 'roadNum' were unexpected)",
                            "fields": [
                                "endLocation"
                            ]
                        }
                    ],
                    "data": {
                        "identifier": "5222",
                        "startDateTime": {
                            "startDateTime-est": "2017-06-12 16:55:00",
                            "startDateTime-ver": "2017-06-12 16:55:00",
                            "startDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "endDateTime": {
                            "endDateTime-est": "2021-07-31 17:00:00",
                            "endDateTime-ver": "2021-07-31 17:00:00",
                            "endDateTime-cancelled": null,
                            "timeConfidenceLevel": null
                        },
                        "beginLocation": {
                            "roadName": "US-0166",
                            "roadNum": null,
                            "roadDirection": null,
                            "latitude-est": -44.184075,
                            "latitude-ver": -44.184075,
                            "longitude-est": 29.452345,
                            "longitude-ver": 29.452345,
                            "milepost-est": 0.0,
                            "milepost-ver": 0.0,
                            "crossStreet": null
                        },
                        "endLocation": {
                            "roadName": "US-0166",
                            "roadNum": null,
                            "roadDirection": null,
                            "latitude-est": -44.184075,
                            "latitude-ver": -44.184075,
                            "longitude-est": 29.452345,
                            "longitude-ver": 29.452345,
                            "milepost-est": 8.0,
                            "milepost-ver": 8.0,
                            "crossStreet": null
                        },
                        "closedLanes": "all",
                        "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
                        "issuingOrganization": "CQT",
                        "timestampEventCreation": "2017-06-12 17:04:00",
                        "timestampEventUpdate": "2017-06-12 17:04:00"
                    }
                }
            ],
            "valid_row_count": 0,
            "invalid_row_count": 2
        }
    ],
    "valid": false
}
```

### Fixes
After fixing the data, they reveal more errors because earlier some errors were not surfaced because fields are misspelled.

#### Type
```
"severity": "Error",
"code": "type",
"message": "None is not of type '<datatype>'",
```

This type of errors means that `null` was supplied when it expects a specific data type.  `null` wasn't an option according to the schema.  If this data can be optional, the field should be removed as well.  For the first row, we supplied a value for the field, and for the second row, we removed the fields.

#### oneOf
```
"severity": "Error",
"code": "oneOf",
"message": "{'startDateTime-est': '2017-06-12 16:30:00', 'startDateTime-ver': '2017-06-12 16:30:00', 'startDateTime-cancelled': None, 'timeConfidenceLevel': None} is valid under each of {'required': ['startDateTime-ver']}, {'required': ['startDateTime-cancelled']}, {'required': ['startDateTime-est']}",
```

There are several `oneOf` error.  They are very similar.  For this particular case, it means that we can only have one of the fields, and not more than one: `startDateTime-ver`, `startDateTime-cancelled`, `startDateTime-est`.  So the corrective action is choose one of the fields only, and removed everything else.

#### Enum
```
"severity": "Error",
"code": "enum",
"message": "None is not one of ['northbound', 'eastbound', 'southbound', 'westbound']",
```

`enum` error checks the value of the field.  If the value is not one of the choice, it will throw an error like this one.  This one means that `null` was supplied, and that was not a choice.  Corrective action is to supply a value or if the field is optional, the entire field can be removed.

#### AdditionalProperties
```
"severity": "Error",
"code": "additionalProperties",
"message": "Additional properties are not allowed ('roadDirection', 'roadName', 'roadNum' were unexpected)",
"fields": [
    "endLocation"
]
```

`additionalProperties` checks to see if there are fields that were not defined in the schema.  In this case, `endLocation` was given three properties: `roadDirection`, `roadName`, and `roadNum`.  They do not belong in `endLocation`.  The corrective action is to remove them.

## Third Pass
After correcting everything, this time the data will pass.

### Input:
The valid input here.
```json
[
  {
    "identifier": "5220",
    "startDateTime": {
      "startDateTime-ver": "2017-06-12 16:30:00",
      "timeConfidenceLevel": 0.5
    },
    "endDateTime": {
      "endDateTime-ver": "2021-12-31 17:00:00",
      "timeConfidenceLevel": 0.5
    },
    "beginLocation": {
      "roadName": "I-1175",
      "roadNum": "I-1175",
      "roadDirection": "northbound",
      "latitude-ver": -44.350189,
      "longitude-ver": 28.487378,
      "milepost-ver": 45.0,
      "crossStreet": "Washington"
    },
    "endLocation": {
      "latitude-ver": -44.350189,
      "longitude-ver": 28.487378,
      "milepost-ver": 54.0,
      "crossStreet": "Washington"
    },
    "wz_status": "Active",
    "totalLanes": "4",
    "openLanes": "none",
    "closedLanes": "all",
    "closedShoulders": "unknown",
    "workersPresent": true,
    "roadRestrictions": ["no-trucks", "no-parking", "permitted-oversize-loads-prohibited"],
    "description": "Lanes blocked in both directions between mm 45 - 54 from 8am - 5pm each day for road widening work. Expect delays.",
    "issuingOrganization": "CQT",
    "timestampEventCreation": "2017-06-12 16:54:00",
    "timestampEventUpdate": "2017-06-12 16:54:00"
  },
  {
    "identifier": "5222",
    "startDateTime": {
      "startDateTime-ver": "2017-06-12 16:55:00"
    },
    "endDateTime": {
      "endDateTime-ver": "2021-07-31 17:00:00"
    },
    "beginLocation": {
      "roadName": "US-0166",
      "roadDirection": "southbound",
      "latitude-est": -44.184075,
      "longitude-ver": 29.452345,
      "milepost-ver": 0.0
    },
    "endLocation": {
      "latitude-est": -44.184075,
      "longitude-est": 29.452345,
      "milepost-ver": 8.0
    },
    "closedLanes": "all",
    "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
    "issuingOrganization": "CQT",
    "timestampEventCreation": "2017-06-12 17:04:00",
    "timestampEventUpdate": "2017-06-12 17:04:00"
  }
]
```

### Response
The corresponding response with no errors.

```json
{
    "tables": [
        {
            "headers": [],
            "whole_table_errors": [],
            "rows": [
                {
                    "row_number": 0,
                    "errors": [],
                    "data": {
                        "identifier": "5220",
                        "startDateTime": {
                            "startDateTime-ver": "2017-06-12 16:30:00",
                            "timeConfidenceLevel": 0.5
                        },
                        "endDateTime": {
                            "endDateTime-ver": "2021-12-31 17:00:00",
                            "timeConfidenceLevel": 0.5
                        },
                        "beginLocation": {
                            "roadName": "I-1175",
                            "roadNum": "I-1175",
                            "roadDirection": "northbound",
                            "latitude-ver": -44.350189,
                            "longitude-ver": 28.487378,
                            "milepost-ver": 45.0,
                            "crossStreet": "Washington"
                        },
                        "endLocation": {
                            "latitude-ver": -44.350189,
                            "longitude-ver": 28.487378,
                            "milepost-ver": 54.0,
                            "crossStreet": "Washington"
                        },
                        "wz_status": "Active",
                        "totalLanes": "4",
                        "openLanes": "none",
                        "closedLanes": "all",
                        "closedShoulders": "unknown",
                        "workersPresent": true,
                        "roadRestrictions": [
                            "no-trucks",
                            "no-parking",
                            "permitted-oversize-loads-prohibited"
                        ],
                        "description": "Lanes blocked in both directions between mm 45 - 54 from 8am - 5pm each day for road widening work. Expect delays.",
                        "issuingOrganization": "CQT",
                        "timestampEventCreation": "2017-06-12 16:54:00",
                        "timestampEventUpdate": "2017-06-12 16:54:00"
                    }
                },
                {
                    "row_number": 1,
                    "errors": [],
                    "data": {
                        "identifier": "5222",
                        "startDateTime": {
                            "startDateTime-ver": "2017-06-12 16:55:00"
                        },
                        "endDateTime": {
                            "endDateTime-ver": "2021-07-31 17:00:00"
                        },
                        "beginLocation": {
                            "roadName": "US-0166",
                            "roadDirection": "southbound",
                            "latitude-est": -44.184075,
                            "longitude-ver": 29.452345,
                            "milepost-ver": 0.0
                        },
                        "endLocation": {
                            "latitude-est": -44.184075,
                            "longitude-est": 29.452345,
                            "milepost-ver": 8.0
                        },
                        "closedLanes": "all",
                        "description": "Look out for lane blocked between mm 0 - 8 for long-term road-widening project.",
                        "issuingOrganization": "CQT",
                        "timestampEventCreation": "2017-06-12 17:04:00",
                        "timestampEventUpdate": "2017-06-12 17:04:00"
                    }
                }
            ],
            "valid_row_count": 2,
            "invalid_row_count": 0
        }
    ],
    "valid": true
}
```
