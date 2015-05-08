Make multiple API calls in one request.

Protocol | Method
-------- | ------
HTTP     | POST

## Arguments
### requests
An array of objects formated as a JSON string, with the following properites.
- method_version - The version of the API request
- api_method - The API method to call
- params - The parameters of the API method.

## Response
An array of the response for each request. Each entry is an object with a body object and headers array.
