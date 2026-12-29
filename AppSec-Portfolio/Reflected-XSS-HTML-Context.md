# Reflected XSS into HTML Context with Nothing Encoded

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Vulnerability:** Reflected Cross-Site Scripting (XSS)
- **Difficulty:** Apprentice
- **Status:** Successfully Solved
- **Testing Environment:** Authorized training lab

## 1. Objective
Identify and exploit a reflected XSS vulnerability where user input is returned in an HTML context without proper encoding.

## 2. Vulnerability Description
Reflected Cross-Site Scripting occurs when an application includes user-controlled input in an HTTP response without appropriate output encoding or sanitization.

This can allow injected JavaScript to execute in a victim's browser under the application's origin.

## 3. Testing Methodology
- Accessed the authorized PortSwigger Web Security Academy lab.
- Identified the input functionality used by the application.
- Investigated how user input was reflected in the HTML response.
- Tested the handling of injected HTML and JavaScript.
- Successfully completed the lab.

## 4. Security Impact
An attacker could potentially execute JavaScript in another user's browser, which may enable phishing, unauthorized actions, or access to information available to the page.

## 5. Root Cause
User-controlled input was reflected into an HTML context without appropriate context-aware output encoding.

## 6. Recommended Remediation
- Apply context-aware output encoding.
- Avoid inserting untrusted input directly into HTML.
- Use safe DOM APIs and frameworks.
- Apply a Content Security Policy as an additional security layer.
- Test output handling across different input contexts.

## 7. Learning Outcomes
- Understood reflected XSS.
- Learned why HTML context matters.
- Recognized the importance of output encoding.
- Learned how unsafe reflection can lead to JavaScript execution.

## 8. Practice Environment
PortSwigger Web Security Academy – Authorized Training Lab.

Lab:
https://portswigger.net/web-security/cross-site-scripting/reflected

