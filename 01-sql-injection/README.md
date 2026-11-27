SQL Injection (SQLi)

1. Overview

SQL Injection (SQLi) is a web application security vulnerability that occurs when an application incorporates untrusted user input into SQL queries without properly handling or parameterising that input.

An attacker may manipulate the application's database queries to access, modify, or delete information they are not authorised to access.

2. How SQL Injection Works

Web applications commonly interact with databases to authenticate users, retrieve records, and process information.

When an application directly combines user input with SQL commands, malicious input may alter the intended query structure.

For example, a vulnerable login form may construct a database query using unsanitised username and password inputs.

3. Common Types of SQL Injection

- In-band SQL Injection: The attacker uses the same communication channel to perform attacks and retrieve results.
- Error-based SQL Injection: Database error messages reveal information about the database structure.
- Union-based SQL Injection: The UNION SQL operator is abused to retrieve additional database information.
- Blind SQL Injection: The attacker infers information from the application's responses rather than receiving direct database output.
- Time-based Blind SQL Injection: Database response delays are used to infer information.

4. Tools Used in SQL Injection Testing

- Burp Suite
- SQLmap
- Browser Developer Tools
- OWASP ZAP

5. Practical Testing Environment

Testing will be conducted exclusively in authorised environments, including:

- PortSwigger Web Security Academy
- DVWA (Damn Vulnerable Web Application)

6. Security Impact

Successful SQL Injection exploitation may result in:

- Unauthorised database access.
- Exposure of sensitive information.
- Authentication bypass.
- Unauthorised modification or deletion of records.
- Potential compromise of application integrity and confidentiality.

7. Mitigation and Prevention

Developers can reduce SQL Injection risks by implementing:

- Prepared statements and parameterised queries.
- Secure input handling.
- Least-privilege database permissions.
- Secure error handling.
- Regular security testing and code reviews.

8. References

- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- PortSwigger SQL Injection: https://portswigger.net/web-security/sql-injection
- OWASP Top 10: https://owasp.org/www-project-top-ten/

---

Disclaimer: All security testing and demonstrations documented in this repository are intended for authorised environments and educational purposes only.
