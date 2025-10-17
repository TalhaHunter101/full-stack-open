# Exercise 0.4: New note diagram

This diagram shows what happens when a user creates a new note on the traditional web app at https://studies.cs.helsinki.fi/exampleapp/notes.

```mermaid
sequenceDiagram
    participant user
    participant browser
    participant server

    user->>browser: Types note content and clicks Save
    browser->>browser: Validates form data
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    server->>server: Processes form data and saves note
    server-->>browser: HTTP 302 Redirect to /notes
    deactivate server

    Note right of browser: Browser follows redirect automatically

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document (with updated note count)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    Note right of browser: Browser executes JavaScript to fetch notes

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: Updated JSON with new note
    deactivate server

    Note right of browser: Browser renders updated notes list
    browser-->>user: Shows updated page with new note
```

## Explanation

When a user creates a new note in the traditional web app:

1. User fills out the form and clicks Save
2. Browser sends a POST request to `/new_note` with the form data
3. Server processes the data, saves the note, and redirects back to `/notes`
4. Browser automatically follows the redirect and requests the notes page again
5. Server sends the updated HTML page
6. Browser loads CSS and JavaScript files
7. JavaScript executes and fetches the updated JSON data
8. Browser renders the updated notes list with the new note
