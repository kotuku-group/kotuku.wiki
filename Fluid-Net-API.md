The Network APIs are stored in the `net` script folder and can be included selectively with the correct `require` statement.

## HTTP Server

The HTTPServer interface provides a comprehensive HTTP service that runs in the background of the calling application. It supports static file serving, directory indexing, security headers, rate limiting, and comprehensive request handling.

The server is designed for security and reliability, implementing features such as path validation, directory traversal protection, rate limiting, and proper error handling.

It can be loaded with the line:

```lua
require 'net/httpserver'
```

## Functions

### net.httpServer()

`server = net.httpServer(Options)`

Creates a new HTTP server instance with the specified configuration options. The server must be started with `server.start()` after creation.

This example creates a basic HTTP server serving files from the `parasol:docs/html/` folder on port 7070:

```lua
require 'net/httpserver'

local server = net.httpServer({
   port = 7070,
   folder = 'parasol:docs/html/'
})

server.start()
```

Valid options to use when defining the server configuration are as follows:

|Option|Description|Default|
|:-|:-|:-|
|folder|**REQUIRED.** The folder containing HTML pages and static files to serve|none|
|port|The port number to listen on|8080|
|bind|Bind to specific IP address (e.g., '127.0.0.1' for localhost only)|all interfaces|
|verbose|Enable verbose logging (true/false)|false|
|timeout|Request timeout in seconds (1-300)|30|
|autoIndex|Enable automatic directory listing (true/false)|true|
|maxRequestSize|Maximum request size in bytes|65536|
|fileChunkSize|File streaming chunk size in bytes|65536|
|rateLimit|Maximum requests per minute per IP (0-1000, 0 = disabled)|100|
|rateLimitWindow|Rate limit window in seconds|60|
|enableCSP|Enable Content-Security-Policy headers (true/false)|true|

## Server Methods

### server.start()

`server.start()`

Starts the HTTP server with the configured settings. The server will begin listening for incoming connections on the specified port and address.

The server provides detailed startup information including:
- Port and bind address
- Document root folder
- Configuration summary (timeouts, limits, security settings)
- Index file preferences
- Rate limiting configuration

### server.stop()

`server.stop()`

Stops the HTTP server and releases all resources. The server socket is closed and garbage collection is triggered to clean up resources.

## Features

### Security

The HTTP server implements comprehensive security measures:

- **Path Validation**: Prevents directory traversal attacks using `../` sequences
- **File Type Restrictions**: Blocks access to executables, configuration files, and hidden files
- **Rate Limiting**: Configurable per-IP request limits to prevent DoS attacks
- **Security Headers**: Automatic addition of CSP, X-Content-Type-Options, X-Frame-Options, and Referrer-Policy headers
- **Input Sanitisation**: URL decoding and canonicalisation to prevent malicious requests

### File Serving

- **MIME Type Detection**: Automatic content-type detection for common file formats including HTML, CSS, JavaScript, images, fonts, audio/video, and documents
- **Streaming Support**: Large files are streamed in configurable chunks to manage memory usage
- **Index Files**: Automatic serving of index files in priority order: index.html, index.htm, default.html, default.htm
- **Directory Listing**: Optional automatic directory browsing with formatted HTML output

### Error Handling

The server provides comprehensive error handling with styled HTML error pages for:
- 400 Bad Request (malformed requests, invalid paths)
- 403 Forbidden (blocked file types, disabled directory listing)
- 404 Not Found (missing files or directories)  
- 405 Method Not Allowed (unsupported HTTP methods)
- 429 Too Many Requests (rate limit exceeded)
- 500 Internal Server Error (file read errors)

### HTTP Compliance

- **HTTP/1.1 Support**: Full HTTP/1.1 protocol implementation
- **Method Support**: GET and HEAD methods supported
- **Header Processing**: Complete request and response header handling
- **Connection Management**: Proper connection lifecycle management
- **Status Codes**: Appropriate HTTP status codes for all response conditions

## Configuration Examples

### Basic File Server

```lua
local server = net.httpServer({
   port = 8080,
   folder = 'parasol:docs/html/',
   verbose = true
})

server.start()
```

### Secure Localhost Server

```lua
local server = net.httpServer({
   port = 3000,
   folder = '/path/to/secure/files/',
   bind = '127.0.0.1',
   autoIndex = false,
   rateLimit = 50,
   timeout = 15
})

server.start()
```

### High-Performance Server

```lua
local server = net.httpServer({
   port = 80,
   folder = '/var/www/html/',
   maxRequestSize = 131072,  -- 128KB
   fileChunkSize = 131072,   -- 128KB chunks
   rateLimit = 200,
   rateLimitWindow = 30,
   enableCSP = false         -- Disable if custom headers needed
})

server.start()
```

