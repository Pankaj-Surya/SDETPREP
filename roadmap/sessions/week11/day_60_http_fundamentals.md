# **Week 11 – Day 2: HTTP Methods, Status Codes, Headers, Query Parameters and Path Parameters**

**Goal:** Understand the most important HTTP concepts used in API testing with simple definitions and practical e-commerce examples.

## **1. What is HTTP?**

**Definition:** HTTP (Hypertext Transfer Protocol) is a communication protocol used by clients and servers to exchange information over a network.

**Example:** When you search for products on an e-commerce website, the browser sends an HTTP request to the backend, and the backend returns product information.

## **2. What is HTTPS?**

**Definition:** HTTPS is the secure version of HTTP. It uses TLS encryption to protect communication between the client and server.

**Example:** When a customer logs in, HTTPS helps protect the email and password while they travel between the browser and server.

```plaintext
HTTP  → Communication without TLS encryption
HTTPS → Communication protected using TLS
```

## **3. What are HTTP methods?**

**Definition:** HTTP methods specify what action the client wants to perform on a server resource.

| Method  | Simple definition                                   | Example                               |
| ------- | --------------------------------------------------- | ------------------------------------- |
| GET     | Retrieve data                                       | Get all products                      |
| POST    | Create a resource or submit data for processing     | Create a customer                     |
| PUT     | Replace a resource                                  | Replace customer details              |
| PATCH   | Partially update a resource                         | Update customer email                 |
| DELETE  | Delete a resource                                   | Delete a customer                     |
| HEAD    | Retrieve response headers without the response body | Check product endpoint metadata       |
| OPTIONS | Discover supported communication methods            | Check allowed methods for an endpoint |

**Example:**

```http
GET    /api/products
POST   /api/users
PUT    /api/users/101
PATCH  /api/users/101
DELETE /api/users/101
```

## **4. What is the difference between PUT and PATCH?**

**PUT definition:** Replaces the resource with the supplied representation.

**PATCH definition:** Updates only selected fields of a resource.

**Example:**

Existing customer:

```json
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com",
  "city": "Mumbai"
}
```

PUT request:

```http
PUT /api/users/101
```

```json
{
  "name": "Rahul Sharma",
  "email": "rahul.sharma@example.com",
  "city": "Pune"
}
```

PATCH request:

```http
PATCH /api/users/101
```

```json
{
  "city": "Pune"
}
```

PUT generally replaces the resource representation, while PATCH changes selected fields. The exact behavior depends on the API contract.

## **5. What is an HTTP status code?**

**Definition:** An HTTP status code is a three-digit number returned by the server to indicate the result of a request.

### **Important status codes**

| Status code | Meaning                | Example                                 |
| ----------- | ---------------------- | --------------------------------------- |
| 200         | OK                     | Products retrieved successfully         |
| 201         | Created                | Customer registered successfully        |
| 202         | Accepted               | Order processing accepted               |
| 204         | No Content             | Customer deleted successfully           |
| 301         | Moved Permanently      | Resource permanently redirected         |
| 302         | Found                  | Temporary redirect                      |
| 400         | Bad Request            | Invalid request data                    |
| 401         | Unauthorized           | Missing or invalid authentication       |
| 403         | Forbidden              | User does not have permission           |
| 404         | Not Found              | Product does not exist                  |
| 405         | Method Not Allowed     | GET used when endpoint only allows POST |
| 409         | Conflict               | Duplicate email registration            |
| 415         | Unsupported Media Type | Unsupported request content type        |
| 422         | Unprocessable Content  | Request violates business validation    |
| 429         | Too Many Requests      | Too many API requests                   |
| 500         | Internal Server Error  | Unexpected server error                 |
| 502         | Bad Gateway            | Invalid response from upstream server   |
| 503         | Service Unavailable    | Server temporarily unavailable          |
| 504         | Gateway Timeout        | Upstream server did not respond in time |

### **Status code categories**

| Range | Category      | Meaning                       |
| ----- | ------------- | ----------------------------- |
| 1xx   | Informational | Request information           |
| 2xx   | Success       | Request successful            |
| 3xx   | Redirection   | Further action or redirection |
| 4xx   | Client error  | Problem with the request      |
| 5xx   | Server error  | Server-side problem           |

**Example:** If you request a product that doesn't exist:

```http
GET /api/products/99999
```

Expected response:

```http
404 Not Found
```

## **6. What are HTTP headers?**

**Definition:** HTTP headers are key-value pairs that provide additional information about an HTTP request or response.

**Example:**

```http
POST /api/users
Content-Type: application/json
Accept: application/json
Authorization: Bearer abc123
```

| Header        | Definition                        | Example             |
| ------------- | --------------------------------- | ------------------- |
| Content-Type  | Format of request body            | `application/json`  |
| Accept        | Format client expects in response | `application/json`  |
| Authorization | Authentication credentials        | `Bearer token123`   |
| User-Agent    | Information about the client      | Browser information |
| Cache-Control | Caching instructions              | `no-cache`          |

**Practical example:** When creating a customer, `Content-Type: application/json` tells the server that the request body contains JSON data.

## **7. What is a request body?**

**Definition:** A request body contains the data sent by the client to the server, usually for operations such as creating or updating resources.

**Example:**

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "city": "Mumbai"
}
```

The JSON object is the request body.

## **8. What is a query parameter?**

**Definition:** A query parameter is additional information passed in the URL after `?`, generally used to filter, sort or paginate data.

**Example:**

```http
GET /api/products?category=laptop&sort=price
```

Here:

- `category=laptop` filters laptops.
- `sort=price` sorts products by price.

Multiple query parameters are separated using `&`.

## **9. What is a path parameter?**

**Definition:** A path parameter is a value included directly in the URL path to identify a specific resource.

**Example:**

```http
GET /api/products/101
```

Here, `101` is the product ID and is the path parameter.

### **Query parameter vs path parameter**

| Path parameter                 | Query parameter                    |
| ------------------------------ | ---------------------------------- |
| Identifies a specific resource | Filters or modifies the result set |
| Part of URL path               | Comes after `?`                    |
| `/products/101`                | `/products?category=laptop`        |

**Easy way to remember:**

- Path parameter: Which product?
- Query parameter: Which products should I filter?

## **10. What is the difference between request headers and response headers?**

**Definition:**

- Request headers provide information sent by the client.
- Response headers provide information sent by the server.

**Example:**

Request:

```http
GET /api/products
Accept: application/json
Authorization: Bearer token123
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600
```

## **11. Practical API request examples**

| Scenario             | Method and URL        | Expected status |
| -------------------- | --------------------- | --------------- |
| Get all products     | `GET /products`       | 200             |
| Get product by ID    | `GET /products/101`   | 200             |
| Create customer      | `POST /users`         | 201             |
| Replace customer     | `PUT /users/101`      | 200             |
| Update customer city | `PATCH /users/101`    | 200             |
| Delete customer      | `DELETE /users/101`   | 204             |
| Get missing product  | `GET /products/99999` | 404             |

These are common expected results; actual status codes depend on the API contract.

## **12. Interview questions and answers**

**Q1. What are HTTP methods?**

HTTP methods define the action a client wants to perform on a server resource, such as retrieving, creating, updating or deleting data.

**Q2. Difference between GET and POST?**

GET retrieves data from the server, while POST commonly submits data to create a resource or trigger processing.

**Q3. Difference between PUT and PATCH?**

PUT generally replaces a resource, while PATCH updates selected fields.

**Q4. What is an HTTP status code?**

It is a three-digit code returned by the server to indicate the result of an HTTP request.

**Q5. Difference between 401 and 403?**

401 means valid authentication credentials are missing or not accepted. 403 means the server understood the request but refuses access.

**Q6. Difference between 400 and 404?**

400 indicates a bad or invalid request. 404 means the requested resource was not found.

**Q7. What are HTTP headers?**

Headers are key-value pairs that provide additional information about requests and responses, such as content type and authentication.

**Q8. Difference between query and path parameters?**

Path parameters identify a particular resource, while query parameters are generally used for filtering, sorting and pagination.

**Q9. What is Content-Type?**

Content-Type tells the server the format of the request body, such as `application/json`.

**Q10. What is HTTPS?**

HTTPS is HTTP secured using TLS encryption to protect communication between the client and server.

## **13. Quick revision notes**

| Topic           | Remember                                |
| --------------- | --------------------------------------- |
| HTTP            | Communication protocol                  |
| HTTPS           | HTTP secured using TLS                  |
| GET             | Retrieve data                           |
| POST            | Create or submit data                   |
| PUT             | Replace resource                        |
| PATCH           | Partially update resource               |
| DELETE          | Delete resource                         |
| 200             | OK                                      |
| 201             | Created                                 |
| 204             | No Content                              |
| 400             | Bad Request                             |
| 401             | Authentication required or invalid      |
| 403             | Forbidden                               |
| 404             | Not Found                               |
| 500             | Internal Server Error                   |
| Headers         | Additional request/response information |
| Request body    | Data sent to server                     |
| Query parameter | Filter, sort or paginate                |
| Path parameter  | Identify a resource                     |

## **14. Knowledge assessment**

**Week 11 Day 2 Quiz**

0/6 answered

**1. Which method is commonly used to retrieve products?**

POST

GET

DELETE

**2. Which status code indicates successful resource creation?**

200

201

404

**3. Which status code indicates missing or invalid authentication?**

401

403

500

**4. Which URL contains a query parameter?**

/products/101

/products?category=laptop

/users/101

**5. What does Content-Type specify?**

Response time

Request body format

User permissions

**6. Which method is generally used to partially update a resource?**

PUT

PATCH

GET

Submit answers

**Next lesson: Week 11 Day 3 – Authentication, Authorization, JWT and OAuth Basics.**
