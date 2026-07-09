# Employee Management REST API Security Assessment

### Project Overview

This project demonstrates a **read-only security assessment** of an **Employee Management REST API** developed using **Node.js** and **Express.js**. The assessment focuses on reviewing API endpoints, inspecting HTTP requests and responses, analyzing HTTP response headers, and identifying common API security risks without exploiting vulnerabilities or modifying application data.

The purpose of this project is to understand how APIs should be evaluated from a security perspective and to recommend improvements based on industry best practices.



### Objectives

The primary objectives of this project are to:

- Review the REST API architecture and available endpoints.
- Inspect HTTP requests and responses using Postman.
- Verify authentication and authorization requirements.
- Analyze HTTP response headers for information disclosure.
- Identify common API security weaknesses.
- Classify findings according to their risk level.
- Recommend appropriate mitigation strategies.



### Technologies & Tools Used

| Tool | Purpose |
|------|---------|
| Node.js | Backend Runtime Environment |
| Express.js | REST API Development Framework |
| Visual Studio Code | Source Code Development and Review |
| Postman | API Testing and Response Analysis |
| Google Chrome | Browser-based Endpoint Verification |
| Terminal | Running the Local API Server |


### API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/` | Displays API welcome message |
| GET | `/employees` | Retrieves all employee records |
| GET | `/employees/:id` | Retrieves employee information by ID |
| GET | `/departments` | Retrieves the list of available departments |



### Project Scope

### In Scope

- Employee Management REST API
- GET endpoint testing
- HTTP request inspection
- HTTP response analysis
- Response header inspection
- Authentication review
- Authorization review
- Business risk assessment
- API security findings documentation

### Out of Scope

- Authentication bypass
- Authorization bypass
- SQL Injection testing
- Cross-Site Scripting (XSS)
- Denial-of-Service (DoS) attacks
- Brute-force attacks
- Data modification
- Privilege escalation
- Exploitation of identified vulnerabilities



### Assessment Methodology

The security assessment was performed using a structured, read-only methodology consisting of five phases.

### Phase 1 – API Review

### Objective

Understand the API structure, available endpoints, request methods, and response format before performing security testing.

### Activities

- Reviewed the Node.js and Express.js application.
- Examined the API source code.
- Identified available REST endpoints.
- Verified supported HTTP methods.
- Reviewed the JSON response structure.



### Phase 2 – Endpoint Inspection

### Objective

Validate endpoint functionality by inspecting HTTP requests and responses.

### Activities

- Sent GET requests using Postman.
- Verified successful communication with the API.
- Inspected JSON responses.
- Reviewed HTTP response status codes.
- Confirmed endpoint functionality.



### Phase 3 – Authentication Assessment

### Objective

Determine whether API resources require authentication before granting access.

### Activities

- Reviewed authentication requirements.
- Inspected Authorization settings.
- Checked for token-based authentication.
- Determined public accessibility of API endpoints.



### Phase 4 – Response Analysis

### Objective

Review API responses and HTTP headers for unnecessary information disclosure.

### Activities

- Examined employee information returned by the API.
- Inspected HTTP response headers.
- Reviewed response status codes.
- Identified technology disclosure.



### Phase 5 – Security Risk Assessment

### Objective

Evaluate the API against common security best practices and identify potential security risks.

### Security Controls Evaluated

- Authentication
- Authorization
- Data Exposure
- HTTP Response Headers
- Rate Limiting
- Input Validation
- Error Handling


### Security Findings

The assessment identified the following security observations:

- Public Employee Listing Endpoint
- Employee Information Exposure
- Missing Authorization Controls
- No Request Rate Limiting
- Server Technology Disclosure
- Future Input Validation Required


### Risk Summary

| Finding | Risk Level |
|----------|------------|
| Public Employee Listing Endpoint | Medium |
| Employee Information Exposure | Medium |
| Missing Authorization Controls | High |
| No Request Rate Limiting | Medium |
| Server Technology Disclosure | Low |
| Future Input Validation Required | Low |


### Recommendations

The following improvements are recommended before deploying the API in a production environment:

- Implement JWT Authentication.
- Enforce Role-Based Access Control (RBAC).
- Return only required employee information.
- Configure request rate limiting.
- Remove unnecessary HTTP response headers.
- Implement server-side input validation.
- Use Helmet middleware for additional HTTP security.
- Enable centralized logging and monitoring.


### Conclusion

The Employee Management REST API was successfully evaluated using a **read-only security assessment** methodology. The API functions correctly and returns valid JSON responses for all available endpoints. However, the assessment identified several common API security concerns, including unrestricted endpoint access, excessive information exposure, missing authorization controls, absence of rate limiting, and technology disclosure through HTTP headers.

Implementing authentication, authorization, secure response handling, request throttling, input validation, and additional security headers would significantly improve the API's overall security posture and align it with industry-standard API security best practices.
