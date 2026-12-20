# HTTP Web Server, Caching Proxy, Multi-Threaded Server & Custom Framing Protocol

A Python socket-programming project implementing an HTTP/1.1 web server (`server.py`), a caching proxy server (`proxy_server.py`), a multi-threaded web server (`thread-server.py`), and a custom multiplexed framing client/server (`frame-server.py` / `frame-client.py`) designed to mitigate application-level Head-of-Line (HOL) blocking.

---

## Table of Contents

- [Project Components](#project-components)
- [1. HTTP/1.1 Web Server (`server.py`)](#1-http11-web-server-serverpy)
  - [Supported HTTP Status Codes](#supported-http-status-codes)
  - [Browser & `curl` Verification](#browser--curl-verification)
- [2. Caching Proxy Server (`proxy_server.py`)](#2-caching-proxy-server-proxy_serverpy)
  - [Architecture](#architecture)
  - [How It Works](#how-it-works)
  - [Testing the Proxy Server](#testing-the-proxy-server)
- [3. Multi-Threaded Web Server (`thread-server.py`)](#3-multi-threaded-web-server-thread-serverpy)
  - [Key Changes](#key-changes)
  - [Performance Benchmark](#performance-benchmark)
- [4. Mitigating HOL Blocking with Frames (`frame-server.py` & `frame-client.py`)](#4-mitigating-hol-blocking-with-frames-frame-serverpy--frame-clientpy)
  - [Custom Protocol & Request Format](#custom-protocol--request-format)
  - [Frame Header Structure (9 Bytes)](#frame-header-structure-9-bytes)
  - [How to Test](#how-to-test)

---

## Project Components

| File | Description |
| --- | --- |
| `server.py` | Single-threaded HTTP/1.1 origin web server listening on port `9090`. |
| `proxy_server.py` | Caching HTTP proxy server listening on port `8888`, forwarding requests to `127.0.0.1:9090`. |
| `thread-server.py` | Multi-threaded HTTP/1.1 web server handling concurrent client connections with `threading`. |
| `frame-server.py` | Multi-threaded TCP file server using a simplified 9-byte framing protocol and round-robin scheduling. |
| `frame-client.py` | Client for requesting multiple files over a single TCP connection and reassembling them under `received/`. |

---

## 1. HTTP/1.1 Web Server (`server.py`)

### Supported HTTP Status Codes

| Status Code | Logic | Test Command |
| --- | --- | --- |
| **200 OK** | Sent when the requested file exists and is accessible. | `curl -i http://localhost:9090/test.html` |
| **304 Not Modified** | Sent when the file has not changed since the timestamp in the `If-Modified-Since` header. | `curl -i -H "If-Modified-Since: Sun, 30 Aug 2026 12:00:00 GMT" http://localhost:9090/test.html` |
| **403 Forbidden** | Sent when the client attempts to access a disallowed file. | `curl -i http://localhost:9090/forbidden.html` |
| **404 Not Found** | Sent when the requested file does not exist. | `curl -i http://localhost:9090/missing.html` |
| **505 HTTP Version Not Supported** | Sent when the client uses an HTTP version the server cannot handle. | `curl -i --http1.0 http://localhost:9090/test.html` |

### Browser & `curl` Verification

#### Browser Output (`http://localhost:9090/test.html`)
![Browser 200 OK](images/browser_test_200_ok.png)

#### `200 OK`
![curl 200 OK](images/curl_200_ok.png)

#### `304 Not Modified`
![curl 304 Not Modified](images/curl_304_not_modified.png)

#### `403 Forbidden`
![curl 403 Forbidden](images/curl_403_forbidden.png)

#### `404 Not Found`
![curl 404 Not Found](images/curl_404_not_found.png)

#### `505 HTTP Version Not Supported`
![curl 505 HTTP Version Not Supported](images/curl_505_http_version.png)

---

## 2. Caching Proxy Server (`proxy_server.py`)

### Architecture

Unlike a standard web server, the proxy server acts as **both a server and a client**: it accepts HTTP requests from clients on port `8888` and forwards requests to the origin server predefined at `127.0.0.1:9090`. Clients only need to know the proxy's address and port:

```bash
curl -i http://localhost:8888/test.html
```

![Proxy Server Architecture](images/proxy_server_diagram.png)

### How It Works

1. **Receive Request & Extract Path** – Listens on port `8888`, accepts the client connection, and extracts the requested path (e.g., `/test.html`).
2. **Map to Local Cache** – Maps the path to `cache/<filename>` (creating the `cache/` directory automatically if needed).
3. **Handle Cache Miss** – If the file is not cached, the proxy sends a standard `GET` request to `127.0.0.1:9090`:
   - On `200 OK`, it extracts the body, saves it to `cache/test.html`, and returns it to the client.
   - Error responses (`403 Forbidden`, `404 Not Found`) are forwarded to the client and **not** cached.
4. **Handle Cache Hit (Conditional Request)** – If a cached copy exists, the proxy reads its last-modified timestamp, formats it as an HTTP date, and sends a conditional request with `If-Modified-Since` to the origin server:
   - On `304 Not Modified`, the proxy serves the local cached copy to the client as a full `200 OK` response.
   - On `200 OK`, the origin file has been updated, so the proxy downloads the new body, replaces the cached file, and returns it to the client.
5. **Close Connections** – Both the client and origin connections are closed once the response completes.

### Testing the Proxy Server

Open three separate terminals:

```bash
# Terminal 1: Origin server (port 9090)
python3 server.py

# Terminal 2: Proxy server (port 8888)
python3 proxy_server.py

# Terminal 3: Client request
curl -i http://localhost:8888/test.html
```

![Proxy Server Test Output](images/proxy_server_test.png)

---

## 3. Multi-Threaded Web Server (`thread-server.py`)

### Key Changes

The original `server.py` is single-threaded and finishes each request completely before accepting the next connection. `thread-server.py` improves concurrency using Python's `threading` module:

- **Per-Connection Threads** – Each accepted client connection is dispatched to a dedicated thread running `handle_client(client_connection, client_address)`.
- **Request Encapsulation** – `handle_client` parses the request, validates the HTTP version, handles `200`, `304`, `403`, `404`, and `505` responses, sends the file, and guarantees cleanup via a `finally: client_connection.close()` block.
- **Larger Connection Backlog** – Increased `listen_socket.listen(10)` so the OS buffers more incoming connections during bursts.

### Performance Benchmark

Both servers were tested with **100 total requests** at a **concurrency of 10**:

```bash
/usr/bin/time -p sh -c 'seq 1 100 | xargs -P10 -I{} curl -sS --fail -o /dev/null http://localhost:9090/test.html'
```

| Server Implementation | `real` (s) | `user` (s) | `sys` (s) |
| --- | --- | --- | --- |
| Single-threaded (`server.py`) | `2.11` | `0.32` | `0.41` |
| Multi-threaded (`thread-server.py`) | `0.19` | `0.36` | `0.54` |

The multi-threaded server completed the 100-request workload in **0.19 s** compared to **2.11 s** for the single-threaded version.

---

## 4. Mitigating HOL Blocking with Frames (`frame-server.py` & `frame-client.py`)

To reduce application-level Head-of-Line (HOL) blocking when transferring large and small files together, `frame-server.py` and `frame-client.py` implement a simplified HTTP/2-inspired framing protocol over a single TCP connection (while retaining multi-threading support).

![HTTP/2 Framing Diagram](images/http2_framing_diagram.png)

### Custom Protocol & Request Format

The client sends a plain-text request starting with `FILES <count>`, followed by one file path per line, terminated by a blank line:

```text
FILES 2
big.txt
small.txt

```

Each requested file is assigned a **Stream ID** starting at `1`. Missing files return a `404 Not Found` stream error, and path-traversal attempts return `403 Forbidden`.

### Frame Header Structure (9 Bytes)

Each file is split into chunks of up to **512 bytes**, prefixed with a 9-byte network-byte-order header (`!IIB`):

| Field | Size | Description |
| --- | --- | --- |
| **Stream ID** | 4 bytes | Identifies which file stream the frame belongs to. |
| **Payload Length** | 4 bytes | Length of the payload (`0`–`512` bytes). |
| **Flags** | 1 byte | `0`: normal data frame · `1`: end of stream · `2`: error · `3`: error and end of stream. |
| **Payload** | 0–512 bytes | Chunk of file data (or error text). |

Using **round-robin scheduling**, the server sends one frame from each active stream per round so smaller files (`small.txt`) can finish before larger ones (`big.txt`). The client reassembles each stream incrementally under `received/`.

### How to Test

```bash
# Terminal 1: Start the framing server
python3 frame-server.py

# Terminal 2: Request files with the client
python3 frame-client.py big.txt small.txt
```

![Frame Server and Client Test Output](images/frame_server_client_test.png)
