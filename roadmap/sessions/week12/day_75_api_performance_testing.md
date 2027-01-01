# **Week 12 – Day 5: API Performance Testing**

**Today's goal:** Understand how to test API performance, measure response time, throughput, latency, concurrency and identify performance bottlenecks.

We will use our e-commerce application and learn practical examples from an SDET interview perspective.

## **1. What is API Performance Testing?**

**Simple definition:** API performance testing checks how well an API performs under different workloads, including how quickly it responds and how reliably it handles multiple users.

Example:

An e-commerce application has an API:

```http
GET /api/products
```

Under normal conditions, it responds in 200 milliseconds.

But during a major sale, thousands of users access the same API.

Now the response time increases to 5 seconds.

Performance testing helps us identify such problems before production.

### **Why do we perform API performance testing?**

- Check API response time.
- Identify performance bottlenecks.
- Verify how many requests the API can handle.
- Test behavior under high traffic.
- Identify server and database resource issues.
- Ensure the application remains stable under load.

## **2. Important performance testing metrics**

These metrics are very important for SDET interviews.

### **A. Response Time**

**Simple definition:** Total time taken by the server to process a request and return a response, as observed by the client.

Example:

```plaintext
Request sent:  10:00:00.000
Response received: 10:00:00.250

Response time = 250 milliseconds
```

Lower response time generally means a faster API.

### **B. Latency**

**Simple definition:** The delay experienced before a request starts receiving a response.

Latency can include network delay and server-side waiting time, depending on how it is measured.

Example:

A client sends a request, but it takes 100 ms before the first response data arrives.

That delay contributes to latency.

### **C. Throughput**

**Simple definition:** The number of requests an API successfully processes in a given period.

Usually measured in:

- Requests per second (RPS).
- Transactions per second (TPS).

Example:

```plaintext
API processes 1,000 requests in 10 seconds.

Throughput = 100 requests/second
```

### **D. Concurrent Users**

**Simple definition:** Number of users or virtual users performing operations at the same time.

Example:

During a sale, 5,000 users access the e-commerce application simultaneously.

### **E. Error Rate**

**Simple definition:** Percentage of requests that fail during a performance test.

Formula:

\\[ \text{Error Rate} = \frac{\text{Failed Requests}}{\text{Total Requests}}\times100 \\]

Example:

- Total requests = 10,000.
- Failed requests = 200.

\\[ \text{Error Rate} = 2\\% \\]

### **F. Percentiles: P50, P90, P95 and P99**

These are particularly important in interviews.

Percentiles describe the distribution of response times.

| Metric | Meaning                                    |
| ------ | ------------------------------------------ |
| P50    | 50% of requests completed within this time |
| P90    | 90% of requests completed within this time |
| P95    | 95% of requests completed within this time |
| P99    | 99% of requests completed within this time |

Example:

**API response-time distribution**

P50

**100 ms**

P90

**250 ms**

P95

**400 ms**

P99

**900 ms**

Illustrative response-time measurements, not actual benchmark results.

**How to explain P95 in an interview:**

If P95 response time is 400 ms, it means 95% of requests completed within 400 ms, while the remaining 5% took longer.

Why is P95 important?

Average response time can hide slow requests. P95 and P99 help identify the experience of slower requests.

## **3. Types of Performance Testing**

There are five important types you should understand.

### **A. Load Testing**

**Simple definition:** Checks how an application performs under expected or normal peak traffic.

Example:

An e-commerce application normally handles 1,000 concurrent users.

We simulate 1,000 users and verify:

- Response time.
- Throughput.
- Error rate.
- Server stability.

### **B. Stress Testing**

**Simple definition:** Tests an application beyond its expected capacity to identify its breaking point.

Example:

```plaintext
1,000 users → Stable
2,000 users → Stable
5,000 users → Slow
8,000 users → Errors
```

We want to understand how the system behaves when overloaded.

### **C. Spike Testing**

**Simple definition:** Tests how an application handles a sudden increase or decrease in traffic.

Example:

```plaintext
Normal traffic: 500 users
Sudden spike:   10,000 users
```

Real-world example: A flash sale starts and thousands of users arrive suddenly.

### **D. Endurance / Soak Testing**

**Simple definition:** Tests whether an application remains stable under sustained load for an extended period.

Example:

Run 1,000 concurrent users for 8 hours.

Look for:

- Memory leaks.
- Increasing response time.
- Resource exhaustion.
- Connection leaks.
- Gradual performance degradation.

### **E. Volume Testing**

**Simple definition:** Tests how an application performs when handling a large volume of data.

Example:

- Database contains 10 million products.
- API searches products.
- We verify query performance and response time.

### **Quick comparison**

| Testing type | Main purpose             |
| ------------ | ------------------------ |
| Load         | Expected traffic         |
| Stress       | Beyond expected capacity |
| Spike        | Sudden traffic increase  |
| Soak         | Long-duration stability  |
| Volume       | Large data volume        |

## **4. Popular API performance testing tools**

As an SDET, you should know these tools and when to use them.

[JMeter - Opsera](https://images.openai.com/static-rsc-4/iF0hXaiY7nYUCd0kMlyEYbzm6tbn_rAxM8O9GZHSqHhwV7Tn0iv_PFP8D2xwBgRpN467NCbskDExELXci0OYCX8mHIDlc3GilWbHSOCROJQX93syrjkeKB7BEEl9I01bhte_P639d_QwbluMw7Dj8oAxHSy-mGZ6F805gJhcZgY?purpose=inline)

**Apache JMeter**

- Open-source performance testing tool.
- Supports HTTP, APIs and other protocols.
- Provides graphical test-plan creation.
- Useful for load and stress testing.

  [Official website](https://jmeter.apache.org/?utm_source=chatgpt.com)

[File:K6-load-testing-tool-logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/wp0EljWjHSw9jfQL-q7EpqlQ30-OVAe_YBPQC3ytvXU3TKVBOcxMr9CjjyyNX6bleeoMomT9aepL3ItOrMJLtERBrh6HSlwmWEw_dI8ExAgZQ3U3K3sdAcK5Krxw-QwiKtEYMBMlylSPrKAc9YkPd_pQymh1VqU89KI3imDc0fQ?purpose=inline)

**k6**

- Developer-friendly performance testing.
- Uses JavaScript for test scripts.
- Supports HTTP API load testing.
- Useful for CI/CD integration.

  [Official documentation](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com)

[Gatling | Website Performance Testing | by Janit Bidhan | Medium](https://images.openai.com/static-rsc-4/gb2Qyljs5s3yOL91UNW0OcacpYOAhx8E2rD_qnvej3u8qQYBJ9iHS7gE_cT0PlXAXQ79tiWS5VlrdgyPtwWpn0LDulOlXMSEGxrwYYxAiyPEsBvtHxYttYhoIqZSf5Ye_TOAAkxZOF77rw9R4_zlswX8CPQmSk1TdcwwRXpYyXs?purpose=inline)

**Gatling**

- Code-based performance testing.
- Supports HTTP and API testing.
- Useful for high-load scenarios.

  [Official website](https://gatling.io/?utm_source=chatgpt.com)

[API Testing for DummyJSON Endpoints using Postman - DEV Community](https://images.openai.com/static-rsc-4/DxUFwVQCUCTCszvAtiFXqxke6yjArcv0ftSV8D17KZsoKP6UkrkLT30fqls6O0w7VUCFQqLK19Nhuu6gE-JpWZ3EazkxvBNmiW9iv3Rm7lMlkcIXELXzx4isgYZt_7SGhKrqFIev1abiWkti8tW3k_zK9ugb3HV7RrcswrXESng?purpose=inline)

**Postman**

- Primarily used for API development and functional testing.
- Useful for basic response-time checks.
- Not my first choice for serious large-scale load testing.

  [Official website](https://www.postman.com/?utm_source=chatgpt.com)

### **Which tool should you learn?**

For your SDET preparation, I recommend starting with **k6** because its JavaScript-based scripting is approachable alongside your Playwright TypeScript preparation.

Learn JMeter basics as well because it is widely used in performance-testing environments.

**Important distinction:**

- Playwright: Browser automation and functional API testing.
- k6 / JMeter: Dedicated performance and load testing.

Playwright can measure an individual API request's duration, but it is not designed to generate large-scale load.

## **5. Practical: API performance testing using k6**

Let's test our e-commerce product API.

Endpoint:

```http
GET /api/products
```

### **Step 1: Install k6**

Official installation instructions:

[Install k6](https://grafana.com/docs/k6/latest/set-up/install-k6/?utm_source=chatgpt.com)

### **Step 2: Create a test file**

Create a file named:

`product-performance.js`

### **Step 3: Write a basic k6 test**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,
  duration: '30s',
};

export default function () {
  const response = http.get('https://test-api.example.com/api/products');

  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time below 500ms': (r) => r.timings.duration < 500,
  });

  sleep(1);
}
```

**Understanding the code:**

| Code                 | Meaning                                |
| -------------------- | -------------------------------------- |
| `vus: 10`            | Run 10 virtual users                   |
| `duration: '30s'`    | Run for 30 seconds                     |
| `http.get()`         | Send an HTTP GET request               |
| `check()`            | Validate response conditions           |
| `r.status === 200`   | Verify successful HTTP response        |
| `r.timings.duration` | Total request duration in milliseconds |
| `sleep(1)`           | Wait one second before next iteration  |

### **Step 4: Execute the test**

```bash
k6 run product-performance.js
```

k6 generates a summary containing information such as:

- Total requests.
- Requests per second.
- Average response time.
- P90 and P95 response time.
- Failed request percentage.
- Virtual users.

### **Step 5: Add performance thresholds**

This is an important interview concept.

A test should not simply execute requests. It should also define acceptable performance criteria.

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 10,
  duration: '30s',

  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const response = http.get('https://test-api.example.com/api/products');

  check(response, {
    'status is 200': (r) => r.status === 200,
  });
}
```

**Understanding thresholds:**

```javascript
http_req_duration: ['p(95)<500']
```

Means 95% of HTTP requests should complete in less than 500 ms.

```javascript
http_req_failed: ['rate<0.01']
```

Means the failed HTTP request rate should remain below 1%.

These are illustrative targets. Actual thresholds should come from the application's performance requirements or service-level objectives (SLOs).

## **6. How to design a realistic load test**

Imagine an e-commerce application during a major sale.

We have these APIs:

| API                   | Business operation  |
| --------------------- | ------------------- |
| GET /api/products     | Browse products     |
| GET /api/products/101 | View product        |
| POST /api/cart        | Add product to cart |
| POST /api/orders      | Place order         |
| POST /api/payments    | Process payment     |

A realistic workload should represent how customers actually use the application.

Example distribution:

| Operation            | Traffic share |
| -------------------- | ------------- |
| Browse products      | 50%           |
| View product details | 25%           |
| Add to cart          | 15%           |
| Place order          | 7%            |
| Payment              | 3%            |

This is an illustrative workload, not a universal traffic distribution.

**Interview point:** Don't test only one endpoint if you want to understand overall application performance. Test realistic user journeys and consider dependencies between APIs.

## **7. Performance bottlenecks**

Suppose our API becomes slow when 5,000 users access it simultaneously.

As an SDET, you should help investigate the possible bottleneck.

| Layer                | Possible bottleneck        |
| -------------------- | -------------------------- |
| API application      | Inefficient code           |
| Database             | Slow SQL queries           |
| Database connections | Connection pool exhausted  |
| Cache                | Cache misses               |
| Network              | High latency               |
| CPU                  | High CPU utilization       |
| Memory               | Memory exhaustion or leaks |
| External service     | Slow third-party API       |

### **Example: Database bottleneck**

Our product API executes this query:

```sql
SELECT *
FROM products
WHERE category_id = 10;
```

If the table contains millions of records and the query is not optimized, response time may increase.

Possible investigation areas:

- Query execution plan.
- Indexes.
- Database locks.
- Connection pool usage.
- Query execution time.

**SDET responsibility:** Collect performance evidence, identify reproducible slow operations and collaborate with developers and DevOps teams to investigate the root cause. You don't need to independently fix every infrastructure issue.

## **8. Performance testing vs functional testing**

This is a common interview question.

| Functional API testing             | Performance API testing                     |
| ---------------------------------- | ------------------------------------------- |
| Checks whether API works correctly | Checks how efficiently API performs         |
| Validates response data            | Measures response time                      |
| Validates status codes             | Measures throughput                         |
| Tests business logic               | Tests load and concurrency                  |
| Example: Payment succeeds          | Example: Payment API handles 2,000 requests |

Both are important. An API can be functionally correct but perform poorly under load.

## **9. SLA, SLO and SLI**

These terms are useful for senior SDET interviews.

| Term | Meaning                                                 | Example                            |
| ---- | ------------------------------------------------------- | ---------------------------------- |
| SLA  | Service Level Agreement: formal commitment to customers | 99.9% monthly availability         |
| SLO  | Service Level Objective: internal performance target    | 95% of requests under 500 ms       |
| SLI  | Service Level Indicator: actual measured performance    | Actual P95 response time is 420 ms |

**Simple example:**

- SLI: Actual API availability is 99.95%.
- SLO: Target availability is 99.9%.
- SLA: Contractual availability commitment is 99.5%.

The actual values and definitions depend on the service agreement.

## **10. How to approach API performance testing as an SDET**

Follow this practical process:

1. **Understand requirements**

   Identify expected users, traffic, response-time targets and business-critical APIs.
2. **Prepare test environment**

   Configure test data, environment, database and monitoring.
3. **Create performance scenarios**

   Design load, stress, spike, soak and volume tests.
4. **Execute tests**

   Run scripts using k6 or JMeter.
5. **Analyze results**

   Examine P95/P99, throughput, error rate, CPU, memory and database performance.
6. **Report and retest**

   Document bottlenecks, compare results and validate improvements.

## **11. Interview questions and answers**

**Q1. What is API performance testing?**

API performance testing evaluates an API's speed, stability, scalability and behavior under different workloads.

**Q2. What is the difference between load and stress testing?**

Load testing checks performance under expected traffic, whereas stress testing pushes the system beyond its expected capacity to identify its breaking point.

**Q3. What is throughput?**

Throughput is the number of requests or transactions successfully processed within a given period.

**Q4. What is the difference between latency and response time?**

Latency refers to the delay before a response begins, while response time measures the overall time taken to receive the response.

**Q5. What is P95 response time?**

P95 is the response-time value within which 95% of requests complete.

**Q6. What is spike testing?**

Spike testing evaluates how an application handles sudden increases or decreases in traffic.

**Q7. What is soak testing?**

Soak testing checks application stability under sustained load for a long duration.

**Q8. Which tools have you used for API performance testing?**

A good answer, if you have practised k6:

"I have practised API performance testing using k6. I can configure virtual users, execution duration, response-time checks and performance thresholds. I understand how to analyze throughput, P95 response time and error rate."

**Q9. Can Playwright perform load testing?**

Playwright can measure individual API request performance, but it is primarily a browser automation and functional testing tool. For large-scale load testing, I prefer k6 or JMeter.

**Q10. What would you do if API response time increased under load?**

I would compare response-time percentiles, throughput and error rates, then investigate application logs, CPU, memory, database queries, connection pools and external dependencies to identify the bottleneck.

**Q11. What is the difference between average and P95 response time?**

Average response time is the arithmetic mean of all measured requests. P95 identifies the response time below which 95% of requests completed, helping expose slower experiences hidden by averages.

**Q12. What is a performance threshold?**

A performance threshold is a defined acceptance criterion, such as P95 response time below 500 ms or failed requests below 1%.

## **12. Practical assignment**

Use our e-commerce application and prepare these performance scenarios.

| No. | Scenario                                                     | Testing type        |
| --- | ------------------------------------------------------------ | ------------------- |
| 1   | 100 users browse products simultaneously                     | Load                |
| 2   | Increase traffic from 100 to 5,000 users                     | Stress              |
| 3   | Suddenly increase users from 100 to 10,000                   | Spike               |
| 4   | Run 500 users for 4 hours                                    | Soak                |
| 5   | Search products in a database containing millions of records | Volume              |
| 6   | Measure product API P95 response time                        | Metrics             |
| 7   | Measure API failed-request percentage                        | Error rate          |
| 8   | Identify slow database queries under load                    | Bottleneck analysis |

### **Coding assignment**

Create a k6 script for:

`GET /api/products`

Requirements:

1. Run 20 virtual users.
2. Execute the test for 1 minute.
3. Verify HTTP status is 200.
4. Set P95 response time below 500 ms.
5. Set failed request rate below 1%.

## **13. Quick assessment**

**Day 5 assessment**

0/8 answered

**1. What does throughput measure?**

Number of requests processed per unit of time

Only API response size

Database storage



**2. Which test checks sudden traffic increases?**

Soak testing

Spike testing

Volume testing



**3. What does P95 = 500 ms mean?**

Every request takes 500 ms

95% of requests complete within 500 ms

Only 5% of requests succeed



**4. Which tool is suitable for developer-friendly API load testing?**

Playwright only

k6

Git



**5. Which testing type checks long-duration stability?**

Stress testing

Spike testing

Soak testing



**6. What does error rate measure?**

Percentage of failed requests

Average response size

Number of database tables



**7. Which metric helps identify slow-tail requests?**

P95 and P99

Only average response time

HTTP method



**8. What does an SLO represent?**

A service performance objective

A database index

An API authentication token



Submit answers

## **Day 5 – Final revision checklist**

- API performance testing fundamentals.
- Response time vs latency.
- Throughput and concurrent users.
- Error rate.
- P50, P90, P95 and P99.
- Load, stress, spike, soak and volume testing.
- k6 and JMeter basics.
- k6 virtual users and thresholds.
- Performance bottleneck analysis.
- SLA, SLO and SLI.

**Most important interview takeaway:** API performance testing is not just about checking whether an API responds quickly. It is about verifying whether the system can handle expected traffic, remain stable under pressure and meet defined performance targets.

**Next lesson – Day 6: API Resilience and Observability** (timeouts, retries, circuit breakers, fallback mechanisms, correlation IDs, distributed tracing and monitoring).
