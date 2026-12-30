# **Week 11 – Day 3: Authentication, Authorization, JWT and OAuth Basics**

**Goal:** Understand how APIs verify users and control access using simple definitions and practical e-commerce examples.

## **1. What is Authentication?**

**Definition:** Authentication is the process of verifying the identity of a user or application.

**Example:**

A customer enters an email and password on an e-commerce website.

- Email: `rahul@example.com`
- Password: `TestPassword@123`

The server verifies the credentials. If they are valid, the customer is authenticated.

```plaintext
User → Email + Password → Server
                              |
                       Verify credentials
                              |
                       Login successful
```

## **2. What is Authorization?**

**Definition:** Authorization is the process of checking whether an authenticated user has permission to access a particular resource or perform an operation.

**Example:**

An e-commerce application has two roles:

| User     | Permission                                     |
| -------- | ---------------------------------------------- |
| Customer | View products and place orders                 |
| Admin    | Add products, delete products and manage users |

A customer may successfully log in but cannot delete products because they do not have admin permission.

## **3. Authentication vs Authorization**

| Authentication               | Authorization                        |
| ---------------------------- | ------------------------------------ |
| Verifies user identity       | Checks user permissions              |
| Happens before authorization | Usually happens after authentication |
| Asks: Who are you?           | Asks: What can you access?           |
| Example: Login               | Example: Admin-only access           |

**Easy way to remember:**

- Authentication = Who are you?
- Authorization = What are you allowed to do?

## **4. What is a token?**

**Definition:** A token is a digital credential used to represent authenticated identity or granted access when communicating with an application.

**Example:**

After successful login, the server returns an access token.

```json
{
  "accessToken": "abc123xyz"
}
```

The client sends this token in subsequent API requests:

```http
GET /api/orders
Authorization: Bearer abc123xyz
```

The server validates the token before providing access.

## **5. What is JWT?**

**Definition:** JWT (JSON Web Token) is a compact token format used to securely transmit claims between parties.

**Example:**

After a customer logs in, the server generates a JWT containing claims such as user ID and role.

A JWT generally has three parts:

```plaintext
xxxxx.yyyyy.zzzzz
  |      |      |
Header Payload Signature
```

| Part      | Definition                                    | Example                     |
| --------- | --------------------------------------------- | --------------------------- |
| Header    | Contains token type and signing algorithm     | `alg: HS256`                |
| Payload   | Contains claims about the user                | `userId: 101`               |
| Signature | Helps verify token integrity and authenticity | Generated using signing key |

Example decoded payload:

```json
{
  "userId": 101,
  "email": "rahul@example.com",
  "role": "customer"
}
```

**Important:** JWT payloads are normally encoded, not encrypted. Do not store passwords or sensitive secrets inside them.

## **6. What is an Access Token?**

**Definition:** An access token is a credential used to access protected APIs.

**Example:**

A customer logs in and receives an access token. The customer uses it to retrieve order history.

```http
GET /api/orders
Authorization: Bearer access_token_123
```

## **7. What is a Refresh Token?**

**Definition:** A refresh token is a credential used to obtain a new access token when the existing access token expires, without requiring the user to log in again.

**Example:**

- Access token expires after 15 minutes.
- Refresh token remains valid for a longer period.
- Client sends refresh token to the authentication server.
- Server issues a new access token if the refresh request is valid.

```plaintext
Access Token Expired
         |
         v
Send Refresh Token
         |
         v
Authentication Server
         |
         v
New Access Token
```

Actual token lifetimes depend on application security policies.

## **8. What is OAuth 2.0?**

**Definition:** OAuth 2.0 is an authorization framework that allows an application to obtain limited access to resources on behalf of a user without sharing the user's password with that application.

**Example:**

You visit a shopping application and choose **Login with Google**.

1. Shopping application redirects you to Google.
2. You authenticate with Google.
3. You approve the requested permissions.
4. Google provides an authorization result through the OAuth flow.
5. The shopping application obtains the access it needs.

[Asterisk Update: A Technical Guide to Real-Time AI Integration | by Yusuf Avcı | Call Center Studio | Medium](https://images.openai.com/static-rsc-4/U0nc9Q3bm8Sds2OWIojoEhO2tjBzYgUj7Rm0dk4244RjID_ZlggXFEk0kpsNt57HzUTVPerXiZqAsXK5E8xac5y-wpFIqh1_tcPZ1uIKvTZh2thc7AC3dmSKPiyLysmKZ9Qj23Hr3a3whCJ_hd4-Z6Lna1ZbgIHsIv7eCSJ9_ak?purpose=inline)

[medium.com](https://medium.com/call-center-studio/asterisk-update-a-technical-guide-to-real-time-ai-integration-0ac8b5526158?utm_source=chatgpt.com)

## **9. What is the difference between JWT and OAuth?**

**Definition:**

- JWT is a token format used to represent claims.
- OAuth 2.0 is an authorization framework used to grant limited access.

**Example:**

A company may use OAuth 2.0 to authorize an application and issue an access token formatted as a JWT.

| JWT                            | OAuth 2.0                             |
| ------------------------------ | ------------------------------------- |
| Token format                   | Authorization framework               |
| Defines token structure        | Defines authorization flows           |
| Contains claims                | Defines how access is granted         |
| Can be used as an access token | Can issue JWT or opaque access tokens |

## **10. What is Bearer Token Authentication?**

**Definition:** Bearer authentication is a method where the client sends an access token in the Authorization header to access a protected resource.

**Example:**

```http
GET /api/users/101
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

The server validates the token before processing the request.

## **11. What are 401 and 403 in authentication testing?**

**401 Unauthorized – Definition:** The request lacks valid authentication credentials.

**Example:** A user calls the order API without a valid access token.

Expected response:

```http
401 Unauthorized
```

**403 Forbidden – Definition:** The server understands the request but refuses access because the authenticated user lacks the required permission.

**Example:** A customer tries to access an admin-only API.

Expected response:

```http
403 Forbidden
```

## **12. Authentication testing scenarios for an SDET**

Suppose the application has a login API:

```http
POST /api/login
```

| Test scenario                    | Expected result                         |
| -------------------------------- | --------------------------------------- |
| Valid email and password         | Login successful                        |
| Invalid password                 | Authentication failure                  |
| Invalid email                    | Authentication failure                  |
| Missing password                 | Validation error                        |
| Missing token on protected API   | 401                                     |
| Expired token                    | 401 or documented token-expiry response |
| Invalid token                    | 401                                     |
| Customer accesses admin API      | 403                                     |
| Valid admin accesses admin API   | Access allowed                          |
| Refresh with valid refresh token | New access token                        |

## **13. Today's practical: Generate and use a token**

Let's understand the API flow using a simple example.

**Step 1: Login request**

```http
POST /api/login
Content-Type: application/json
```

Request body:

```json
{
  "email": "rahul@example.com",
  "password": "TestPassword@123"
}
```

**Step 2: Login response**

```json
{
  "accessToken": "sample-access-token-123",
  "tokenType": "Bearer"
}
```

**Step 3: Use access token**

```http
GET /api/orders
Authorization: Bearer sample-access-token-123
```

**Step 4: Validate response**

```json
{
  "orders": [
    {
      "orderId": 1001,
      "status": "PLACED"
    }
  ]
}
```

The API returns the customer's orders if the token is valid and the user is authorized.

**Note:** The token above is illustrative, not a real authentication credential.

## **14. Interview questions and answers**

**Q1. What is authentication?**

Authentication verifies the identity of a user using credentials such as email/password, tokens or other authentication mechanisms.

**Q2. What is authorization?**

Authorization checks whether an authenticated user has permission to access a resource or perform an operation.

**Q3. What is JWT?**

JWT is a compact token format containing claims, typically consisting of a header, payload and signature.

**Q4. What are the three parts of JWT?**

Header, payload and signature.

**Q5. What is an access token?**

An access token is a credential used to access protected APIs.

**Q6. What is a refresh token?**

A refresh token is used to obtain a new access token after the existing access token expires.

**Q7. What is OAuth 2.0?**

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources without sharing the user's password with those applications.

**Q8. Difference between JWT and OAuth?**

JWT is a token format, whereas OAuth 2.0 is an authorization framework. OAuth can use JWT-formatted access tokens.

**Q9. Difference between 401 and 403?**

401 indicates missing or invalid authentication credentials. 403 indicates the authenticated user does not have permission.

**Q10. What is Bearer Token Authentication?**

It is an authentication method where the client sends an access token in the Authorization header using the Bearer scheme.

## **15. Quick revision notes**

| Topic          | Simple definition                         |
| -------------- | ----------------------------------------- |
| Authentication | Verifying user identity                   |
| Authorization  | Checking user permissions                 |
| Token          | Digital credential for access or identity |
| JWT            | Compact token format containing claims    |
| Header         | JWT algorithm and token type              |
| Payload        | JWT claims                                |
| Signature      | Verifies token integrity and authenticity |
| Access token   | Used to access protected APIs             |
| Refresh token  | Used to obtain a new access token         |
| OAuth 2.0      | Authorization framework                   |
| Bearer token   | Token sent in Authorization header        |
| 401            | Missing or invalid authentication         |
| 403            | Access forbidden                          |

## **16. Knowledge assessment**

**Week 11 Day 3 Quiz**

0/6 answered

**1. What does authentication verify?**

User permissions

User identity

Database records

**2. What does authorization check?**

User identity

User permissions

Password format

**3. How many parts does a JWT have?**

Two

Three

Four

**4. What is the main purpose of a refresh token?**

Delete a user

Obtain a new access token

Create a database

**5. What is OAuth 2.0?**

A database

An authorization framework

An HTTP status code

**6. An authenticated customer tries to access an admin-only API. Which response is generally expected?**

200

401

403

Submit answers

**Today's completion checklist**

- Authentication
- Authorization
- JWT
- Access token and refresh token
- OAuth 2.0
- Bearer token
- 401 vs 403
- Token-based API testing

**Next lesson: Week 11 Day 4 – Playwright APIRequestContext, Request Fixture and Automate GET and POST APIs.**
