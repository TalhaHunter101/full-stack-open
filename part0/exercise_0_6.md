# Exercise 0.6: New note in Single page app diagram

This diagram shows what happens when a user creates a new note using the single-page version of the app.

```mermaid
sequenceDiagram
    participant user
    participant browser
    participant server

    user->>browser: Types note content and clicks Save
    browser->>browser: JavaScript validates form data
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server->>server: Processes and saves the new note
    server-->>browser: JSON response with new note data
    deactivate server

    Note right of browser: JavaScript receives response and updates the page

    browser->>browser: JavaScript adds new note to the existing list
    browser->>browser: JavaScript updates the DOM without page reload
    browser-->>user: Shows updated notes list with new note (no page refresh)
```

## Explanation

When creating a new note in the single-page app:

1. User fills out the form and clicks Save
2. JavaScript handles the form submission (no traditional form POST)
3. Browser sends a POST request to `/new_note_spa` with JSON data
4. Server saves the note and returns JSON response with the new note
5. JavaScript receives the response and updates the page content
6. The page updates dynamically without any page reload or redirect
7. User sees the new note added to the list immediately

The key difference from the traditional app is that there's no page reload or redirect - everything happens dynamically within the same page using JavaScript.
