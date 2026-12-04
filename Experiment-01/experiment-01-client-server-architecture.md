# Experiment 1: Client-Server Architecture and HTTP Inspection

**Student:** Shiva Kumar Singh (`2610990769`)  
**Course:** Introduction to Web Technologies (`26CSE0106`)

## 1. Client-Server Model
- **Client (Browser):** Parses URLs, resolves domain names over DNS, establishes a TCP/TLS connection, sends an HTTP request (`GET`, `POST`), and renders HTML, CSS, and assets into the DOM.
- **Server:** Listens on port `80` (HTTP) or `443` (HTTPS), matches routes and headers, and returns a status line, response headers (`Content-Type`, `Cache-Control`), and message body.

## 2. HTTP Methods and Common Status Codes
| Item | Purpose |
| :--- | :--- |
| `GET` / `POST` / `PUT` / `DELETE` | Fetch resource / submit payload / replace resource / delete resource |
| `200 OK` | Request succeeded and body returned |
| `301 Moved Permanently` | Resource moved to a new URL |
| `304 Not Modified` | Cached local asset is still valid |
| `404 Not Found` | Requested path does not exist on server |
| `500 Internal Server Error` | Unhandled server error |

## 3. URL Parts & Relative Paths
`http://127.0.0.1:8000/Experiment-02/experiment-02.html#education`
- **Scheme:** `http` | **Host:** `127.0.0.1` | **Port:** `8000` | **Path:** `/Experiment-02/experiment-02.html` | **Fragment:** `#education`
- Relative URLs (`assets/campus.png`) keep project folders portable across local servers and GitHub Pages.

## 4. Browser DevTools Network Observation
1. Started a local server with `python -m http.server 8000`.
2. Opened **DevTools -> Network** (`F12`), enabled **Disable cache**, and loaded `experiment-02.html`: observed `GET /Experiment-02/experiment-02.html`, status `200 OK`, `text/html; charset=utf-8`, `http/1.1`.
3. Requested `/missing-page.html` and verified `404 File not found`.
