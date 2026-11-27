UNION-Based SQL Injection: Practical Security Assessment

1. Introduction

UNION-based SQL Injection is an in-band SQL Injection technique that allows an attacker to combine the results of an injected SQL query with the results of the original query.

This technique can potentially expose sensitive database records when an application fails to properly handle user-controlled input.

This case study documents practical security testing performed in an authorised laboratory environment.

2. Lab Information

Category| Details
Vulnerability| UNION-Based SQL Injection
Testing Tool| Burp Suite
Lab Platform| [Insert platform]
Environment| Authorised practice lab
Status| Completed

3. Assessment Objective

The objective of this assessment was to investigate how UNION-based SQL Injection can affect vulnerable web applications and determine whether user-controlled input could influence database query execution.

4. Technical Methodology

The assessment involved the following stages:

1. Application Reconnaissance: Examined the application and identified user-controlled input points.
2. Request Interception: Used Burp Suite Proxy to intercept and inspect HTTP requests.
3. Parameter Analysis: Investigated how application parameters influenced server responses.
4. Injection Testing: Conducted controlled SQL Injection tests within the authorised lab.
5. Response Analysis: Examined application responses to understand how the database query behaved.
6. Validation: Confirmed the vulnerability using the laboratory's success criteria.

5. Technical Observations

Document the following from your completed lab:

- Vulnerable endpoint: [Insert endpoint]
- Injection parameter: [Insert parameter]
- HTTP method: [GET/POST]
- Number of columns identified: [Insert result]
- Database behaviour observed: [Insert observation]
- Successful validation evidence: [Describe result]

6. Security Impact

If exploited in a vulnerable production application, UNION-based SQL Injection could potentially expose sensitive database information.

Depending on database permissions and application architecture, the impact may include:

- Unauthorised disclosure of customer information.
- Exposure of internal application records.
- Compromise of data confidentiality.
- Potential regulatory and reputational consequences.

7. Recommended Remediation

Recommended security controls include:

- Use parameterised queries and prepared statements.
- Avoid dynamically constructing SQL queries using untrusted input.
- Apply least-privilege permissions to database accounts.
- Implement secure error handling.
- Conduct regular application security assessments.
- Include SQL Injection testing in the secure software development lifecycle.

8. Evidence

Add screenshots demonstrating:

- The vulnerable application input.
- The intercepted HTTP request in Burp Suite.
- Relevant testing observations.
- The successful lab completion.

Evidence directory: "evidence/"

9. Key Technical Lessons

This exercise reinforced the importance of understanding how web applications communicate with databases and how improperly handled input can influence SQL query execution.

It also demonstrated the value of HTTP request analysis and controlled security testing when identifying injection vulnerabilities.

10. References

- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- PortSwigger UNION Attacks: https://portswigger.net/web-security/sql-injection/union-attacks
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/


Author: Blessing Chidiebube

Focus: Web Application Security | Ethical Hacking | Penetration Testing

Disclaimer: This assessment was conducted in an authorised educational environment. All testing activities are intended for legitimate security research and educational purposes.
