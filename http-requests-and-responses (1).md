# HTTP requests and responses — theory notes

## 1. What a request contains

| Part | What it means | Worth remembering |
| --- | --- | --- |
| Method | The action the client asks the server to perform. | The same address can support different actions. Reading a note and deleting it can use the same URL. |
| Request target | Identifies the resource. In a typical HTTP/1.1 browser request, this is the path plus any query string. | In `/notes?topic=http#methods`, the server receives `/notes?topic=http`. The browser keeps the fragment `#methods` for navigation within the document. |
| Headers | Named fields that add context, such as the formats the client accepts. | Header names are case-insensitive. `Content-Type` and `content-type` name the same field. |
| Body | Optional content sent to the server, such as JSON, form fields, or a file. | A query string and a body can appear in the same request. They are separate places to carry data. |

## 2. What a response contains

| Part | What it means | Worth remembering |
| --- | --- | --- |
| Status code | A three-digit result for this particular request. | A page can return 200 while one of its images returns 404. Each resource has its own exchange. |
| Headers | Fields describing the content or telling the client how to handle the response. | A response can tell the browser where to go next, how long to keep a copy, or which cookie to store. |
| Body | The returned content, such as HTML, JSON, image bytes, or an error description. | An error response can have a useful body. A successful response can have none. |

**Reading a message.** In HTTP/1.1, a request can begin with `GET /notes HTTP/1.1` and its response with `HTTP/1.1 200 OK`. Headers follow the opening line. A blank line ends the header section. HTTP/2 and HTTP/3 encode messages differently, while methods and status codes keep their meanings.

## 3. Request methods

| Method | Meaning | Worth remembering |
| --- | --- | --- |
| GET | Retrieve a representation of a resource. | Reading the same URL twice can return different content if the resource changes. |
| HEAD | Ask for the headers a GET would generally return. | The response has no body, even when the resource is a large file. |
| POST | Submit content for the target resource to process. | Repeating a submission can create a second order or note. |
| PUT | Create or replace the state of the resource at the target URL. | The client already knows the target URL. Repeating the same replacement has the same intended effect. |
| PATCH | Apply a set of changes to a resource. | Setting a counter to 5 twice and adding 5 twice have different effects. Whether a retry is safe depends on the change. |
| DELETE | Request removal of the association between a URL and its resource. | A second deletion can return 404 even though the intended end state is the same. |
| OPTIONS | Ask about communication options for a target. | Browsers also use it for certain cross-origin permission checks. |
| CONNECT | Ask a proxy to establish a tunnel. | A common use is carrying an HTTPS connection through a proxy. |
| TRACE | Request a diagnostic loopback of the received message. | Its purpose is to show how a request arrived at the recipient. |

**Safe** describes what the client asks for. A safe method such as GET requests a read, even if the server records the visit in a log. **Idempotent** means repeating an identical request has the same intended effect on the server. The response codes or bodies can still differ.

## 4. Headers that are easy to confuse

| Header | Direction | Meaning |
| --- | --- | --- |
| Accept | Usually request | Which response formats the client is prepared to receive. |
| Content-Type | Either | The format of this message’s content, such as application/json or text/html. |
| Content-Encoding | Either | A transformation applied to the content, such as gzip compression. Compressed HTML is still HTML. |
| Authorization | Request | Carries credentials for the request. |
| WWW-Authenticate | Response | Describes an authentication challenge, commonly with 401. |
| Set-Cookie | Response | Asks the browser to store or update a cookie. |
| Cookie | Request | Sends stored cookies that qualify for this request. |
| Location | Response | Can identify a redirect destination or a newly created resource. Its meaning depends on the status code. |

**Worth remembering.** An API client can send JSON in the request body and ask for a different response format. Reading Content-Type on the request tells you what the client sent. Reading it on the response tells you what came back.

## 5. Status codes and their consequences

| Family | Common codes | Worth remembering |
| --- | --- | --- |
| 1xx · informational | 100 Continue | An interim response can precede the final response to the same request. |
| 2xx · success | 200 OK, 201 Created, 202 Accepted, 204 No Content | 201 means a resource was created. With 202, processing can still fail later. A 204 response ends after the headers. |
| 3xx · redirection | 301 and 308 permanent, 302 and 307 temporary, 303 See Other, 304 Not Modified | Following a redirect creates another request. A 304 instead lets the client reuse a stored response body. |
| 4xx · client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests | 401 means the request lacks valid credentials. With 403, the server understood the request and refuses it. With 405, the target exists but does not support that method. |
| 5xx · server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout | 502 and 504 describe a gateway’s exchange with an upstream server. A 504 means the upstream response took too long. |

**Redirect detail.** After submitting a form with POST, a 303 can send the browser to a confirmation page using GET. A 307 or 308 preserves the original method and body when the redirect is followed. With 301 and 302, clients may change POST to GET.

## 6. Caching and conditional requests

| Concept | Theory | Worth remembering |
| --- | --- | --- |
| Freshness | A cache can reuse an eligible stored response while it is fresh. | A page can appear without a new request reaching the original server. |
| Cache-Control | Directives govern storage and reuse. | `no-cache` allows storage but requires validation before reuse. `no-store` tells caches to avoid storing the exchange. |
| ETag | A server supplies a label for a version of a representation. The client can send that label back in If-None-Match. | For a conditional GET, a matching version can produce 304 with no body. A changed version can produce 200 with the current body. |

## 7. Statelessness and sessions

HTTP treats each request independently. A site can still maintain a login session by setting a cookie that identifies a session. The browser sends the cookie on later requests that match its rules, allowing the server to associate those requests with the same session.

**Worth remembering.** Keeping a network connection open and staying logged in are separate mechanisms. A session can continue after the browser opens a new connection.

## References

- [HTTP Semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)
- [HTTP Caching, RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html)
- [The PATCH method, RFC 5789](https://www.rfc-editor.org/rfc/rfc5789.html)
