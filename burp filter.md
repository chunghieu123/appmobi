# Burp Suite Vulnerability Checks

## 1. Server-Side Injection

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 1 | OS Command Injection | High | Intrusive |
| 2 | SQL Injection | High | Intrusive |
| 3 | SQL Injection (Second Order) | High | Intrusive |
| 4 | ASP.NET Tracing Enabled | Medium | Intrusive |
| 5 | File Path Traversal | High | Intrusive |
| 6 | XML External Entity (XXE) Injection | Medium | Intrusive |
| 7 | LDAP Injection | High | Intrusive |
| 8 | XPath Injection | Medium | Intrusive |
| 9 | XML Injection | Medium | Intrusive |
| 10 | ASP.NET Debugging Enabled | Medium | Intrusive |
| 11 | Broken Access Control | Light | Unknown |
| 12 | HTTP PUT Method Enabled | High | Intrusive |
| 13 | Out-of-band Resource Load | Medium | Intrusive |
| 14 | File Path Manipulation | Medium | Intrusive |
| 15 | PHP Code Injection | High | Intrusive |
| 16 | Server-side JavaScript Code Injection | High | Intrusive |
| 17 | Perl Code Injection | Medium | Intrusive |
| 18 | Ruby Code Injection | Medium | Intrusive |
| 19 | Python Code Injection | Medium | Intrusive |
| 20 | Expression Language Injection | Medium | Intrusive |
| 21 | Unidentified Code Injection | High | Intrusive |
| 22 | Server-side Template Injection | Medium | Intrusive |
| 23 | SSI Injection | High | Intrusive |
| 24 | React Server Components RCE | Medium | Intrusive |
| 25 | PHP Remote Code Execution | Medium | Intrusive |
| 26 | Vulnerable PHP Version | High | Passive |

## 2. Cross-Site Scripting & Client-Side Injection

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 27 | Cross-site Scripting (Stored) | Medium | Intrusive |
| 28 | Cross-site Scripting (Reflected) | Medium | Intrusive |
| 29 | Cross-site Scripting (DOM-based) | VHigh | Passive |
| 30 | Client-side Template Injection | Medium | Intrusive |
| 31 | Client-side Prototype Pollution | Passive | Passive |
| 32 | JavaScript Injection (DOM-based) | Passive | Passive |
| 33 | JavaScript Injection (Reflected) | Medium | Intrusive |
| 34 | JavaScript Injection (Stored) | Medium | Intrusive |
| 35 | Path-relative Style Sheet Import | Light | Passive |
| 36 | WebSocket URL Poisoning | Passive | Passive |
| 37 | WebSocket URL Poisoning | Medium | Intrusive |
| 38 | WebSocket URL Poisoning | Medium | Intrusive |
| 39 | Local File Path Manipulation (DOM-based) | Passive | Passive |
| 40 | Local File Path Manipulation (Reflected) | Medium | Intrusive |
| 41 | Local File Path Manipulation (Stored) | Medium | Intrusive |
| 42 | Client-side XPath Injection (DOM-based) | Passive | Passive |
| 43 | Client-side XPath Injection (Reflected) | Medium | Intrusive |
| 44 | Client-side XPath Injection (Stored) | Medium | Intrusive |
| 45 | Client-side JSON Injection (DOM-based) | Passive | Passive |
| 46 | Client-side JSON Injection (Reflected) | Medium | Intrusive |
| 47 | Client-side JSON Injection (Stored) | Medium | Intrusive |

## 3. HTTP Protocol & Web Cache

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 48 | HTTP Request Smuggling | High | Intrusive |
| 49 | Client-side Desync | High | Intrusive |
| 50 | Web Cache Poisoning | High | Intrusive |
| 51 | HTTP Response Header Injection | Medium | Intrusive |
| 52 | HTTP Request Header Injection | High | Intrusive |
| 53 | Web Cache Deception | Medium | Intrusive |
| 54 | Hidden HTTP/2 | Light | Passive |

## 4. Cross-Origin & Security Policy

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 55 | Flash Cross-domain Policy | Light | Passive |
| 56 | Silverlight Cross-domain Policy | Light | Passive |
| 57 | Content Security Policy: All | Passive | Passive |
| 58 | Content Security Policy: Missing | Passive | Passive |
| 59 | Content Security Policy: Multiple | Passive | Passive |
| 60 | GraphQL Endpoint Found | Passive | Passive |
| 61 | GraphQL Endpoint Discovered | Light | Passive |
| 62 | GraphQL Introspection Enabled | Light | Passive |
| 63 | GraphQL Suggestions Enabled | Light | Passive |
| 64 | Cross-origin Resource Sharing | Light | Passive |
| 65 | Cross-origin Resource Sharing | Light | Passive |
| 66 | Cross-origin Resource Sharing | Light | Passive |

## 5. Authentication, JWT & CSRF

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 67 | Cross-site Request Forgery | Medium | Intrusive |
| 68 | SMTP Header Injection | Medium | Intrusive |
| 69 | JWT Signature Not Verified | Medium | Intrusive |
| 70 | JWT None Algorithm Supported | Medium | Intrusive |
| 71 | JWT Self-signed JWK Header | Medium | Intrusive |
| 72 | JWT Weak HMAC Secret | High | Passive |
| 73 | JWT Arbitrary JKU Header Supported | Medium | Intrusive |
| 74 | JWT Arbitrary X5U Header Supported | Medium | Intrusive |
| 75 | Cleartext Submission of Password | Passive | Passive |
| 76 | Password Returned in Later Response | Passive | Passive |
| 77 | Password Submitted Using GET | Passive | Passive |
| 78 | Password Returned in URL | Passive | Passive |
| 79 | SQL Statement in Request Parameter | Passive | Passive |

## 6. Information Disclosure & Configuration

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 80 | Cross-domain POST | Passive | Passive |
| 81 | ASP.NET ViewState Without MAC | Passive | Passive |
| 82 | XML Entity Expansion | Medium | Intrusive |
| 83 | Long Redirection Response | Passive | Passive |
| 84 | Serialized Object in HTTP Message | Passive | Passive |
| 85 | Duplicate Cookies Set | Passive | Passive |
| 86 | Input Returned in Response | Light | Passive |
| 87 | Suspicious Input Transformation | Medium | Passive |
| 88 | Request URL Override | Passive | Intrusive |
| 89 | Vulnerable JavaScript Dependency | Low | Passive |
| 90 | Database Connection String Disclosure | Passive | Passive |
| 91 | Source Code Disclosure | Passive | Passive |
| 92 | Backup File | Medium | Passive |
| 93 | Directory Listing | Medium | Passive |
| 94 | Email Addresses Disclosed | Passive | Passive |
| 95 | Private IP Addresses Disclosed | Passive | Passive |
| 96 | Social Security Numbers Disclosed | Passive | Passive |
| 97 | Credit Card Numbers Disclosed | Passive | Passive |
| 98 | Private Key Disclosed | Passive | Passive |
| 99 | robots.txt File | Light | Passive |
| 100 | JSON Web Key Set Disclosed | Light | Passive |
| 101 | JWT Private Key Disclosed | High | Passive |
| 102 | OpenAPI Definition Found | Light | Passive |
| 103 | Cacheable HTTPS Response | Passive | Passive |
| 104 | Base64-encoded Data in Parameter | Passive | Passive |

## 7. Open Redirect & Cookie Security

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 105 | Open Redirection (Reflected) | Medium | Intrusive |
| 106 | Open Redirection (DOM-based) | Passive | Passive |
| 107 | Open Redirection (Stored) | Medium | Intrusive |
| 108 | TLS Cookie Without Secure Flag | Passive | Passive |
| 109 | Cookie Scoped to Parent Domain | Passive | Passive |
| 110 | Cross-domain Referer Leak | Passive | Passive |
| 111 | Cross-domain Script Include | Passive | Passive |
| 112 | Cookie Without HttpOnly Flag | Passive | Passive |
| 113 | Session Token in URL | Passive | Passive |
| 114 | Password Value Set in Cookie | Passive | Passive |
| 115 | File Upload Functionality | Passive | Passive |
| 116 | Frameable Response | Passive | Passive |
| 117 | HTTP TRACE Method Enabled | Medium | Intrusive |

## 8. Client-side Manipulation & Denial of Service

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 118 | Cookie Manipulation (DOM-based) | Passive | Passive |
| 119 | Cookie Manipulation (Reflected) | Medium | Intrusive |
| 120 | Cookie Manipulation (Stored) | Medium | Intrusive |
| 121 | Ajax Request Header Manipulation (DOM-based) | Passive | Passive |
| 122 | Ajax Request Header Manipulation (Reflected) | Medium | Intrusive |
| 123 | Ajax Request Header Manipulation (Stored) | Medium | Intrusive |
| 124 | Denial of Service (DOM-based) | Passive | Passive |
| 125 | Denial of Service (Reflected) | Medium | Intrusive |
| 126 | Denial of Service (Stored DOM-based) | Medium | Intrusive |
| 127 | HTML5 Web Message Manipulation (DOM-based) | Passive | Passive |
| 128 | HTML5 Web Message Manipulation (Reflected) | Medium | Intrusive |
| 129 | HTML5 Web Message Manipulation (Stored) | Medium | Intrusive |
| 130 | HTML5 Storage Manipulation (DOM-based) | Passive | Passive |
| 131 | HTML5 Storage Manipulation (Reflected) | Medium | Intrusive |
| 132 | Link Manipulation (DOM-based) | Passive | Passive |
| 133 | Link Manipulation (Reflected) | Medium | Intrusive |
| 134 | Link Manipulation (Stored) | Medium | Intrusive |
| 135 | Document Domain Manipulation (DOM-based) | Medium | Intrusive |
| 136 | Document Domain Manipulation (Reflected) | Medium | Intrusive |
| 137 | DOM Data Manipulation (DOM-based) | Passive | Passive |
| 138 | DOM Data Manipulation (Reflected) | Medium | Intrusive |
| 139 | DOM Data Manipulation (Stored) | Medium | Intrusive |
| 140 | CSS Injection (Reflected) | Medium | Intrusive |
| 141 | CSS Injection (Stored) | Medium | Intrusive |
| 142 | Client-side HTTP Parameter Pollution | Medium | Intrusive |
| 143 | Form Action Hijacking (Reflected) | Medium | Intrusive |
| 144 | Form Action Hijacking (Stored) | Medium | Intrusive |
| 145 | Request Manipulation (DOM-based) | Passive | Passive |
| 146 | Request Manipulation (Reflected) | Medium | Intrusive |
| 147 | Request Manipulation (Stored) | Medium | Intrusive |

## 9. TLS & HTTP Security

| # | Vulnerability | Severity | Check Type |
|---|---|---|---|
| 148 | Multiple Content Types Specified | Passive | Passive |
| 149 | HTML Does Not Specify Charset | Passive | Passive |
| 150 | HTML Uses Unrecognized Charset | Passive | Passive |
| 151 | Content-Type Incorrectly Specified | Passive | Passive |
| 152 | Content-Type Is Not Specified | Passive | Passive |
| 153 | TLS Certificate | Medium | Passive |
| 154 | Unencrypted Communication | Passive | Passive |
| 155 | Strict Transport Security Not Enforced | Passive | Passive |
| 156 | Mixed Content | Passive | Passive |
| 157 | Hidden HTTP/2 | Light | Passive |

---

**Note:** This list is reconstructed from OCR text. Some names, duplicate entries, severity ratings, and check types may be incomplete or inaccurate. Verify against the original Burp Suite interface before using it as an authoritative scan configuration.
