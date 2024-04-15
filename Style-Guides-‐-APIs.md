## 📋 Description

An API (Application Programming Interface) generally defines a way for two programs to talk to each other, but in web product development most commonly refers to an HTTP REST API. In this model the client sends an HTTP request, and the server replies with a corresponding response.

- **Request** - has a method, a path (possibly with path parameters, usually the ID of a specific resource), and sometimes additional content in the form of one or both of:
    - search/query parameters in the URL, usually filtering on a request to read many resources; and
    - content in the body of the request, usually a description of a specific resource (or update to apply to one)
- **Response** - has a status code and usually additional content in the body of the response

This generally maps to CRUD operations for managing resources within our system as follows:

| Operation | Method | Path/Endpoint | Request body | Success status code | Response body |
|---|---|---|---|---|---|
| Create | `POST` | `/{name}` | Resource (excluding ID, as it's not yet known) | 201 Created | Resource (now including ID!) |
| Read many | `GET` | `/{name}` | _N/A_ | 200 OK | Array of resources |
| Read one | `GET` | `/{name}/{id}` | _N/A_ | 200 OK | Resource |
| Update | `PATCH`/`PUT` | `/{name}/{id}` | Updated resource (`PUT`) or description of update (`PATCH`) | 200 OK | Updated resource |
| Delete | `DELETE` | `/{name}/{id}` | _N/A_ | 204 No Content | _N/A_ |

## ✅ Do

### Follow the conventions

<details>

<summary>Sticking to the above commonly-used abstractions means the API will be intuitive to anyone familiar with them.</summary>

Sometimes we may want to depart from these patterns, as they aren't always a good fit for more complex interactions, but we should be careful to keep our API surface as consistent as possible even where it isn't strictly RESTful.

</details>

### Document the API

<details>
<summary>Sticking to the RESTful conventions can generally make it clear how a consumer should use the endpoints our APIs expose, but it's a lot easier for client developers to find the relevant endpoint and understand the parameters (especially when there are search/query parameters or a request body) and handle the response if there's an explicit description.</summary>

Many of our apps have an OpenAPI/"Swagger" description of the API that can be used to render interactive documentation (e.g. [Class Planner](https://classplanner.staging.codeyourfuture.io/docs/) and the [CYF API
](https://cyf-api.staging.codeyourfuture.io/docs/)).
</details>

### Use appropriate status codes

<details>
<summary>HTTP response status codes split into various cases (commonly: 2xx success, 4xx request problem and 5xx server problem), but being aware of and using the full range can allow clients to discriminate different types of problem.</summary>

Common RESTful conventions include:

- Success
   - `GET`/`PUT`/`PATCH` -> **200 OK** (response body is the read/updated resource)
   - `POST` -> **201 Created** (response body is the created resource)
   - `DELETE` -> **204 No Content** (no response body as the resource is now gone)
- Client failure
   - Resource ID in path parameter was not found -> **404 Not Found**
   - Something else was wrong with the request -> **400 Bad Request**
- Server failure
   - Something unexpected went wrong -> **500 Internal Server Error** (full error should be logged for debugging, but not generally sent to the client)

[This flowchart](https://www.codetinkerer.com/2015/12/04/choosing-an-http-status-code.html) can help with selecting appropriate response codes for particular cases.

</details>

## 🤔 Consider

## ❌ Don't

## 📚 Resources

- 📖 [OpenAPI](https://www.openapis.org/)
- 📖 [Choosing an HTTP Status Code — Stop Making It Hard](https://www.codetinkerer.com/2015/12/04/choosing-an-http-status-code.html)
- 📖 [Representational State Transfer (REST)](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) - the original definition
- 📖 [JSONPatch](https://jsonpatch.com/) - a structured way to represent resource changes in a `PATCH` request
- 📖 [Serving \[GraphQL\] over HTTP](https://graphql.org/learn/serving-over-http/) - an non-RESTful API also provided over HTTP, for contrast