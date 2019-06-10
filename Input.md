When using validation service, the `/data-ingest/validate` endpoint requires a `POST` body.  This body can only be in JSON format (`Content-Type`: `application/json`) at this point.  HTTP `Content-Type` header is needed when sending the `POST` request.

## JSON
The data will be an array of a single object.  This can be saved in a file, and then pass to the endpoint for validation.  See [[REST API]] for details on how to do a POST request with this data.

### Sample JSON POST body with valid data (the response will have no errors)
```json
placeholder
```
### Sample JSON POST body with invalid data (the response will have errors)
```json
placeholder
```

See [[REST API]] to understand how to put together a HTTP POST request.  And see [[Validation Output]] to understand the response using these inputs.