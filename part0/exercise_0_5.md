# Exercise 0.5: Single page app diagram

This diagram shows what happens when a user visits the single-page app version at https://studies.cs.helsinki.fi/exampleapp/spa.

```mermaid
sequenceDiagram
    participant user
    participant browser
    participant server

    user->>browser: Navigates to https://studies.cs.helsinki.fi/exampleapp/spa
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: HTML document (minimal structure)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: JavaScript file (SPA logic)
    deactivate server

    Note right of browser: JavaScript executes and takes control of the page

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON data with all notes
    deactivate server

    Note right of browser: JavaScript renders the entire page content dynamically
    browser-->>user: Shows complete notes app interface
```

## Explanation

In a single-page application (SPA):

1. User navigates to the SPA URL
2. Browser requests the main HTML document (which is minimal)
3. Browser loads CSS for styling
4. Browser loads the SPA JavaScript file (spa.js instead of main.js)
5. JavaScript takes control and dynamically fetches data
6. JavaScript renders the entire application interface
7. No additional page reloads - everything happens within the same page

The key difference from the traditional app is that the HTML document is minimal and JavaScript handles all the rendering and navigation.
