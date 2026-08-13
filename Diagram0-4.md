```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types into the input field and clicks the Save button

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    Note over server: Server gets the note data from request body and saves it to the notes array
    server-->>browser: HTTP 302 (URL Redirect to /exampleapp/notes)
    deactivate server

    Note right of browser: The browser reloads the page due to the 302 redirect

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser runs JavaScript code to fetch the updated JSON data from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "My new note", "date": "2026-8-13" }, ... ]
    deactivate server

    Note right of browser: Browser runs the callback function to render the updated notes (including the new note)
```
