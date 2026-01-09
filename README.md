# Introduction to Back-End Development

**Session Time:** 120 minutes 

-----

## Table of Contents

1.  Concepts
2.  Defining the Back-End
3.  The Client-Server Architecture
4.  Tools of the Trade
5.  Lab: Diagram & Build a Server
6.  Wrap-Up and Reflection

-----

## Learning Objectives

Upon completion of this session, participants will be able to:

  * **Explain** the structure and function of back-end systems within full-stack web applications.
  * **Differentiate** between client-side and server-side responsibilities.
  * **Demonstrate** a basic understanding of the request-response cycle.

-----

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Concept I** | What is Back-End Development? | 30 |
| **Concept II** | Client-Server Architecture & Tools | 45 |
| **Practical Lab** | Lab: Diagram & Build a Server | 45 |
| **Total** | | **120 minutes** |

## 1. Concepts

### Back-end development
Back-end development involves managing the server that hosts the website, as well as the application’s data and logic. Back-end developers work on server-side programming, ensuring that data is processed correctly and the appropriate responses are sent back to the front end. They commonly use languages and technologies like Node.js, Python, and databases such as MySQL, PostgreSQL, and MongoDB.

![Building blocks](./assets/the-building-blocks.png)

### The role of a back-end developer
A back-end developer has the skills to work on back-end of a web application. 
This development encompasses the major business logic process of building a web application: from server-side programming to database management.

###  Why back-end development?
Back-end development adds a layer of security and reliability to applications because code running in a back-end application is more controlled than code running in a front-end. This is because users can see and change front-end behavior on their own devices. In contrast, they cannot see the code or observe the behavior of a back-end application.

Therefore, when we need to carry out actions that we need to place more trust in, such as interacting with a database or handling user authentication, we handle those tasks from the back-end. Beyond this, back-end applications have a couple of other benefits:

- **Build once - serve many apps**: A single back-end application can serve many different front-end applications. For example, you might use the same back-end to interact with a front-end web app and a front-end mobile app.
- **Performance**: A back-end application is likely running on a more powerful device than a front-end application, meaning more performance intensive operations can be offloaded to it.

## 2\. Defining the Back-End

**Learning objective:** Explain the structure and function of back-end systems within web applications.

### The Car Analogy

To understand how a web application works, think of a modern car.

* **The Front-End (The Dashboard):** This is the interior of the car—the steering wheel, the pedals, the radio, and the dashboard gauges. It is designed for the driver (the user) to touch and interact with. It looks good and provides controls.
* **The Back-End (The Engine):** This is everything under the hood—the engine block, the transmission, the fuel injectors, and the electrical wiring. You don't see it while driving, but without it, the dashboard controls would do nothing. The engine powers the movement.



```mermaid
graph LR
    A[Driver / User] -->|Interacts with| B(Dashboard / Front-End)
    B -->|Sends Signals| C{Engine / Back-End}
    C -->|Burns Fuel| D[Fuel Tank / Database]
    C -->|Generates Power| E[Motion / Response]
    
    style B fill:#e1f5fe,stroke:#01579b
    style C fill:#ffebee,stroke:#b71c1c

```

### What Does the Back-End Do?

Just as a gas pedal doesn't make the car move on its own (it simply signals the engine to do so), the front-end of a website doesn't process data on its own. It signals the back-end to do the heavy lifting.

* **Logic (The Engine):** The back-end determines *how* things happen. If you press the gas, the engine calculates how much air and fuel to mix. Similarly, if you click "Log In," the back-end verifies your password encryption.
* **Data (The Fuel):** The engine pulls fuel from the tank. The back-end pulls information from the **Database**.



### Practical Examples

| User Action (Front-End) | Back-End "Engine" Work | Result |
| --- | --- | --- |
| **Search:** User types "Headphones" in a search bar. | The server receives the text "Headphones," queries the database for matches, filters by price, and sorts by popularity. | A list of products appears on the screen. |
| **Sign Up:** User fills out a registration form. | The server checks if the email already exists, encrypts the password for security, and saves the new user to the database. | "Welcome!" message is displayed. |
| **Upload:** User uploads a profile picture. | The server receives the file, compresses it to save space, and stores it in a file storage system. | The new image appears on the profile page. |


-----

## 3\. The Client-Server Architecture

**Learning objective:** Explain the structure and function of back-end systems within full-stack web applications.

### The Core Conversation

Back-end development revolves around the relationship between the **Client** and the **Server**.

* **The Client:** The browser or mobile app requesting data.
* **The Server:** The computer program (which you will write!) that listens for requests and sends back data.

When you visit a website, a conversation happens:

1.  **Request:** The client asks, "May I have the user profile for User ID 101?"
2.  **Processing:** The server checks if the request is valid, asks the database for User 101, and formats the data.
3.  **Response:** The server replies, "Here is the data for User 101," or "Error: User not found."

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Server (Node.js)
    participant DB as Database

    Note left of C: User clicks "My Profile"
    C->>S: 1. HTTP Request (GET /profile/101)
    
    Note right of S: Validates Request
    S->>DB: 2. Query (SELECT * FROM users WHERE id=101)
    DB-->>S: 3. Return Data (User Object)
    
    Note right of S: Formats Response (JSON)
    S-->>C: 4. HTTP Response (Status 200 OK)
    
    Note left of C: Browser renders profile

```

### Key Components

* **Protocol (HTTP):** The language the client and server use to speak to each other.
* **Database:** Where the data lives permanently (e.g., PostgreSQL, MongoDB).
* **Server Logic:** The code that acts as the "middleman" between the client and the database.

---

## 4. Tools of the Trade

To build these systems, we need a specific set of tools. For this course, we will focus on the JavaScript ecosystem.

| Tool | Purpose | Role in Stack |
| --- | --- | --- |
| **VS Code** | A code editor for writing your JavaScript/Node.js code. | Development Environment |
| **Node.js** | A runtime that allows JavaScript to run on a server (outside the browser). | Server Runtime |
| **Postman** | A tool to send requests to your server without needing a front-end website. | Testing & Debugging |

Note: These tools are required for this module.

---

## 5. Lab: Diagram & Build a Server

**Learning objective:** Diagram a client-server interaction and build a minimal HTTP server that returns a text response.

### Overview

In this lab, you will visualize how the web works and then write your very first line of back-end code using Node.js.

### Part 1: Conceptual Diagramming

1. Open a drawing tool (like Excalidraw) or use pen and paper.
2. **Scenario:** A user logs into a banking app.
3. **Task:** Draw the flow of data.
* Identify the **Client** (Phone app).
* Identify the **Server** (Bank API).
* Identify the **Database** (Account Records).
* Draw arrows showing the **Request** (Credentials) and **Response** (Account Balance).



### Part 2: Building a Minimal HTTP Server

We will create a server that simply says "Hello, World" when visited.

1. **Setup:** Create a folder named `my-first-server` and open it in **VS Code**.
2. **Create File:** Create a file named `server.js`.
3. **Code:** Enter the following Node.js code:

```javascript
const http = require('http');

// Create the server
const server = http.createServer((req, res) => {
  res.statusCode = 200; // Status OK
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello from the Back-End!'); // The Response
});

// Listen on port 3000
server.listen(3000, () => {
  console.log('Server running at http://localhost:3000/');
});

```

4. **Run:** Open the terminal in VS Code and type `node server.js`.
5. **Test:** Open your browser and go to `http://localhost:3000`. You should see your message!

---

## 6. Wrap-Up and Reflection

**Discussion Questions:**

1. In your own words, what is the main responsibility of the server in the client-server model?
2. Why do we need a tool like **Postman** if we have a web browser? (Hint: Can a browser easily send 'POST' data without a form?)
3. Looking at the code in Part 2, what do you think `res.end()` does?

---

## Resources

* [Node.js Documentation](https://nodejs.org/en/docs/)
* [MDN: Client-Server Overview](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Introduction)
* [Postman Learning Center](https://learning.postman.com/docs/getting-started/introduction/)

