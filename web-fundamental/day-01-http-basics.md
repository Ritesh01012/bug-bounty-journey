# Day 1 — HTTP Fundamentals

## What is HTTP?
HTTP is a protocol used for communication between
a web client and a server.

## Request
A request is sent by the browser to the server.

Main components:
- Method
- Path
- Headers
- Body (optional)

## Response
The server sends a response to the client.

Main components:
- Status code
- Headers
- Body

## HTTP Methods
- GET: Retrieve information
- POST: Submit information
- PUT: Create or replace
- PATCH: Partial update
- DELETE: Delete resource

## Status Codes
- 200: OK
- 301/302: Redirect
- 401: Authentication required/failed
- 403: Forbidden
- 404: Not Found
- 500: Server error

## Practical Lab
Tool: Chrome Dev Tools
Tab: Network

Observations:
- Main page method:
- Main page status:
- Main page content type:
- CSS/JS request:
- Image request:

## Key Learning
#Practical Observations
- Main page request method: GET
- Observed status code: 304 not Modified 
- Content-Type: not observed 
- css request: Inspeccted
- javaScript request: observed 2 requests

# Undersanding 304 
Http 304 not modified is acching-related responed.
It indicates that the cached resource can be reused 
rather than downloaded again.

It is not a server error.

# lesson Learned
-Http status codes must be interpreted correctly.
-A successful response dose not prove authorization is correct.
-Browser Network tools help identify and understand requests.
-Content-Type should be checked in the response headers.
-A successful response dose not prove authorization is correct.
-Browser Network tools help identify and understand requests.
-Content-Type should be checked in the response headers.
