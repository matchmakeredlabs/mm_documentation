You are tasked to write technical documentation of the exposed API endpoints of MatchMaker Education Labs.

# Guidelines

Each API endpoint's page should contain the following preliminary information:

- Endpoint name
- Short blurb on what the endpoint does
- Table of all endpoints associated with that endpoint name, e.g. GET, POST, PUT, or DELETE

For each associated endpoint, include:
- Endpoint name and how to call it, e.g. GET https://matchmakeredlabs.net/api/users
- Any notes on that endpoint that may or may not be necessary

- For the request, include:
  - Any query or path parameters, if applicable for that endpoint. If they do not exist, specify that that is the case.
  - How to call a request in cURL, JavaScript, or Python

- For the response, include:
  - A table of response parameters
  - An example response JSON object

The documentation found in ./api/identity_perm/users.mdx can be used as a blueprint that follows all of these requirements.