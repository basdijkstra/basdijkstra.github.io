---
title: What's fixed in RestAssured.Net 5.2.0
layout: post
permalink: /whats-fixed-in-rest-assured-net-5-2-0/
categories:
  - Development
tags:
  - RestAssured.Net
  - Claude
---
Last week, I released [version 5.2.0](https://www.nuget.org/packages/RestAssured.Net/5.2.0){:target="_blank"} of [RestAssured.Net](https://github.com/basdijkstra/rest-assured-net){:target="_blank"}. It contains fixes for no less than 23 issues, the largest number of bug fixes in a single release by a long margin.

All 23 bugs were found and fixed by Claude, under my strict supervision. I will describe the process I used to find and fix the issues in more detail in an upcoming [newsletter](/newsletter/) issue, but I think it could be useful to give a short overview of all the fixes in 5.2.0 beyond what's in the [CHANGELOG](https://github.com/basdijkstra/rest-assured-net/blob/main/CHANGELOG.md){:target="_blank"}, so here goes.

### Sending requests

- **Requests without a body no longer send a JSON content type** ([#161](https://github.com/basdijkstra/rest-assured-net/issues/161){:target="_blank"})
GET, DELETE and HEAD requests (and any other request without a body) used to be sent with `Content-Type: application/json` and an empty body, which some servers, gateways and firewalls reject. Requests without a body are now sent without one, so what goes over the wire is what you wrote in your test.

- **Values in the request now take precedence over the request specification** ([#153](https://github.com/basdijkstra/rest-assured-net/issues/153){:target="_blank"}, [#179](https://github.com/basdijkstra/rest-assured-net/issues/179){:target="_blank"}) When a header, content type or other setting was set both in a `RequestSpecification` and in the request itself, the specification won. It's now the other way around: a specification provides defaults, and the request can always override them.

- **The path in a base URI is no longer dropped** ([#160](https://github.com/basdijkstra/rest-assured-net/issues/160){:target="_blank"})
`WithBaseUri("http://host/api")` silently ignored the `/api` part, so requests went to the wrong path. The path is now included, and the `BaseUri` property of the specification shows the URI you configured.

- **Relative endpoints with a query string are sent to the right path** ([#159](https://github.com/basdijkstra/rest-assured-net/issues/159){:target="_blank"})
  With a request specification, `Get("/users?id=1")` was sent to `/users%3Fid=1`, because the question mark was encoded as part of the path. The query string is now sent as a query string.

- **Trailing slashes in endpoints are kept** ([#172](https://github.com/basdijkstra/rest-assured-net/issues/172){:target="_blank"})
  With a request specification, `Get("/users/")` was sent to `/users`. Some APIs treat these as different resources, so the slash is now kept.

- **Collections in query parameters send their values** ([#167](https://github.com/basdijkstra/rest-assured-net/issues/167){:target="_blank"})
  Passing a list as a query parameter value sent the name of the collection type (`System.Collections.Generic.List...`) instead of its contents. Each value is now sent as a separate parameter, for example `?id=1&id=2`.

- **Square brackets that aren't path parameters are left alone** ([#154](https://github.com/basdijkstra/rest-assured-net/issues/154){:target="_blank"})
  Any text between square brackets in an endpoint, such as `filter[name]=x`, was treated as a path parameter placeholder. Only placeholders for path parameters you actually supplied are replaced now, and their values are no longer HTML-encoded.

- **Basic authentication supports non-ASCII characters** ([#168](https://github.com/basdijkstra/rest-assured-net/issues/168){:target="_blank"})
  Credentials were encoded as ASCII, so characters like `ü` or `€` were sent as `?` and authentication failed. Credentials are now encoded as UTF-8.

- **Your own cookies are no longer modified** ([#175](https://github.com/basdijkstra/rest-assured-net/issues/175){:target="_blank"}, [#183](https://github.com/basdijkstra/rest-assured-net/issues/183){:target="_blank"})
  A `Cookie` object passed to a request was changed while the request was sent: its domain was set to the request host. A cookie reused for another host then silently wasn't sent. RestAssured.Net now works on a copy, and request cookies are logged with the domain they're actually sent for.

### Using your own HttpClient

- **Timeouts, cookies and other settings now work with your own HttpClient** ([#156](https://github.com/basdijkstra/rest-assured-net/issues/156){:target="_blank"})
  When you passed your own `HttpClient`, timeouts and cookies were silently ignored, and setting a timeout could even crash on a client that had already been used. Timeouts and cookies now work without changing your client. Proxy, SSL and NTLM settings can't be applied to a client you created yourself, so setting them on the request now throws a clear exception instead of being ignored; settings from a specification or the global configuration log a warning.

### Verifying and extracting responses

- **Cookie checks only pass for cookies the server actually set** ([#155](https://github.com/basdijkstra/rest-assured-net/issues/155){:target="_blank"})
  The cookies you sent with the request were mixed with the cookies in the response, so verifying or extracting a cookie could pass even when the server never set it. Only cookies set by the server are seen as response cookies now.

- **All response headers can be verified and extracted** ([#162](https://github.com/basdijkstra/rest-assured-net/issues/162){:target="_blank"})
  Headers that describe the body, such as `Content-Disposition`, `Content-Type` and `Last-Modified`, couldn't be found with `Header()`, because .NET stores them separately. `Header()` now finds every header in the response.

- **XML and HTML assertions work the same on every machine** ([#163](https://github.com/basdijkstra/rest-assured-net/issues/163){:target="_blank"})
  A value like `1.5` in an XML or HTML body was read using the language settings of the machine, so on a Dutch or German machine it became `15` and assertions failed. Values are now always read the same way, regardless of the machine's culture.

- **Response body length is measured in bytes** ([#169](https://github.com/basdijkstra/rest-assured-net/issues/169){:target="_blank"})
  `ResponseBodyLength()` was documented as counting bytes, but counted characters, which differs for bodies with non-ASCII characters. It now counts bytes, so the value matches the `Content-Length` header.

- **Square brackets in custom error messages are kept** ([#170](https://github.com/basdijkstra/rest-assured-net/issues/170){:target="_blank"})
  Custom error messages treated any text in square brackets as a template tag, so a message like `[TICKET-123] status was [actual]` lost its ticket reference. Only `[expected]` and `[actual]` are replaced now; all other text stays as you wrote it.

- **Errors keep their original cause** ([#165](https://github.com/basdijkstra/rest-assured-net/issues/165){:target="_blank"})
  When a request failed, for example because the connection was refused or the certificate was invalid, the original exception was thrown away and every error was reported as "Unhandled exception". The original exception is now kept as the inner exception, which makes failures in CI much easier to diagnose.

### Logging

- **Masking sensitive data can no longer be bypassed** ([#158](https://github.com/basdijkstra/rest-assured-net/issues/158){:target="_blank"})
  Headers and cookies configured as sensitive could still end up in the logs, for example when the casing of the header name differed, or as part of a `Cookie` or `Set-Cookie` header. Sensitive values are now masked in all of these cases.

- **Logging no longer crashes on invalid JSON or XML** ([#157](https://github.com/basdijkstra/rest-assured-net/issues/157){:target="_blank"})
  With body logging enabled, a response labeled as JSON or XML that wasn't valid (an HTML error page from a gateway, for example) made the request fail. Bodies that can't be parsed are now logged as they are.

- **All content headers are logged** ([#185](https://github.com/basdijkstra/rest-assured-net/issues/185){:target="_blank"})
  Only `Content-Type` and `Content-Length` were logged from the headers that describe the body, so headers like `Content-Disposition` and `Content-Encoding` were missing from the log. All of them are logged now, and they can be masked like any other header.

- **Response times are logged the same way everywhere** ([#182](https://github.com/basdijkstra/rest-assured-net/issues/182){:target="_blank"})
  The response time in the log used the decimal separator of the machine's culture, for example `3,75 ms` on a Dutch machine. It's now always logged with a period, so logs look the same on every machine.

- **The logger is only called when there's something to log** ([#174](https://github.com/basdijkstra/rest-assured-net/issues/174){:target="_blank"})
  With logging switched off, a custom logger was still called twice per request, with empty messages. It's now only called when there is actually something to log.

As you can see from the list above, RestAssured.Net just got a lot better and/or more consistent and/or more compliant with documented HTTP behaviour with version 5.2.0. There are still [quite a few open issues](https://github.com/basdijkstra/rest-assured-net/issues){:target="_blank"}, but I decided to leave those for the next release, which hopefully sees the light of day in the next few weeks. 