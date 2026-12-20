# Web Communication Fundamentals

## Overview

This project documents the fundamental concepts behind how web browsers communicate with web servers. It explores the client-server model, DNS resolution, HTTP and HTTPS protocols, and the exchange of HTTP requests and responses.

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

## 6. Client vs Server

| Client | Server |
|---|---|
| Initiates requests | Receives requests |
| Requests resources | Processes requests |
| Displays returned content | Returns responses |
| Example: Web browser | Example: Web server |

## 7. Practical Tools

The following tools and features are useful for examining web communication:

- **Google Chrome:** Used to access websites.
- **Chrome Developer Tools:** Used to inspect network requests and responses.
- **Network Tab:** Displays requests made by the browser and their corresponding responses.

## 8. Security Relevance

Understanding web communication provides a foundation for identifying and investigating web application security issues.

It helps with:

- Inspecting HTTP requests and responses.
- Understanding how sensitive information is transmitted.
- Identifying insecure communication configurations.
- Understanding cookies, sessions and authentication.
- Analysing web traffic using security testing tools such as Burp Suite.

## 9. Conclusion

This project establishes the fundamental concepts of browser-to-server communication, including DNS resolution, connection establishment, HTTP requests, server responses and HTTPS encryption.

These concepts provide the foundation for further practical work in web application security testing and traffic analysis.

## Next Steps

- Study HTTP methods and their purposes.
- Examine HTTP status codes.
- Understand request and response headers.
- Explore cookies and session management.
- Set up OWASP Juice Shop for controlled web application security testing.
- Introduce Burp Suite for intercepting and analysing web traffic.
