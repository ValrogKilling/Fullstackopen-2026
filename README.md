[README.md](https://github.com/user-attachments/files/24923440/README.md)
# Soluciones - Parte 0 (Full Stack Open)

Este repositorio contiene los diagramas solicitados para los fundamentos de las aplicaciones web.

## Ejercicio 0.4: Nueva nota (Versión Tradicional)
Cuando se crea una nota, el servidor fuerza una redirección y el navegador recarga todo.

```mermaid
sequenceDiagram
    participant browser
    participant server
    
    Note right of browser: El usuario escribe y hace clic en "Save"

    browser->>server: POST [https://studies.cs.helsinki.fi/exampleapp/new_note](https://studies.cs.helsinki.fi/exampleapp/new_note)
    activate server
    server-->>browser: HTTP 302 (Redirect a /notes)
    deactivate server
    
    browser->>server: GET [https://studies.cs.helsinki.fi/exampleapp/notes](https://studies.cs.helsinki.fi/exampleapp/notes)
    activate server
    server-->>browser: HTML document
    deactivate server
    
    browser->>server: GET [https://studies.cs.helsinki.fi/exampleapp/main.css](https://studies.cs.helsinki.fi/exampleapp/main.css)
    activate server
    server-->>browser: the css file
    deactivate server
    
    browser->>server: GET [https://studies.cs.helsinki.fi/exampleapp/main.js](https://studies.cs.helsinki.fi/exampleapp/main.js)
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: El JS pide el JSON al servidor

    browser->>server: GET [https://studies.cs.helsinki.fi/exampleapp/data.json](https://studies.cs.helsinki.fi/exampleapp/data.json)
    activate server
    server-->>browser: [{ "content": "The Elder Scrolls", "date": "2026-01-28" }, ... ]
    deactivate servers
