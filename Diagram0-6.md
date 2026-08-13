```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a note and clicks the Save button

    Note right of browser: JS code adds new note to local array, clears input field, and redraws note list on DOM

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (JSON payload)
    activate server

    server-->>browser: 201 Created ({"message":"note created"})
    deactivate server
```
