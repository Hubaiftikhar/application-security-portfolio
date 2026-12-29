# SQL Injection – Retrieval of Hidden Data

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Vulnerability:** SQL Injection (SQLi)
- **Difficulty:** Apprentice
- **Status:** Successfully Solved
- **Testing Environment:** Authorized PortSwigger Lab
- **Testing Method:** Browser-based testing

## 1. Objective

Identify and exploit a SQL Injection vulnerability in a product filtering feature to retrieve hidden product information.

## 2. Vulnerability Description

SQL Injection occurs when an application incorporates untrusted user input into SQL queries without proper handling.

This can allow an attacker to manipulate the intended database query and access information that should not be publicly available.

## 3. Testing Methodology

- Accessed the authorized PortSwigger Web Security Academy lab.
- Explored the product filtering functionality.
- Investigated how the category parameter influenced product filtering.
- Tested the SQL Injection vulnerability directly through the browser.
- Successfully retrieved hidden product data.
- Confirmed successful lab completion.

## 4. Security Impact

An attacker could potentially manipulate database queries to access records that are not intended to be publicly visible.

Depending on the application's database permissions and query structure, SQL Injection may also expose sensitive information or enable further database manipulation.

## 5. Root Cause

The underlying security issue is unsafe handling of user input when constructing SQL queries.

When untrusted input is incorporated into SQL statements without proper parameterization, the database may interpret that input as part of the query logic.

## 6. Recommended Remediation

- Use parameterized SQL queries and prepared statements.
- Avoid concatenating untrusted input into SQL statements.
- Apply least-privilege permissions to database accounts.
- Validate input as an additional security measure.
- Perform security testing to verify the remediation.

## 7. Learning Outcomes

Through this lab, I learned:

- How SQL Injection can manipulate database query conditions.
- How user-controlled input can affect product filtering.
- How hidden database records may become accessible.
- Why parameterized queries are important for secure application development.

## 8. Practice Environment

**Platform:** PortSwigger Web Security Academy

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Lab URL:**  
https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data

## 9. Evidence

- `evidence/sql-injection-lab-solved.png` – Screenshot confirming successful lab completion.

