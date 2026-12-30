# **Week 11 – Day 1: API Fundamentals, REST and Client-Server Architecture**

**Goal:** Understand API fundamentals with simple definitions and practical e-commerce examples.

## **1. What is an API?**

**Definition:** API (Application Programming Interface) is a way for two software applications to communicate with each other.

**Example:**

When you open Amazon and search for a laptop:

1. You enter Laptop in the search box.
2. The frontend sends a request to the backend through an API.
3. The backend retrieves matching products.
4. The backend sends product information back.
5. The frontend displays the products.

```plaintext
User → Website → API → Backend → Database
                  ← Response ←
```

## **2. Why do we need APIs?**

**Definition:** APIs allow different applications or components to exchange data and perform operations.

**Example:**

An e-commerce application uses APIs for:

| Feature        | API responsibility        |
| -------------- | ------------------------- |
| Login          | Validate user credentials |
| Registration   | Create customer account   |
| Product search | Retrieve products         |
| Add to cart    | Add product to cart       |
| Place order    | Create customer order     |
| Payment        | Process payment           |
| Order tracking | Retrieve order status     |

## **3. What is client-server architecture?**

**Definition:** Client-server architecture is a model where the client sends requests and the server processes them and returns responses.

**Example:**

When you click Login:

- Client: Sends email and password.
- Server: Validates credentials.
- Database: Stores or retrieves customer information.
- Server: Returns login success or failure.
- Client: Displays the result.

```plaintext
+------------------+
| Client (Browser) |
+------------------+
         |
         | Request
         v
+------------------+
| Backend Server   |
+------------------+
         |
         v
+------------------+
| Database         |
+------------------+
         |
         v
   Server Response
         |
         v
      Client
```

## **4. What is a client?**

**Definition:** A client is an application that sends requests to a server to access information or services.

**Examples:**

- Chrome browser
- Android application
- iPhone application
- Desktop application

**E-commerce example:** When you search for a mobile phone on a shopping website, the website acts as the client.

## **5. What is a server?**

**Definition:** A server is a system that receives client requests, processes business logic and returns responses.

**Example:** When a customer logs in, the server validates the email and password and returns the login result.

## **6. What is a database?**

**Definition:** A database is an organized collection of data used to store and retrieve application information.

**Example:**

An e-commerce database stores:

| Table    | Information            |
| -------- | ---------------------- |
| Users    | Customer details       |
| Products | Product name and price |
| Orders   | Customer orders        |
| Payments | Payment information    |
| Cart     | Shopping cart items    |

## **7. What is REST API?**

**Definition:** REST (Representational State Transfer) is an architectural style used to design APIs that communicate through resources and standard HTTP methods.

**Example:**

An e-commerce application may expose these REST endpoints:

| Operation       | Endpoint            |
| --------------- | ------------------- |
| Get products    | `GET /products`     |
| Get one product | `GET /products/101` |
| Create user     | `POST /users`       |
| Update user     | `PUT /users/101`    |
| Delete user     | `DELETE /users/101` |

## **8. What are REST principles?**

REST commonly follows these principles:

| Principle         | Simple definition                                           | Example                                      |
| ----------------- | ----------------------------------------------------------- | -------------------------------------------- |
| Client-server     | Client and server have separate responsibilities            | Website communicates with backend            |
| Statelessness     | Each request carries the information required to process it | API request includes an authentication token |
| Uniform interface | Consistent way of accessing resources                       | Use `/users/101` to access a user            |
| Cacheability      | Responses can specify whether they can be cached            | Product catalogue response can be cached     |
| Layered system    | Communication can pass through multiple layers              | Client → API Gateway → Backend               |
| Resource-based    | APIs expose resources                                       | Users, products and orders                   |

## **9. What is an API endpoint?**

**Definition:** An API endpoint is a specific URL used to access an API resource or perform an operation.

**Example:**

```plaintext
https://api.shop.com/users/101
```

Breakdown:

| Part           | Meaning     |
| -------------- | ----------- |
| `https`        | Protocol    |
| `api.shop.com` | Domain/host |
| `/users`       | Resource    |
| `/101`         | User ID     |

## **10. What is a base URL?**

**Definition:** A base URL is the common starting URL used for API requests.

**Example:**

```plaintext
Base URL:
https://api.shop.com

Endpoint:
/users/101

Complete URL:
https://api.shop.com/users/101
```

## **11. What is an API request?**

**Definition:** An API request is a message sent by a client to a server to perform an operation or retrieve information.

**Example:**

```http
GET https://api.shop.com/products
```

This request asks the server to return the available products.

## **12. What is an API response?**

**Definition:** An API response is the message returned by the server after processing a client request.

**Example:**

Request:

```http
GET /products/101
```

Response:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 55000,
  "availability": "In Stock"
}
```

The server returns the requested product information.

## **13. What is REST vs SOAP?**

**Definition:**

- REST is an architectural style used to design APIs.
- SOAP is a protocol that defines structured messaging rules, typically using XML.

**Example:**

REST request:

```http
GET /api/users/101
```

SOAP message:

```xml
<soap:Envelope>
  <soap:Body>
    <GetUser>
      <UserId>101</UserId>
    </GetUser>
  </soap:Body>
</soap:Envelope>
```

| REST                          | SOAP                              |
| ----------------------------- | --------------------------------- |
| Architectural style           | Protocol                          |
| Commonly uses JSON            | Uses XML messages                 |
| Generally lightweight         | More formal messaging structure   |
| Common in web and mobile APIs | Common in enterprise integrations |

## **14. What is API testing?**

**Definition:** API testing is the process of validating API functionality, requests, responses, data and business logic without depending on the user interface.

**Example:**

Suppose we have an API:

```http
GET /api/products/101
```

Test scenarios:

| Scenario             | Expected result             |
| -------------------- | --------------------------- |
| Valid product ID     | Return product details      |
| Invalid product ID   | Return appropriate error    |
| Verify product price | Correct price               |
| Verify product name  | Correct name                |
| Product unavailable  | Correct availability status |
| Invalid request      | Appropriate error response  |

## **15. UI testing vs API testing**

**Definition:**

- UI testing validates application functionality through the user interface.
- API testing validates backend functionality directly through API requests and responses.

**Example: Login functionality**

| UI testing       | API testing                   |
| ---------------- | ----------------------------- |
| Open browser     | Send API request              |
| Enter email      | Pass email in request body    |
| Enter password   | Pass password in request body |
| Click Login      | Send POST request             |
| Verify dashboard | Validate response             |

## **16. Identify API methods – Today's practical**

Choose the correct HTTP method for each operation.

| Scenario                   | Answer |
| -------------------------- | ------ |
| Retrieve all products      | GET    |
| Retrieve one product       | GET    |
| Create a new customer      | POST   |
| Create an order            | POST   |
| Replace customer details   | PUT    |
| Update only customer email | PATCH  |
| Delete a customer          | DELETE |
| Retrieve order history     | GET    |
| Add an item to cart        | POST   |
| Remove an item from cart   | DELETE |

## **17. Interview questions and answers**

**Q1. What is an API?**

An API is an interface that allows two software applications to communicate and exchange data.

**Q2. What is REST API?**

REST is an architectural style used to design APIs. It uses resources, URLs and HTTP methods for communication.

**Q3. What is client-server architecture?**

It is a model where the client sends requests and the server processes them and returns responses.

**Q4. What is an API endpoint?**

An endpoint is a specific URL used to access an API resource or operation.

**Q5. What is statelessness in REST?**

Statelessness means each request contains the required information to process it. The server does not rely on stored client session context.

**Q6. Why is API testing important?**

API testing helps validate backend functionality, business logic, data correctness and error handling independently of the UI.

**Q7. What is the difference between REST and SOAP?**

REST is an architectural style, whereas SOAP is a protocol. REST commonly uses JSON, while SOAP uses XML-based messages.

**Q8. Can we test APIs without UI?**

Yes. We can use Postman, curl or Playwright API testing to send requests and validate responses without opening a browser.

## **18. Quick revision notes**

| Topic         | One-line definition                          |
| ------------- | -------------------------------------------- |
| API           | Communication interface between applications |
| Client        | Application that sends requests              |
| Server        | Application that processes requests          |
| Database      | Stores application information               |
| REST          | Architectural style for designing APIs       |
| Endpoint      | URL used to access an API                    |
| Base URL      | Common starting URL for API requests         |
| Request       | Message sent to server                       |
| Response      | Message returned by server                   |
| Statelessness | Each request carries required context        |
| API testing   | Validating backend functionality             |
| SOAP          | XML-based messaging protocol                 |

**Today's completion checklist**

- Understand API fundamentals.
- Understand client-server architecture.
- Understand REST API and its principles.
- Understand endpoints and base URLs.
- Understand API requests and responses.
- Understand REST vs SOAP.
- Identify common HTTP methods.

**Next lesson: Week 11 Day 2 – HTTP Methods, Status Codes, Headers, Query Parameters and Path Parameters.**

I'll keep the upcoming lessons in this format: **simple definition + one good practical example per topic**, followed by interview questions and quick revision notes.
