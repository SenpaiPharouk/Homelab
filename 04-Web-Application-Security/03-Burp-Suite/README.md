# Introducing Burp Suite

## 1. Overview

This project documents my introduction to Burp Suite Community Edition as part of my Web Application Security homelab.

Burp Suite is a web application security testing platform that allows security testers to inspect and manipulate HTTP traffic between a browser and a web application.

For this exercise, I used Burp Suite to explore web traffic generated while interacting with OWASP Juice Shop, an intentionally vulnerable web application hosted inside my isolated VirtualBox lab.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Testing machine | Kali Linux |
| Web application host | Ubuntu Server |
| Testing tool | Burp Suite Community Edition |
| Target application | OWASP Juice Shop |
| Application URL | `http://192.168.50.20:3000` |
| Kali IP address | `192.168.50.10` |
| Ubuntu Server IP address | `192.168.50.20` |
| Virtual network | VirtualBox Internal Network (`intnet`) |

## 3. Objectives

The objectives of this exercise were to:

- Understand the purpose of Burp Suite.
- Explore the Proxy feature.
- Access OWASP Juice Shop through Burp's built-in browser.
- Intercept and inspect HTTP requests.
- Examine HTTP request and response information.
- Explore HTTP History.
- Become familiar with the Repeater feature.
- Understand how Burp Suite supports web application security testing.

## 4. Tools Used

- Kali Linux
- Burp Suite Community Edition
- OWASP Juice Shop
- Ubuntu Server
- Docker
- Oracle VirtualBox

## 5. Practical Activities

### 5.1 Launching Burp Suite

I launched Burp Suite on my Kali Linux virtual machine.

I selected a temporary project and used the default Burp configuration.

Burp Suite Community Edition was used throughout this exercise.

### 5.2 Configuring the Testing Browser

I opened Burp Suite's built-in browser.

The built-in browser is configured to route its web traffic through Burp Proxy, allowing requests and responses to be inspected.

I then accessed the Juice Shop application:

`http://192.168.50.20:3000`

### 5.3 Exploring the Proxy

I explored the Proxy feature and its interception functionality.

Burp Proxy acts as an intermediary between the browser and the web application.

With interception enabled, Burp can pause requests before they are forwarded to the server. This allows a tester to inspect a request before deciding whether to forward or modify it.

I also explored the difference between enabling and disabling interception.

### 5.4 Inspecting HTTP History

I opened Proxy → HTTP history to review the traffic generated while interacting with Juice Shop.

HTTP History provided information about requests and responses, including:

- HTTP methods.
- Requested URLs and paths.
- Request headers.
- Response headers.
- HTTP status codes.
- Response content.

Some requests observed during the exercise included:

`GET / HTTP/1.1`

`GET /api/Challenges/?name=Score%20Board HTTP/1.1`

These requests demonstrated how a web application communicates with its server and retrieves resources and application data.

### 5.5 Examining HTTP Requests and Responses

I selected individual entries from HTTP History and examined their request and response details.

One of the requests showed a successful HTTP response (`200 OK`).

I also observed other responses during testing, including `400 Bad Request` and `404 Not Found`.

These responses helped me understand that different HTTP status codes communicate different outcomes of a client-server interaction.

A status code alone does not establish that a security vulnerability exists.

### 5.6 Exploring Repeater

I explored the Repeater feature and moved a captured request into the Repeater interface.

Repeater allows security testers to resend HTTP requests and examine how an application responds.

It is useful when testing how an application handles different request parameters, headers and values.

This exercise introduced me to the Repeater workflow. Further practical testing will be covered in subsequent web application security exercises.

### 5.7 Exploring Target and Site Map

I also explored Target → Site map.

The Site map provides a structured view of resources identified while browsing an application through Burp Suite.

It helps testers understand the application's exposed paths and resources.

## 6. Key Observations

During this exercise, I learned that:

- Burp Suite can capture and inspect HTTP traffic through its Proxy feature.
- HTTP History provides a record of browser requests and server responses.
- Requests contain information such as methods, URLs and headers.
- Responses contain status codes, headers and returned content.
- Repeater provides a way to resend requests for further examination.
- The Site map helps organise resources discovered during browsing.

## 7. Limitations

This exercise was an introduction to Burp Suite Community Edition.

Some advanced features available in Burp Suite Professional are not available in the Community Edition.

The exercise focused on understanding the interface and inspecting web traffic rather than conducting a complete vulnerability assessment.

## 8. Security Scope

All activities were conducted against my own OWASP Juice Shop instance running inside an isolated VirtualBox lab environment.

No third-party systems or applications were targeted.

## 9. Conclusion

This exercise gave me practical exposure to Burp Suite and helped me understand how web application security testers inspect communication between browsers and web servers.

It also provided a foundation for further learning in HTTP request manipulation, web application testing and vulnerability assessment.

**Next step:** Continue exploring HTTP requests and use Burp Suite to perform controlled web application security tests against OWASP Juice Shop.

## 10. Video Demonstration

The practical demonstration for this project is available below.

**Introducing Burp Suite — Web Application Security**

The video covers:

- Launching Burp Suite Community Edition.
- Accessing OWASP Juice Shop through Burp's built-in browser.
- Exploring Burp Proxy and HTTP interception.
- Inspecting HTTP requests and responses.
- Reviewing HTTP History.
- Exploring the Repeater feature.
- Exploring the Target Site map.

[Watch the demonstration](video/introducing-burp-suite.mp4)
