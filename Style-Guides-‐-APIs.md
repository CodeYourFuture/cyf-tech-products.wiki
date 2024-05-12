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

### Apply role-based access control

<details>

<summary>It might sound complicated, but RBAC really just means: be selective about the actions particular kinds of user can take.</summary>

Generally our apps have at least three levels of permission:

- Unauthenticated users can only use a small number of (usually read-only) public endpoints;
- Regular authenticated users can see some additional non-public data and (generally) edit only their own details; and
- Administrative users can see most data within the system and can even edit or delete other users' details.

Always consider the [_principle of least privilege_](https://en.wikipedia.org/wiki/Principle_of_least_privilege) and, although we're fortunate that our users generally do not want to harm the organisation, imagine what they could do if they _did_.

</details>

## 🤔 Consider

## ❌ Don't

### Trust anything the user supplies

<details>

<summary>Although most of the requests to our APIs are formed by our own React-based client applications, it is entirely possible to make requests with Postman, <code>curl</code> or just <code>fetch</code> in the browser console. <strong>Never</strong> rely on client-side validation alone.</summary>

Ensure any content in the request payload is validated (checking e.g. property names; value types; string lengths and formats) on the server, and do not just take the `req.body` and dump it into the database.

One thing we _can_ trust is the authentication principal, conventionally exposed as the `req.user` in Express apps; JWTs and cookies are signed server-side and can therefore be validated to ensure the content has not been tampered with.

</details>

## 📚 Resources

- 📖 [Zalando RESTful API and Event Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
- 📖 [OpenAPI](https://www.openapis.org/)
- 📖 [Choosing an HTTP Status Code — Stop Making It Hard](https://www.codetinkerer.com/2015/12/04/choosing-an-http-status-code.html)
- 📖 [Representational State Transfer (REST)](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) - the original definition
- 📖 [JSONPatch](https://jsonpatch.com/) - a structured way to represent resource changes in a `PATCH` request
- 📖 [Serving \[GraphQL\] over HTTP](https://graphql.org/learn/serving-over-http/) - an non-RESTful API also provided over HTTP, for contrast