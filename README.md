# @fastify/http-proxy

[![CI](https://github.com/fastify/fastify-http-proxy/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify-http-proxy/actions/workflows/ci.yml)
[![NPM version](https://img.shields.io/npm/v/@fastify/http-proxy.svg?style=flat)](https://www.npmjs.com/package/@fastify/http-proxy)
[![neostandard javascript style](https://img.shields.io/badge/code_style-neostandard-brightgreen?style=flat)](https://github.com/neostandard/neostandard)

Proxy your HTTP requests to another server, with hooks.
This [`fastify`](https://fastify.dev) plugin forwards all requests
received with a given prefix (or none) to an upstream. All Fastify hooks are still applied.

`@fastify/http-proxy` is built on top of
[`@fastify/reply-from`](https://www.npmjs.com/package/@fastify/reply-from), which enables single route proxying.

This plugin can be used in a variety of circumstances, for example, if you have to proxy an internal domain to an external domain (useful to avoid CORS problems) or to implement your own API gateway for a microservices architecture.

## Requirements

Fastify 5.x.
See [@fastify/http-proxy v9.x](https://github.com/fastify/fastify-http-proxy/tree/v9.x) for Fastify 4.x compatibility.

## Install

```
npm i @fastify/http-proxy fastify
```

## Example

```js
const Fastify = require('fastify');
const server = Fastify();

server.register(require('@fastify/http-proxy'), {
  upstream: 'http://my-api.example.com',
  prefix: '/api', // optional
  http2: false, // optional
});

server.listen({ port: 3000 });
```

This will proxy any request starting with `/api` to `http://my-api.example.com`. For instance, `http://localhost:3000/api/users` will be proxied to `http://my-api.example.com/users`.

If you want to have different proxies on different prefixes you can register multiple instances of the plugin as shown in the following snippet:

```js
const Fastify = require('fastify');
const server = Fastify();
const proxy = require('@fastify/http-proxy');

// /api/x will be proxied to http://my-api.example.com/x
server.register(proxy, {
  upstream: 'http://my-api.example.com',
  prefix: '/api', // optional
  http2: false, // optional
});

// /rest-api/123/endpoint will be proxied to http://my-rest-api.example.com/123/endpoint
server.register(proxy, {
  upstream: 'http://my-rest-api.example.com',
  prefix: '/rest-api/:id/endpoint', // optional
  rewritePrefix: '/:id/endpoint', // optional
  http2: false, // optional
});

// /auth/user will be proxied to http://single-signon.example.com/signon/user
server.register(proxy, {
  upstream: 'http://single-signon.example.com',
  prefix: '/auth', // optional
  rewritePrefix: '/signon', // optional
  http2: false, // optional
});

// /user will be proxied to http://single-signon.example.com/signon/user
server.register(proxy, {
  upstream: 'http://single-signon.example.com',
  rewritePrefix: '/signon', // optional
  http2: false, // optional
});

server.listen({ port: 3000 });
```

Notice that in this case, it is important to use the `prefix` option to tell the proxy how to properly route the requests across different upstreams.

Also, notice that a path in `upstream` is used as the default `rewritePrefix`: with `upstream: 'http://localhost:4001/base'` and `prefix: '/api'`, a request to `/api/nested` is forwarded to `/base/nested`. An explicit `rewritePrefix` replaces that default, but it must stay under the `upstream` path (for example `/base/v2`): a destination outside of it is rejected with a `500` response.

For other examples, see [`example.js`](examples/example.js).

## Request tracking

`@fastify/http-proxy` can track and pipe the `request-id` across the upstreams. Using the [`hyperid`](https://www.npmjs.com/package/hyperid) module and the [`@fastify/reply-from`](https://github.com/fastify/fastify-reply-from) built-in options a fairly simple example would look like this:

```js
const Fastify = require('fastify');
const proxy = require('@fastify/http-proxy');
const hyperid = require('hyperid');

const server = Fastify();
const uuid = hyperid();

server.register(proxy, {
  upstream: 'http://localhost:4001',
  replyOptions: {
    rewriteRequestHeaders: (originalReq, headers) => ({
      ...headers,
      'request-id': uuid(),
    }),
  },
});

server.listen({ port: 3000 });
```

## Options

This `fastify` plugin supports _all_ the options of
[`@fastify/reply-from`](https://github.com/fastify/fastify-reply-from) plus the following.

_Note that this plugin is fully encapsulated, and non-JSON payloads will
be streamed directly to the destination._

### `upstream`

An URL (including protocol) that represents the target server to use for proxying.

### `prefix`

The prefix to mount this plugin on. All the requests to the current server starting with the given prefix will be proxied to the provided upstream.

Parametric path is supported. To register a parametric path, use the colon before the parameter name.

The prefix will be removed from the URL when forwarding the HTTP
request.

### `rewritePrefix`

Rewrite the prefix to the specified string. Default: the pathname of `upstream` (for example `/base` for `upstream: 'http://localhost:4001/base'`), or `/` when `upstream` has no path. When `upstream` has a path, `rewritePrefix` must be equal to it or nested under it.

Destination paths containing dot-segments that could escape the rewritten prefix are rejected with a `400` response. This check also accounts for percent-encoded `/` and `\` path separators.

Destination paths containing a backslash (`\`), raw or percent-encoded as `%5C`, are rejected with a `400` response for both HTTP requests and WebSocket upgrades. Backslashes in the query string are forwarded unchanged.

When `prefix`/`rewritePrefix` contain route parameters (e.g. `/:tenantId/public-avatar`), the already URL-decoded parameter values are re-encoded before being spliced into the rewritten prefix. This prevents a decoded `/`, `#`, or `?` (e.g. sent as `%2f`, `%23`, `%3f`) from injecting additional upstream path segments or amputating a mandatory suffix such as `/public-avatar`.

### `preHandler`

A `preHandler` to be applied on all routes. Useful for performing actions before the proxy is executed (e.g. check for authentication).

### `handler`

A function to replace the default HTTP proxy handler. It receives the request, reply, rewritten destination, and reply options.

By default, the handler calls `reply.from(dest, options)`. Use this option to customize the response handling while keeping the proxy URL rewriting behavior.

```javascript
fastify.register(proxy, {
  upstream: 'http://api-upstream.com',
  async handler (request, reply, dest, options) {
    return reply.from(dest, options)
  }
})
```

### `proxyPayloads`

When this option is `false`, you will be able to access the body but it will also disable direct pass through of the payload. As a result, it is left up to the implementation to properly parse and proxy the payload correctly.

For example, if you are expecting a payload of type `application/xml`, then you would have to add a parser for it like so:

```javascript
fastify.addContentTypeParser('application/xml', (req, done) => {
  const parsedBody = parsingCode(req);
  done(null, parsedBody);
});
```

### `preValidation`

Specify preValidation function to perform the validation of the request before the proxy is executed (e.g. check request payload).

```javascript
fastify.register(proxy, {
  upstream: `http://your-target-upstream.com`,
  preValidation: async (request, reply) => {
    if (request.body.method === 'invalid_method') {
      return reply.code(400).send({ message: 'payload contains invalid method' });
    }
  },
});
```

### `config`

An object accessible within the `preHandler` via `reply.context.config`.
See [Config](https://fastify.dev/docs/latest/Reference/Routes/#config) in the Fastify
documentation for information on this option. Note: this is merged with other
configuration passed to the route.

### `constraints`

The [route constraints](https://fastify.dev/docs/latest/Reference/Routes/#constraints) applied to the proxied routes. Default: `{}`.

```js
// only requests for api.example.com are proxied
server.register(proxy, {
  upstream: 'http://my-api.example.com',
  constraints: { host: 'api.example.com' }
})
```

### `replyOptions`

Object with [reply options](https://github.com/fastify/fastify-reply-from#replyfromsource-opts) for `@fastify/reply-from`.

### `internalRewriteLocationHeader`

By default, `@fastify/http-proxy` will rewrite the `location` header when a request redirects to a relative path.
In other words, the [prefix](https://github.com/fastify/fastify-http-proxy#prefix) will be added to the relative path.

If you want to preserve the original path, this option will disable this internal operation. Default: `true`.

Note that the [rewriteHeaders](https://github.com/fastify/fastify-reply-from#rewriteheadersheaders-request) option of [`@fastify/reply-from`](https://www.npmjs.com/package/fastify-reply-from) will retrieve headers modified (reminder: only `location` is updated among all headers) in parameter but with this option, the headers are unchanged.

### `httpMethods`

An HTTP method or an array of HTTP methods to proxy. Default: `['DELETE', 'GET', 'HEAD', 'PATCH', 'POST', 'PUT', 'OPTIONS']`.

Methods that are already registered for one of the proxied routes are skipped (a `debug` log entry lists the skipped methods). This allows plugins such as [`@fastify/cors`](https://github.com/fastify/fastify-cors), which registers an `OPTIONS /*` route to answer preflight requests, to be used together with this plugin. Such plugins must be registered **before** `@fastify/http-proxy`:

```js
await server.register(require('@fastify/cors'), { origin: '*' })
await server.register(require('@fastify/http-proxy'), {
  upstream: 'http://my-api.example.com'
})
```

If you register them in the opposite order, remove `OPTIONS` from `httpMethods` instead, so that preflight requests are not proxied.

### `routes`

An array that contains the routes to handle. Default: `['/', '/*']`.

The default values of `httpMethods` and `routes` are exported as `defaultHttpMethods` and `defaultRoutes`, so they can be extended instead of copied:

```js
const proxy = require('@fastify/http-proxy')

server.register(proxy, {
  upstream: 'http://my-api.example.com',
  httpMethods: [...proxy.defaultHttpMethods, 'TRACE']
})
```

### `preRewrite`

A function that will be executed before rewriting the URL. It receives the URL, the request parameters and the prefix and must return the new URL.

The function cannot return a promise.

```javascript
// `/api/abc` will be proxied to `http://api-upstream.com/api2/xyz`
fastify.register(proxy, {
  upstream: `http://api-upstream.com`,
  prefix: '/api',
  rewritePrefix: '/api2/',
  preRewrite (url, params, prefix) {
    return url.replace('abc', 'xyz');
  }
})
```

### `websocket`

This module has _partial_ support for forwarding websockets by passing a
`websocket` boolean option.

A few things are missing:

1. request id logging
2. forwarding more than one subprotocols. Note: Only the first subprotocol is being forwarded

Pull requests are welcome to finish this feature.

The proxy can coexist with other `upgrade` listeners on the same server, such as [`@fastify/websocket`](https://github.com/fastify/fastify-websocket),
regardless of the registration order: when other listeners are present the proxy only handles upgrades targeting one of its prefixes and leaves the rest untouched. A proxy mounted at the root (no `prefix`) owns every upgrade.

### `wsUpstream`

Working only if property `websocket` is `true`.

An URL (including protocol) that represents the target websockets to use for proxying websockets.
Accepted both `https://` and `wss://`.

Note that if property `wsUpstream` not specified then proxy will try to connect with the `upstream` property.

### `wsServerOptions`

The options passed to [`new ws.Server()`](https://github.com/websockets/ws/blob/HEAD/doc/ws.md#class-websocketserver).

### `wsClientOptions`

The options passed to the [`WebSocket` constructor](https://github.com/websockets/ws/blob/HEAD/doc/ws.md#class-websocket) for outgoing websockets.

It also supports an additional `rewriteRequestHeaders(headers, request)` function that can be used to write the headers before
opening the WebSocket connection. This function should return an object with the given headers.
The default implementation forwards the `cookie` header.

It also supports a `queryString` option to replace the query string sent to the upstream, which by default is the one
of the client request. It can be an object, or a function `queryString(search, reqUrl, request)` returning the new
query string without the leading `?` (`search` is the original one, including the leading `?`).

```js
server.register(proxy, {
  upstream: 'http://my-api.example.com',
  websocket: true,
  wsClientOptions: {
    queryString: { token: 'abc' }
  }
})
```

The client's `Origin` header is always forwarded to the upstream, so that the upstream can enforce its own
origin checks (e.g. against cross-site WebSocket hijacking). This happens regardless of `rewriteRequestHeaders`,
unless an `origin` option is set in `wsClientOptions` or the rewritten headers already contain an `Origin` header.
Note that the upstream receives its own address in the `Host` header, so an upstream that requires `Origin`
to match `Host` needs to allow the origins of the clients served by the proxy.

### `wsHighWaterMark`

(default: `1048576`, 1 MiB)

The proxy applies backpressure to WebSocket links, in both directions. When more than `wsHighWaterMark` bytes
of messages received from one side are still waiting to be written to the other side (because it is slower,
or because the connection to the upstream is not established yet), the proxy stops reading from the sending
side until the backlog is flushed. The sender is then slowed down by TCP flow control, instead of having its
messages accumulate in the proxy memory.

A message larger than `wsHighWaterMark` is still forwarded: reading is paused until it has been written.
While a side is paused, the proxy does not see its control frames (ping, pong, close) nor its disconnection
until reading resumes. See [`wsBackpressureTimeout`](#wsbackpressuretimeout) for what bounds that wait. Pings coming from the other side are still forwarded to the paused side, but the answer
is only read once reading resumes. With [`wsReconnect`](#wsreconnect), a paused target is not considered broken:
its health check is suspended until it is read again.

Set it to `Infinity` to disable backpressure and buffer without limit.

### `wsBackpressureTimeout`

(default: `30000`, 30 seconds)

The time in ms a side may stay paused by [backpressure](#wshighwatermark) without the other side flushing any data.
Past it the link is considered stalled: both connections are terminated and `onDisconnect` is called.

With [`wsReconnect`](#wsreconnect), a stalled upstream is treated as a broken connection instead: only the upstream
is terminated and the proxy reconnects to it, keeping the client connected and calling `onReconnect`. A stalled
client still terminates the link.

This is what releases a link whose receiving side stopped reading for good, since the proxy cannot see the paused
side disconnecting. The timeout restarts every time some data is flushed, so a receiver that is slow but keeps
making progress is not affected.

Set it to `Infinity` to wait without limit.

### `wsForwardPings`

(default: `true`)

By default ping and pong frames are relayed between the client and the upstream, so a heartbeat run by one of them
is answered by the other, end to end.

Set it to `false` to break that chain: the proxy answers the pings of the client and of the upstream itself, and
relays no ping or pong to the other side. Each heartbeat then only checks its own connection to the proxy. In
particular, the pings of a slow client keep being answered while the upstream is paused by
[backpressure](#wshighwatermark), instead of waiting for a pong that the proxy is not reading.
The pong is written after the messages already queued for that client, so it can be delayed by up to
`wsHighWaterMark` bytes plus the socket buffers.

`autoPong` is forced to `true` in `wsServerOptions` and `wsClientOptions`. With [`wsReconnect`](#wsreconnect), the
proxy still pings the upstream and calls `onPong`, but that pong is not relayed to the client.

A side that is itself paused (because the other one is slow) is not read, so its own pings are only answered
once reading resumes, whatever the value of this option.

### `wsReconnect`

**Experimental.** (default: `disabled`)

Reconnection feature detects and closes broken connections and reconnects automatically, see [how to detect and close broken connections](https://github.com/websockets/ws#how-to-detect-and-close-broken-connections).
The connection is considered broken if the target does not respond to the ping messages or no data is received from the target.

The `wsReconnect` option contains the configuration for the WebSocket reconnection feature.
To enable the feature, set the `wsReconnect` option to an object with the following properties:

- `pingInterval`: The interval between ping messages in ms (default: `30_000`).
- `maxReconnectionRetries`: The maximum number of reconnection retries (`1` to `Infinity`, default: `Infinity`).
- `reconnectInterval`: The interval between reconnection attempts in ms (default: `1_000`).
- `reconnectDecay`: The decay factor for the reconnection interval (default: `1.5`).
- `connectionTimeout`: The timeout for establishing the connection in ms (default: `5_000`).
- `reconnectOnClose`: Whether to reconnect on close, as long as the connection from the related client to the proxy is active (default: `false`).
- `logs`: Whether to log the reconnection process (default: `false`).

See the example in [examples/reconnection](examples/reconnection).

### `wsHooks`

On websocket events, the following hooks are available, note **the hooks are all synchronous**.
The `context` object is passed to all hooks and contains the `log` property.

- `onIncomingMessage`: A hook function that is called when the request is received from the client `onIncomingMessage(context, source, target, { data, binary })` (default: `undefined`).
- `onOutgoingMessage`: A hook function that is called when the response is received from the target `onOutgoingMessage(context, source, target, { data, binary })` (default: `undefined`).
- `onConnect`: A hook function that is called when the connection is established `onConnect(context, source, target)` (default: `undefined`).
- `onDisconnect`: A hook function that is called when the connection is closed `onDisconnect(context, source)` (default: `undefined`).
- `onReconnect`: A hook function that is called when the connection is reconnected `onReconnect(context, source, target)` (default: `undefined`). The function is called if reconnection feature is enabled.
- `onPong`: A hook function that is called when the target responds to the ping `onPong(context, source, target)` (default: `undefined`). The function is called if reconnection feature is enabled.

## Decorators

### `reply.fromParameters(url[, params[, prefix]])`

It can be used to get the final URL and options that `@fastify/http-proxy` would have used to invoke `reply.from`.

A typical use is to override the request URL:

```javascript
preHandler (request, reply, done) {
  if (request.url !== '/original') {
    done()
    return
  }

  const { url, options } = reply.fromParameters('/updated', { ...request.params, serverId: 42 })
  reply.from(url, options)
}
```

## Benchmarks

The following benchmarks were generated on a dedicated server with an Intel(R) Core(TM) i7-7700 CPU @ 3.60GHz and 64GB of RAM:

| **Framework**         | req/sec |
| :-------------------- | :------ |
| `express-http-proxy`  | 2557    |
| `http-proxy`          | 9519    |
| `@fastify/http-proxy` | 15919   |

The results were gathered on the second run of `autocannon -c 100 -d 5
URL`.

## License

Licensed under [MIT](./LICENSE).
