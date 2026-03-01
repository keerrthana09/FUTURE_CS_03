# FUTURE_CS_03 – API Security Risk Analysis

## Objective
The objective of this task was to perform a read-only API Security Risk Assessment on a public test API and identify common API security risks.

## Tools Used
- Postman
- Browser Developer Tools
- JSONPlaceholder Test API
- PDF Documentation

## Scope
- Read-only API testing
- Public demo API only
- No exploitation or destructive testing performed

## Methodology
- Tested API endpoints using GET requests
- Inspected authentication and authorization mechanisms
- Reviewed API response structure
- Analyzed rate limiting behavior
- Classified risks using OWASP API Security principles

## Key Findings

### 1. Unauthenticated Access (High)
- User data accessible without authentication
- Risk of unauthorized data exposure

### 2. Missing Rate Limiting (Medium)
- Unlimited repeated requests allowed
- Risk of API abuse and data scraping

### 3. Excessive Data Exposure (Medium)
- Full user details returned in API response
- Privacy and compliance risks

## Risk Impact
If implemented in a production environment, these issues could lead to:
- Data breaches
- Regulatory penalties
- Reputation damage
- Business disruption

## Remediation Recommendations
- Implement authentication (JWT / OAuth2)
- Enforce object-level authorization checks
- Apply API rate limiting and throttling
- Limit response data to required fields only

## Skills Demonstrated
- API security assessment
- Authentication & authorization analysis
- Risk classification
- Security documentation

## Conclusion
This task demonstrates foundational understanding of API security risks and the ability to document findings in a professional SaaS security context.
