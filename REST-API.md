# API

Workzone Data Exchange Validator is available via a RESTful API.

See [[Input]] for details on how to put together the file for validation.  The service currently accepts one `Content-Type`: `application/json`.  `Content-Type` header is required for the request.

See [[Validation Output]] to interpret the response from this request.

## Validate

`POST` to `/data_ingest/api/validate/` to apply your app's validator
to a payload.  This will not save the data submitted, but will provide 
error information.

### Validate JSON data - `Content-Type`: `application/json`

See details on [how to put a JSON Input together](https://github.com/18F/usdot-jpo-ode-workzone-data-exchange/wiki/Input#JSON).

```bash
~$ curl -X POST -H "Content-Type: application/json" -d @test_cases.json https://workzone-validator.app.cloud.gov/data_ingest/api/validate/
```

or, in Python,

```python
url = 'https://workzone-validator.app.cloud.gov/data_ingest/api/validate/'

import requests
import json
with open('test_cases.json') as infile:
    content = json.load(infile)
resp = requests.post(url, json=content)
resp.json()
```