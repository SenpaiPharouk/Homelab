# Web Communication Fundamentals

## Overview

This project documents the fundamental concepts behind how web browsers communicate with web servers. It explores the client-server model, DNS resolution, HTTP and HTTPS protocols, HTTP requests and responses, headers, cookies and session management.

Understanding web communication is an important foundation for web application security assessment because it helps explain how information travels between clients and servers and how web traffic can be inspected.

## 1. Client-Server Architecture

Web communication follows a client-server model involving two primary components:

### Client

A client is an application or device that sends requests to a server to access resources or services.

**Example:** Google Chrome, Firefox or another web browser.

### Server

A server is a computer or software application that receives client requests, processes them and returns appropriate responses.

**Example:** A web server hosting a website or web application.

## 2. How Websites Communicate

When a user enters a website address into a browser, several processes take place before the webpage is displayed.

The general communication process is:

1. **DNS Resolution:** The browser obtains the IP address associated with the requested domain name.
2. **Connection Establishment:** The browser establishes a connection with the server.
3. **TLS Handshake:** For HTTPS connections, the client and server negotiate encryption parameters and establish a secure connection.
4. **HTTP Request:** The browser sends an HTTP request to the server for a resource.
5. **Server Processing:** The server processes the request and determines the appropriate response.
6. **HTTP Response:** The server returns a response containing a status code, headers and, where applicable, a response body.
7. **Browser Rendering:** The browser processes the returned content and displays the webpage.

*Note: This is a simplified sequence. Modern web communication may use HTTP/1.1, HTTP/2 or HTTP/3, and connection reuse, caching and other optimisations can change the sequence.*

## 3. HTTP and HTTPS

### HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for communication between clients and web servers.

It defines how requests and responses are structured and exchanged.

### HTTPS (Hypertext Transfer Protocol Secure)

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

TLS provides encryption, integrity protection and server authentication through certificates.

The main difference is that HTTPS protects data exchanged between the browser and server against interception and modification in transit, when correctly configured.

## 4. HTTP Requests

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

Example:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

### Request Components

| Component | Description |
|---|---|
| GET | HTTP request method |
| / | Requested resource path |
| HTTP/1.1 | HTTP version |
| Host | Identifies the requested hostname |
| User-Agent | Provides information about the client |
| Accept | Indicates acceptable response media types |

## 5. HTTP Responses

An HTTP response is the message returned by a server after processing a client's request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

### Response Components

| Component | Description |
|---|---|
| HTTP/1.1 | HTTP version |
| 200 | Status code |
| OK | Reason phrase |
| Content-Type | Indicates the response media type |

A response may also contain additional headers and a response body carrying the requested content.

## 6. HTTP Methods

HTTP methods describe the action a client wants the server to perform on a resource.

| Method | Purpose |
|---|---|
| GET | Retrieves a resource |
| POST | Submits data or requests processing |
| PUT | Creates or replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Requests deletion of a resource |
| HEAD | Retrieves response headers without the response body |

### Security Relevance

Understanding HTTP methods helps security testers identify how an application handles different operations.

For example, improperly configured methods or access controls may expose functionality that should be restricted.

## 7. HTTP Status Codes

HTTP status codes indicate the result of a client's request.

They are grouped into five categories:

| Category | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client errors |
| 5xx | Server errors |

### Common Status Codes

| Code | Meaning |
|---|---|
| 200 OK | Request successful |
| 201 Created | Resource created successfully |
| 204 No Content | Request successful, no response body |
| 301 Moved Permanently | Permanent redirection |
| 302 Found | Temporary redirection |
| 304 Not Modified | Cached resource can be reused |
| 400 Bad Request | Invalid request |
| 401 Unauthorized | Authentication required or failed |
| 403 Forbidden | Access denied |
| 404 Not Found | Resource not found |
| 405 Method Not Allowed | HTTP method not supported for the resource |
| 429 Too Many Requests | Too many requests received |
| 500 Internal Server Error | Server encountered an error |
| 502 Bad Gateway | Invalid response from an upstream server |
| 503 Service Unavailable | Server temporarily unavailable |
| 504 Gateway Timeout | Upstream server did not respond in time |

## 8. HTTP Headers

HTTP headers provide additional information about requests and responses.

They communicate details such as content types, caching instructions, browser information and security policies.

### Common Request Headers

| Header | Purpose |
|---|---|
| Host | Identifies the target hostname |
| User-Agent | Identifies the client software |
| Accept | Specifies acceptable response formats |
| Accept-Language | Indicates preferred languages |
| Content-Type | Describes the format of submitted data |
| Content-Length | Indicates the size of the message body |

### Common Response Headers

| Header | Purpose |
|---|---|
| Content-Type | Describes the response format |
| Content-Length | Indicates response body size |
| Cache-Control | Defines caching behaviour |
| Set-Cookie | Sends cookies to the browser |
| Content-Security-Policy | Defines permitted content sources and related browser restrictions |
| Strict-Transport-Security | Instructs browsers to use HTTPS for future connections |
| X-Content-Type-Options | Helps prevent MIME-type sniffing |
| Referrer-Policy | Controls referrer information sent by the browser |

### Security Relevance

Security-related headers can help protect web applications against certain attacks. Their effectiveness depends on their configuration and the application's overall security controls.

## 9. Cookies and Session Management

HTTP is a stateless protocol. This means that individual HTTP requests do not automatically retain the state of previous requests.

Web applications use cookies and session management mechanisms to maintain information about users across multiple requests.

### Cookies

A cookie is a small piece of data stored by a browser and sent to a website with subsequent matching requests.

Common cookie attributes include:

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure HTTPS connections |
| HttpOnly | Prevents ordinary JavaScript access to the cookie |
| SameSite | Controls when cookies are sent with cross-site requests |
| Max-Age | Specifies how long a cookie remains valid |
| Domain | Defines the domain scope |
| Path | Defines the URL path scope |

### Sessions

A session allows a web application to maintain user-related state across multiple requests.

A common implementation uses a session identifier stored in a browser cookie. The server uses that identifier to retrieve the associated session information.

### Security Risks

Poor cookie and session management can contribute to security issues such as:

- Session hijacking.
- Session fixation.
- Cross-Site Request Forgery (CSRF).
- Exposure of session identifiers.

## 10. Practical Exercise: Inspecting Web Traffic with Chrome DevTools

### Objective

To inspect browser-generated HTTP requests and examine the information exchanged between a browser and external web resources.

### Tools Used

- Google Chrome.
- Chrome Developer Tools.
- Network panel.

### Procedure

1. Open a website in Google Chrome.
2. Open Developer Tools using `F12`.
3. Select the **Network** tab.
4. Reload the webpage.
5. Select a network request.
6. Inspect its request URL, method, status code, request headers and response headers.

### Evidence: HTTP Request Inspection

![HTTP request inspection using Chrome DevTools](screenshots/http-request-inspection.png)

**Observation:**

During the exercise, a request to a Stripe resource was inspected in Chrome DevTools.

The selected request showed:

- **Request Method:** GET
- **Status Code:** 200 OK
- **Cache Status:** From disk cache
- **Remote Address:** 108.156.147.28:443
- **Cache-Control:** max-age=31536000
- **Access-Control-Allow-Origin:** *

The response also included Content-Security-Policy and Alt-Svc headers.

This exercise demonstrated how Chrome DevTools can be used to inspect requests, responses, caching information and response headers associated with resources loaded by a webpage.

*Note: The selected request was a third-party Stripe resource, not the main HTML document of the website. The presence of an individual response header does not, by itself, establish a security vulnerability.*

## 11. Security Relevance

Understanding web communication provides a foundation for identifying and investigating web application security issues.

It helps with:

- Inspecting HTTP requests and responses.
- Understanding how sensitive information is transmitted.
- Identifying insecure communication configurations.
- Understanding cookies, sessions and authentication.
- Analysing web traffic using security testing tools such as Burp Suite.

## 12. Conclusion

This project establishes the fundamental concepts of browser-to-server communication, including DNS resolution, connection establishment, HTTP requests, server responses, HTTPS encryption, HTTP methods, status codes, headers and session management.

The practical Chrome DevTools exercise provided an opportunity to inspect real browser network traffic and examine HTTP response information.

These concepts provide the foundation for further practical work in web application security testing and traffic analysis.

## Next Steps

- Complete additional HTTP request and response inspection.
- Capture evidence of the main HTML document request.
- Set up OWASP Juice Shop for controlled web application security testing.
- Introduce Burp Suite for intercepting and analysing web traffic.
