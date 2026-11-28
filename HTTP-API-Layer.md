# HTTP API Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/api/api_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go)
- [go/internal/api/events.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go)
- [go/internal/api/http.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/http.go)
- [go/internal/api/routes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go)

</details>



## Purpose and Scope

The HTTP API Layer, implemented in Go under [go/internal/api](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api), provides the HTTP and in-process request handling bridge for Cipherkeep [go/internal/api/api_test.go:26-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L26-L28). It encompasses `server.go`, `http.go`, `routes.go`, and `events.go` to handle bearer-token authentication, loopback host validation, CRUD endpoints across all collections, metadata queries, full-text search, Server-Sent Events (SSE) streaming, static user interface asset serving, and locked handler behavior when the vault is encrypted [go/internal/api/server.go:1-120](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L1-L120), [go/internal/api/routes.go:59-80](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L80), [go/internal/api/events.go:27-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L27-L74).

Sources: [go/internal/api/api_test.go:26-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L26-L28), [go/internal/api/server.go:1-120](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L1-L120), [go/internal/api/routes.go:59-80](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L80), [go/internal/api/events.go:27-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L27-L74)

---

## Server Architecture & Request Routing

The core of the HTTP layer is the `Server` struct managed via `New(o Options)` [go/internal/api/api_test.go:70-78](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L70-L78). Depending on whether the library vault is locked or unlocked, the server switches between an unprivileged locked handler (limiting routes to vault unlock and status checks) and a full `openHandler` [go/internal/api/routes.go:59-80](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L80).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        HTTPClient["HTTP Client / Wails Shell"]
        InProcessBridge["In-Process Call Handler"]
    end

    subgraph "CodeEntitySpace"
        ServerStruct["Server struct in server.go"]
        ServeHTTPMethod["Server.ServeHTTP()"]
        CheckLoopback["checkLoopback()"]
        RouteOpen["openHandler() in routes.go"]
        RouteLocked["vaultRoutes / lockedHandler"]
    end

    HTTPClient -->|HTTP Request| ServeHTTPMethod
    InProcessBridge -->|Direct ServeHTTP| ServeHTTPMethod
    ServeHTTPMethod --> CheckLoopback
    CheckLoopback -->|Unlocked| RouteOpen
    CheckLoopback -->|Locked / Auth Required| RouteLocked

    style ServerStruct fill:none,stroke:#000,stroke-width:1px
    style ServeHTTPMethod fill:none,stroke:#000,stroke-width:1px
    style RouteOpen fill:none,stroke:#000,stroke-width:1px
```

Sources: [go/internal/api/routes.go:59-80](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L80), [go/internal/api/api_test.go:70-78](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L70-L78)

---

## Authentication, Token Validation & Loopback Protection

The server supports two distinct operational security modes for incoming requests:
1. **In-Process Desktop Mode**: When called directly by the Wails desktop shell, requests require no port, no token, and accept any host header [go/internal/api/api_test.go:87-108](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L87-L108).
2. **Loopback & Token Mode**: When exposed via HTTP sockets, requests must originate from loopback IP addresses (`127.0.0.1`, [::1], or `localhost`) with a valid `Authorization: Bearer <token>` header [go/internal/api/api_test.go:110-139](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L110-L139).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        IncomingReq["Incoming HTTP Request"]
        TokenAuth["Bearer Token Validation"]
        HostCheck["Loopback Host Assertion"]
    end

    subgraph "CodeEntitySpace"
        ServeHTTP["Server.ServeHTTP()"]
        CheckLoopbackFunc["checkLoopback()"]
        VerifyToken["Authorization Header Check"]
    end

    IncomingReq --> ServeHTTP
    ServeHTTP --> CheckLoopbackFunc
    CheckLoopbackFunc --> HostCheck
    HostCheck --> TokenAuth
    TokenAuth -->|Invalid Token| Reject401["Return 401 Unauthorized"]
    TokenAuth -->|Valid Token| ProcessRoute["Dispatch to Router"]

    style ServeHTTP fill:none,stroke:#000,stroke-width:1px
    style CheckLoopbackFunc fill:none,stroke:#000,stroke-width:1px
```

Sources: [go/internal/api/api_test.go:87-139](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L87-L139), [go/internal/api/api_test.go:26-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L26-L28)

---

## Request Parsing, JSON Handling & Error Taxonomy

Request bodies and query parameters are processed via `http.go`. 
- **Body Decoding**: `readBody` enforces a 20 MB payload limit (`bodyLimit`), validates `application/json` structures, and handles `text/plain` inputs [go/internal/api/http.go:24-134](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/http.go#L24-L134).
- **Error Formatting**: `writeError` catches domain errors, validation errors, and unexpected exceptions, formatting them into a uniform JSON response structure `{error: {code, message, requestId, details}}` [go/internal/api/http.go:73-87](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/http.go#L73-L87).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        PayloadParsing["JSON Body Decoding & Validation"]
        ErrorMapping["Unified Error Response Formatting"]
    end

    subgraph "CodeEntitySpace"
        ReadBodyFn["readBody() in http.go"]
        WriteErrorFn["writeError() in http.go"]
        AppErrAs["apperr.As() / ValidationError"]
    end

    PayloadParsing --> ReadBodyFn
    ReadBodyFn -->|Malformed JSON| WriteErrorFn
    ErrorMapping --> WriteErrorFn
    WriteErrorFn --> AppErrAs

    style ReadBodyFn fill:none,stroke:#000,stroke-width:1px
    style WriteErrorFn fill:none,stroke:#000,stroke-width:1px
```

Sources: [go/internal/api/http.go:24-134](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/http.go#L24-L134), [go/internal/api/http.go:73-87](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/http.go#L73-L87)

---

## Real-Time Event Stream / Server-Sent Events

Live state changes are broadcast to connected UI clients using Server-Sent Events (SSE) implemented in `events.go` [go/internal/api/events.go:27-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L27-L74).
- **Subscription**: `serveEvents` subscribes to the library's event channel via `lib.Subscribe()` [go/internal/api/events.go:28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L28).
- **Keep-Alive Pings**: A ticker (`pingEvery`) sends comment pings (`: ping\n\n`) every 25 seconds to prevent intermediate proxies or web views from dropping idle connections [go/internal/api/events.go:11-12](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L11-L12), [go/internal/api/events.go:54-71](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L54-L71).
- **Event Forwarding**: Entity changes are formatted with `eventData` and streamed with appropriate `text/event-stream` and `no-store` caching headers [go/internal/api/events.go:15-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L15-L24), [go/internal/api/events.go:30-33](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L30-L33).

Sources: [go/internal/api/events.go:11-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/events.go#L11-L74)

---

## Static UI Serving & Security Headers

When static UI assets are bundled into the server (via `fs.FS`), `server.go` serves the single-page application and injects hardened security headers:
- **Content Security Policy (CSP)**: Restricts frame ancestors (`frame-ancestors 'none'`) and script execution sources [go/internal/api/api_test.go:135-136](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L135-L136).
- **No-Store Caching**: Prevents caching on sensitive API and meta responses [go/internal/api/api_test.go:93](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L93).

Sources: [go/internal/api/server.go:1-120](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L1-L120), [go/internal/api/api_test.go:93](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L93), [go/internal/api/api_test.go:135-136](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L135-L136)

---
