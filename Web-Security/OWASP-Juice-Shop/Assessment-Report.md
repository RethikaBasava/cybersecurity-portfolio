# OWASP Juice Shop – Web Application Security Assessment Report

## 1. Project Overview

**Project Name:** OWASP Juice Shop – Web Application Security Assessment  
**Category:** Web Application Security Testing  
**Testing Application:** OWASP Juice Shop  
**Environment:** Kali Linux  
**Container Platform:** Docker  
**Testing Type:** Authorized Security Testing  
**Target URL:** http://127.0.0.1:3000  
**Assessment Status:** Completed

## 2. Project Objective

The objective of this project is to understand and assess basic web application security configurations and authentication behavior using OWASP Juice Shop in a local testing environment.

The assessment focuses on HTTP security headers, cookie security, session management, and authentication security.

## 3. Testing Environment

- Kali Linux
- Docker
- OWASP Juice Shop
- Web Browser
- Browser Developer Tools

## 4. Assessment Findings and Observations

### Finding 1: HTTP Security Headers Assessment

**Objective:**

To inspect HTTP response headers and identify the presence or absence of important security headers.

**Testing Procedure:**

1. Opened OWASP Juice Shop in the browser.
2. Opened Browser Developer Tools.
3. Navigated to the Network tab.
4. Selected the main document request.
5. Inspected the Response Headers.

**Actual Observations:**

- X-Frame-Options header was present.
- X-Content-Type-Options header was present.
- Content-Security-Policy was not observed in the inspected response.
- Strict-Transport-Security was not observed in the inspected response.

**Evidence: network-header.png**

**Potential Security Impact:**

Missing or unsuitable security headers may reduce browser-side protection against certain web attacks. HSTS should be evaluated in an HTTPS deployment.

**Recommendation:**

- Review and configure an appropriate Content-Security-Policy.
- Maintain X-Frame-Options or an appropriate frame-ancestors policy.
- Maintain X-Content-Type-Options: nosniff.
- Enable HSTS when deployed over HTTPS.

**Assessment Status:** Configuration observation; further verification required.

### Finding 2: Cookie Security Assessment

**Objective:**

To inspect cookie security attributes and understand how cookies are protected.

**Testing Procedure:**

1. Opened OWASP Juice Shop.
2. Opened Browser Developer Tools.
3. Navigated to Application/Storage.
4. Selected Cookies.
5. Inspected the cookie security attributes.

**Actual Observations:**

- Secure: False
- HttpOnly: False
- SameSite: No explicit value observed.

**Evidence:cookie-security.png**

**Potential Security Impact:**

If the inspected cookie contains sensitive session information, these settings may increase exposure to network interception or JavaScript-based access. The actual risk depends on the cookie's purpose and browser behavior.

**Recommendation:**

- Enable Secure for sensitive cookies served over HTTPS.
- Enable HttpOnly for cookies that do not need JavaScript access.
- Configure an appropriate SameSite policy.
- Review cookie purpose and session management.

**Assessment Status:** Cookie configuration observation; cookie purpose and behavior require further verification.

### Finding 3: Session Management Assessment

**Objective:**

To understand authentication session creation and logout behavior.

**Testing Procedure:**

1. Opened the Juice Shop login page.
2. Logged in using a test account.
3. Inspected browser cookie storage.
4. Identified an authentication cookie named token.
5. Logged out of the application.
6. Inspected browser cookie storage again.

**Actual Observations:**

- Before login: Authentication token cookie was not present.
- After successful login: A cookie named token appeared.
- After logout: The token cookie disappeared from browser storage.

**Evidence: session-management.png**

**Potential Security Impact:**

If authentication tokens are not invalidated server-side after logout, an exposed token might remain usable.

**Recommendation:**

- Use secure authentication token handling.
- Protect sensitive tokens using appropriate cookie attributes.
- Ensure server-side token invalidation after logout.
- Implement appropriate session expiration.

**Assessment Status:** Client-side logout behavior observed; server-side token invalidation was not independently verified.

### Finding 4: Authentication Security Assessment

**Objective:**

To assess basic login behavior, error messages, password visibility, and logout behavior.

**Testing Procedure:**

1. Entered an incorrect password for the registered test account.
2. Entered an unregistered email address with an incorrect password.
3. Compared the error messages.
4. Inspected password masking.
5. Tested the password visibility toggle.
6. Logged in using valid test credentials.
7. Tested logout behavior.
8. Attempted Passkey login.

**Actual Observations:**

- Incorrect credentials resulted in the message: "Invalid email and password".
- An unregistered email address with an incorrect password produced the same error message.
- The password field masked the password by default.
- The eye icon successfully showed and hid the password.
- Login was successful with valid test credentials.
- After logout, the token cookie disappeared.
- After logout, the application redirected to the Juice Shop homepage.
- Passkey login displayed: "127.0.0.1 is an invalid domain".

**Potential Security Impact:**

The consistent error message reduces the possibility of user enumeration through login error messages. The Passkey error indicates that Passkey login did not proceed in the local environment; it does not independently establish a security vulnerability.

**Recommendation:**

- Maintain generic login error messages.
- Protect authentication tokens using appropriate security attributes.
- Ensure server-side token invalidation after logout.
- Configure and test Passkey authentication in a supported environment.

**Assessment Status:** Basic authentication tests completed. No confirmed authentication vulnerability identified from these tests.

## 5. Overall Assessment Summary

The assessment covered four areas of web application security:

1. HTTP Security Headers
2. Cookie Security
3. Session Management
4. Authentication Security

The testing identified configuration observations and confirmed expected authentication behaviors.

No critical or high-severity vulnerability was confirmed through these basic tests.

Further verification would be required to establish the actual security impact of the observed configurations.

## 6. Conclusion

This project provided practical experience in performing a basic web application security assessment using OWASP Juice Shop.

The assessment helped develop hands-on knowledge of:

- HTTP response header inspection.
- Cookie security attributes.
- Authentication token behavior.
- Login and logout testing.
- Browser Developer Tools.
- Security observation and report writing.

All testing was conducted in a local lab environment.
