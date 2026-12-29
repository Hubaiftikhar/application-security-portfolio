# Unprotected Admin Functionality

## Lab Information
- **Platform:** PortSwigger Web Security Academy
- **Vulnerability:** Broken Access Control
- **Category:** Unprotected Administrative Functionality
- **Difficulty:** Apprentice
- **Status:** Successfully Solved
- **Testing Environment:** Authorized training lab

## 1. Objective
Identify an administrative interface that lacks appropriate access controls and understand the risks of unauthorized access.

## 2. Vulnerability Description
Broken Access Control occurs when an application fails to enforce restrictions on what authenticated or unauthenticated users can access or perform.

Unprotected administrative functionality can allow unauthorized users to access privileged operations.

## 3. Testing Methodology
- Accessed the authorized PortSwigger Web Security Academy lab.
- Investigated the application's publicly accessible resources.
- Identified the unprotected administrative functionality.
- Accessed the administrative interface without the required authorization.
- Successfully completed the lab.

## 4. Security Impact
Unauthorized users could potentially access administrative functionality and perform privileged actions that should be restricted.

## 5. Root Cause
The application failed to enforce appropriate server-side authorization checks for administrative functionality.

## 6. Recommended Remediation
- Enforce server-side authorization on every privileged endpoint.
- Apply role-based access control where appropriate.
- Deny access by default.
- Verify permissions for every sensitive operation.
- Never rely on hidden URLs or client-side restrictions for security.

## 7. Learning Outcomes
- Understood Broken Access Control.
- Learned why administrative URLs must be protected.
- Recognized the importance of server-side authorization.
- Understood the risks of relying on obscurity instead of access controls.

## 8. Practice Environment
PortSwigger Web Security Academy – Authorized Training Lab.

Lab:
https://portswigger.net/web-security/access-control
