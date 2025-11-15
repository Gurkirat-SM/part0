# Full Stack Open – Part 0

---

## 🧩 Exercise 0.4 – New Note Diagram
This diagram shows what happens when a user creates a new note in the **classic Notes app**.  
Each time a note is added, the page reloads and the browser requests new files from the server.

```mermaid
sequenceDiagram
participant browser
participant server

browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
activate server
server-->>browser: 302 Redirect to /notes
deactivate server

browser->>server: GET /notes
server-->>browser: HTML document

browser->>server: GET /main.css
server-->>browser: CSS file

browser->>server: GET /main.js
server-->>browser: JavaScript file

Note right of browser: The browser executes JavaScript that requests the JSON data containing existing notes

browser->>server: GET /data.json
server-->>browser: JSON data

Note right of browser: The browser renders the notes onto the page
```

---

## 🧩 Exercise 0.5 – New Note (SPA POST)

```mermaid
sequenceDiagram
participant browser
participant server

Note right of browser: User writes a note and clicks Save

browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (JSON data)
activate server
server-->>browser: 201 Created
deactivate server

Note right of browser: Browser updates the notes dynamically without reloading
```

---

## 🧩 Exercise 0.6 – SPA Page Load Diagram

```mermaid
sequenceDiagram
participant browser
participant server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
server-->>browser: HTML document

browser->>server: GET /main.css
server-->>browser: CSS file

browser->>server: GET /spa.js
server-->>browser: JavaScript file

Note right of browser: The browser executes the JavaScript code which requests the JSON data from the server

browser->>server: GET /data.json
server-->>browser: JSON data (list of notes)

Note right of browser: The browser dynamically renders the notes using JavaScript
```
