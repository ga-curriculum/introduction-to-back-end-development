# Instructor Guide: Introduction to Back-End Development

## Module Overview

In this module, students transition from the visual world of front-end development to the "behind-the-scenes" logic of the server. They will explore how servers handle data, manage client requests, and form the backbone of web applications. The focus is on understanding server-side architecture and the critical roles back-end engineers play in the full-stack ecosystem.

## Learning Objectives

By the end of this session, students will be able to:

* 
**Explain** the structure and function of back-end systems within full-stack web applications.


* **Analyze** the request-response cycle from a server-side perspective.
* 
**Identify** key back-end roles and the technologies (Node.js, Postman) used to interact with servers.



## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| --- | --- | --- |
| **30 min** | **Back-End Architecture** | Define the server's role. Use the "Restaurant" analogy to differentiate between the Front-of-House (Front-end) and the Kitchen (Back-end). |
| **30 min** | **The Request-Response Cycle** | Deep dive into HTTP methods (GET, POST). Use Postman to send a live request to a public API and inspect the JSON response. |
| **15 min** | **Node.js Introduction** | Explain why we use JavaScript on the server. Introduce the V8 engine and the concept of a non-blocking environment. |
| **45 min** | **Lab: Your First Server** | Facilitate the lab where students diagram an interaction and build a minimal HTTP server.

 |

---

## Delivery Notes & Teaching Tips

### 1. Server-Side Foundations

* 
**The "Kitchen" Analogy:** Building on the Front-End module, emphasize that while the Client (Customer) sees the menu, the Server (Kitchen) holds the "secret sauce"—the business logic, database access, and security.


* **Visualizing the Flow:**
* **Concept Check:** Ask students: "If you change the color of a button in DevTools, why doesn't it change for everyone else?" Use this to explain **Persistence**—data stored on a server stays there even after a refresh.



### 2. Tools of the Trade

* **Postman:** Introduce this as the "browser for developers." Show how it allows us to test server logic without needing a finished front-end UI.


* **Node.js:** Clarify that Node.js is a *runtime*, not a language. It allows us to use the JavaScript skills they've already learned to interact with the computer's file system and network.



### 3. Asynchronous Nature

* **The Waiter Analogy:** Explain that a Node.js server is like a waiter who takes an order and immediately moves to the next table while the food cooks, rather than standing still in the kitchen waiting. This introduces the **Event Loop** concept.



---

## Lab Guide: Diagramming and Minimal Servers

**Lab Objective:** Visualize the interaction between a client and server and create a functional, albeit minimal, server using Node.js.

### Setup

* Ensure **Node.js** and **VS Code** are installed.


* Install **Postman** for testing endpoints.



### Lab Steps

1. **Diagramming:** Students use a tool like Lucidchart or a physical whiteboard to draw the path of a "Login" request (Client -> Server -> Database -> Server -> Client).
2. **The Minimal Server:** Use the built-in `http` module.
```javascript
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello from the Back-End!');
});
server.listen(3000, () => console.log('Server running on port 3000'));

```


3. **Verification:** Students must use Postman to send a GET request to `localhost:3000` and confirm they receive the "Hello" message.

### Common Student Issues & Solutions

* **Issue:** "Port already in use."
* *Solution:* Teach students how to kill a process or simply change `3000` to `3001` in their code.


* **Issue:** "I saved the file but the server output didn't change."
* *Solution:* Explain that Node.js processes must be restarted to see code changes (an excellent segue into `nodemon` for the next module).



---

## Resources for the Instructor

* **Reference:** [Node.js Anatomy of an HTTP Transaction](https://www.google.com/search?q=https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/)
* **Reference:** [Postman Learning Center](https://learning.postman.com/docs/getting-started/introduction/)
* **AI Prompt Bank:** * *"Explain the difference between a Web Server and an Application Server to a beginner."*
* *"Give me 5 real-world examples of what a Back-End developer does versus a Front-End developer."*

