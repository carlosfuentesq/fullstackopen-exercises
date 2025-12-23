```mermaid
    sequenceDiagram
        participant browser
        participant server

        browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
        activate server
        server-->>browser: HTTP status code 201 and a JSON: {"message":"note created"}
        deactivate server

        Note right of browser: The response is not a redirect this time, the JavaScript file updates the notes on the same page
```