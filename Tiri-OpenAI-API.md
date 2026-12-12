The OpenAI library provides a Tiri client for the OpenAI Models and Responses HTTP APIs.  It supports API key and
bearer token credentials, streaming responses, structured output, function tools with validated dispatch, and
caller-managed conversation history.

Load the library with:

```lua
import 'ai/openai'
```

The import exposes the `openai` namespace.  The library depends on the HTTP and Network modules and the `json`,
`net/url` and `net/oauth2` packages, which are loaded automatically.

```lua
import 'ai/openai'

_, key = mSys.CurrentTask().mtGetEnv('OPENAI_API_KEY')
client = openai.client({ credential=openai.apiKey(key) })

response, err = client.responses.create({
   model = 'gpt-5',
   input = 'Explain the Fibonacci sequence in one sentence.'
})

if err then
   print(f'Request failed: {err.message}')
else
   print(response.outputText())
end
```

Model identifiers are always chosen by the caller.  The examples on this page use `gpt-5`; substitute any model that
is available to your account, which can be listed with [models.list()](#clientmodelslist).

The same package also provides `ai/chatgpt`, which lets users sign in with a ChatGPT account instead of supplying an
API key.  It is documented separately in the [ChatGPT API](./Tiri-ChatGPT-API).

## Table of Contents

<!-- toc -->

[Overview](#overview)

### Credentials

[openai.apiKey()](#openaiapikey)\
[openai.bearerToken()](#openaibearertoken)\
[openai.refreshableBearer()](#openairefreshablebearer)\
[Custom Credential Providers](#custom-credential-providers)

### Functions

[openai.client()](#openaiclient)\
[openai.functionTool()](#openaifunctiontool)\
[openai.response()](#openairesponse)\
[openai.item()](#openaiitem)

### Client Methods

[Client.capabilities()](#clientcapabilities)\
[Client.models.list()](#clientmodelslist)\
[Client.responses.create()](#clientresponsescreate)\
[Client.responses.connect()](#clientresponsesconnect)

### Streaming

[Streaming Overview](#streaming-overview)\
[Stream Methods](#stream-methods)\
[Stream Events](#stream-events)\
[Stream Limits](#stream-limits)

### Utilities

[Function Tools](#function-tools)\
[Strict Schemas](#strict-schemas)\
[openai.toolRegistry()](#openaitoolregistry)\
[Registry.register()](#registryregister)\
[Registry.describeNamespace()](#registrydescribenamespace)\
[Registry.declarations()](#registrydeclarations)\
[Registry.dispatch()](#registrydispatch)

### Usage

[Response Tables](#response-tables)\
[Item Tables](#item-tables)\
[Conversation History](#conversation-history)\
[Errors](#errors)\
[Retries](#retries)\
[Request Policies](#request-policies)\
[Custom Transports](#custom-transports)\
[Limitations](#limitations)

<!-- /toc -->

## Overview

The client holds no process-global state, so any number of clients can be created with different credentials.
Request tables are validated and copied before they are sent, and caller tables are never modified.

Non-streaming operations are synchronous.  While a request runs, it processes messages on the calling thread until
the request completes, fails or times out.  Streaming requests return a stream object immediately and deliver events
during later message processing.  Credential, policy, tool and stream callbacks always run on the calling thread.

Failures are returned rather than raised.  Methods return `nil` and an [error table](#errors) on failure.  Exceptions
are raised only for invalid client configuration and incorrect API usage.

Request and response bodies are JSON.  JSON arrays must be written as native Tiri arrays, such as
`array<table> { ... }` or `array<str> { ... }`, because Tiri tables are always encoded as JSON objects.  Use
`json.null` where a JSON `null` is required.

## Credentials

A client requires a credential provider, which supplies the `Authorization` header for each request.  Credentials are
never included in errors or diagnostics, and cannot be overridden through the client's `headers` option.  Obtain keys
and tokens from the user's configuration or environment; never embed them in source code.

### openai.apiKey()

`Credential = openai.apiKey(Key)`

Creates a credential provider for an OpenAI API key.  The key must be a non-empty string without line breaks,
otherwise an exception is raised.

### openai.bearerToken()

`Credential = openai.bearerToken(Token)`

Creates a credential provider for a fixed OAuth bearer token.  Use `refreshableBearer()` instead if the token can
expire while the client is in use.

### openai.refreshableBearer()

`Credential = openai.refreshableBearer(Callback, [Options])`

Creates a credential provider that obtains a bearer token from a callback before every request, including each retry.
The callback owns token storage, expiry and refresh, so refresh timing remains under the application's control.  The
`Options` parameter is reserved for future use.

The callback is called as `Callback(Previous)`, where `Previous` is the value that it returned for the last
successful request, or `nil`.  It can return a token string, or a table with an `accessToken`, `access_token` or
`token` field, such as a token record from the [OAuth API](./Tiri-OAuth-API).  If the callback raises an exception or
returns no valid token, the request fails with an `authentication` error and nothing is sent.

In this example, `oauth_client` is a client from the OAuth API and `token` is its saved token record:

```lua
credential = openai.refreshableBearer(function(Previous)
   if not oauth_client.validateToken(token) then
      refreshed, message = oauth_client.refreshToken(token)
      if not refreshed then raise message end
      token = refreshed
      saveToken(token) -- Application-defined storage
   end
   return token
end)
```

The provider's `invalidate()` method discards the remembered `Previous` value.

### Custom Credential Providers

Any table with an `authorization()` function can be used as a credential.  The function must return a string in the
form `Bearer Token`, or `nil` and an error table.  An optional `capabilities()` function returns a table that is
reported in the `credential` field of `client.capabilities()`.

## Functions

### openai.client()

`Client = openai.client(Options)`

Creates a client for the OpenAI Models and Responses APIs.  An exception is raised if `credential` is missing, the
base URL is invalid or the retry limit is out of range.

Valid options are:

| Option | Description | Default |
| :- | :- | :- |
| `credential` | Credential provider.  Required. | |
| `baseURL` | API base URL.  Must use HTTPS.  Trailing slashes are removed. | `'https://api.openai.com/v1'` |
| `timeout` | Request timeout in seconds.  For streams this is an inactivity limit; see [Streaming](#streaming). | `60` |
| `retry` | Retry configuration as `{ maxAttempts=N }`, where `N` is in the range `1..10`. | `{ maxAttempts=2 }` |
| `headers` | Table of extra HTTP request headers.  `Authorization` is reserved. | `nil` |
| `maxResponseBytes` | Maximum size of a non-streaming response body. | `16777216` |
| `diagnosticBytes` | Maximum size of the `diagnostic` field in error tables. | `4096` |
| `streamLimits` | Limits for streaming responses.  See [Streaming](#streaming). | `nil` |
| `policy` | Request policy, such as one created by `ai/chatgpt`.  See [Request Policies](#request-policies). | `nil` |
| `transport` | Replacement HTTP transport for non-streaming requests.  See [Custom Transports](#custom-transports). | `nil` |
| `streamTransport` | Replacement transport for streaming requests.  See [Custom Transports](#custom-transports). | `nil` |
| `testLoopback` | Permits a `baseURL` on the literal address `127.0.0.1`, including over plain HTTP.  For test fixtures only. | `false` |

### openai.functionTool()

`Tool = openai.functionTool(Name, [Description], Parameters, [Strict])`

Builds a Responses `function` tool declaration for a request's `tools` array.  `Name` must contain 1 to 64 letters,
digits, underscores or hyphens.  `Parameters` is a JSON Schema for the arguments object, and is copied.  `Strict`
defaults to `true`; see [Strict Schemas](#strict-schemas).

Use [openai.toolRegistry()](#openaitoolregistry) instead when the application also needs to run the functions that
the model calls.

### openai.response()

`Response = openai.response(Raw)`

Wraps a raw Responses object in a [response table](#response-tables).  The client calls this for every response, so
it is only needed when a response is obtained by other means, for example from a saved JSON file.

### openai.item()

`Item = openai.item(Raw)`

Wraps a raw Responses Item in a typed [Item table](#item-tables).

## Client Methods

### Client.capabilities()

`Capabilities = Client.capabilities()`

Returns a new table that describes the features supported by this client.  Use it to decide which controls to show
in a user interface.  An attached policy can narrow the result.  For example, a ChatGPT-plan client reports
`nonStreaming=false`.

| Field | Description |
| :- | :- |
| `transport` | Always `'http'`. |
| `streaming` | Streaming requests are supported. |
| `nonStreaming` | Non-streaming requests are supported. |
| `cancellation` | Streams can be cancelled. |
| `modelListing` | `models.list()` is supported. |
| `manualHistory` | Conversation history can be replayed through `input`. |
| `previousResponseID` | Requests can use `previous_response_id`. |
| `structuredOutputs` | Requests can use `text.format`. |
| `customFunctions` | Requests can declare function tools. |
| `webSearch` | Requests can use the hosted web search tool. |
| `hostedTools` | Other hosted tools.  Currently `false`. |
| `background` | Background responses.  Currently `false`. |
| `conversations` | The Conversations API.  Currently `false`. |
| `websocket` | Responses WebSocket transport when the WebSocket module is installed and the policy permits it. |
| `realtime` | The Realtime API.  Currently `false`. |
| `credential` | The credential's capabilities, such as `{ kind='api_key', refreshable=false }`. |

### Client.models.list()

`Models, Error = Client.models.list([ListOptions])`

Returns an array of the models visible to the credential, in the order returned by the server.  `ListOptions` can
contain a `filter(Model)` function, which returns `true` to keep a model.

Each model is a table with the following fields.  The complete entry from the provider is kept in `raw`.

| Field | Description |
| :- | :- |
| `id` | The model identifier to use in requests. |
| `slug` | Same as `id`. |
| `displayName` | Display name, or `id` if the provider gives none. |
| `created` | Creation time in Unix seconds, if provided. |
| `ownedBy` | Owning organisation, if provided. |
| `visibility` | Visibility, if provided. |
| `object` | Object type, normally `'model'`. |
| `raw` | The complete provider entry. |

```lua
models, err = client.models.list({
   filter = function(Model:table):bool
      return Model.id.startsWith('gpt-')
   end
})

if models then
   for model in values(models) do print(model.id) end
end
```

### Client.responses.create()

`Response, Error = Client.responses.create(Request)`

Creates a model response.  The `Request` table follows the
[OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses/create), using its snake-case field
names.  Fields that the library does not recognise are passed through unchanged.

Without `stream=true`, the call blocks until the response is complete and returns a
[response table](#response-tables).  With `stream=true`, it returns a [stream](#streaming) immediately.

The request is validated before it is sent:

| Field | Requirement |
| :- | :- |
| `model` | Required non-empty string of at most 512 bytes. |
| `input` | Required.  A string, or a native array of Items. |
| `stream` | Optional boolean. |
| `text.format` | Optional.  `type` must be `'text'`, `'json_object'` or `'json_schema'`.  A `json_schema` format requires a valid `name` and a `schema` table. |
| `tools` | Optional native array.  Every tool requires a `type`.  See [Function Tools](#function-tools). |

All values must be JSON-compatible: strings, finite numbers, booleans, tables, native arrays and `json.null`.  Table
keys must be strings or numbers, and nesting is limited to 64 levels.

The input can be a string, or an array of Items for a multi-turn conversation:

```lua
response, err = client.responses.create({
   model = 'gpt-5',
   input = array<table> {
      { role='developer', content='Answer in one short sentence.' },
      { role='user', content='Why is the sky blue?' }
   }
})
```

Structured output uses the Responses `text.format` field.  The model's reply is then a JSON string that matches the
schema:

```lua
response, err = client.responses.create({
   model = 'gpt-5',
   input = 'Name the capital city of New Zealand.',
   text  = {
      format = {
         type   = 'json_schema',
         name   = 'capital',
         strict = true,
         schema = {
            type = 'object',
            properties = { city={ type='string' }, country={ type='string' } },
            required = array<str> { 'city', 'country' },
            additionalProperties = false
         }
      }
   }
})

if response then
   answer = json.decode(response.outputText())
   print(answer.city)
end
```

### Client.responses.connect()

`Connection, Error = Client.responses.connect()`

Opens a persistent WebSocket to the client's `/responses` endpoint.  This requires the WebSocket module and a route
whose policy permits WebSocket access.  The connection uses the client's bearer credential, headers and base URL.
`timeout` bounds the opening handshake; it does not impose a response deadline after the connection opens.

`Connection.create(Request, [StreamID])` validates and copies a Responses request, sends a `response.create` message
and returns a stream with the [stream methods](#stream-methods).  `stream` in Request is ignored because every
WebSocket response emits events.  `background` and a request level `stream_id` are rejected.  Pass StreamID as the
second argument to name a lane.  Its value must have 1–256 letters, digits, underscores, hyphens or periods.
Omitting it selects the default lane.  A lane accepts one active response at a time; different lanes can run
concurrently.  The connection supports up to 16 active responses and 32 distinct named lanes.

```lua
connection, err = client.responses.connect()
if err then raise err.message end
defer connection.close() end

stream, err = connection.create({ model='gpt-5', input='Hello', store=false }, 'main')
if err then raise err.message end
while stream.state() is 'pending' or stream.state() is 'open' do processing.sleep(0.1) end
first, err = stream.result()
if err then raise err.message end

next_stream, err = connection.create({ model='gpt-5', store=false,
   previous_response_id=first.id, input='Continue.' }, 'main')
```

`Connection.state()` returns `open` or `closed` after `connect()` returns.  `Connection.close()` closes the socket
and interrupts responses still running.  A stream's `cancel()` stops its local event delivery; it does not send a
server cancellation message or close other lanes.  Close the connection to stop the transport.  The library does not
reconnect automatically.  Open a new connection after a disconnect or the service's 60 minute connection limit.
For `store=false`, an ID in `previous_response_id` may only be available while it remains cached on the same
connection; after reconnecting, replay the full input context if the ID is unavailable.  See the
[OpenAI WebSocket mode guide](https://developers.openai.com/api/docs/guides/websocket-mode) for the service's
continuation and recovery rules.

## Response Tables

Non-streaming requests and completed streams return a response table:

| Field | Description |
| :- | :- |
| `id` | Response ID. |
| `object` | Object type, normally `'response'`. |
| `status` | Response status, such as `'completed'` or `'incomplete'`. |
| `model` | The model that produced the response. |
| `usage` | Token usage table, as returned by the provider. |
| `error` | Error table from the provider, if any. |
| `incompleteDetails` | Reason the response is incomplete, if any. |
| `output` | Native array of [Item tables](#item-tables). |
| `raw` | A private copy of the complete provider payload. |

Response tables also provide the following methods:

| Method | Description |
| :- | :- |
| `outputText()` | Returns the text of every `output_text` part in message Items, joined together.  Other Item types are ignored. |
| `functionCalls()` | Returns a native array of the `function_call` Items. |
| `inputItems()` | Returns copies of the raw output Items, ready to replay in the `input` of a later request. |

### Item Tables

Each Item in `output` is a table with the following fields:

| Field | Description |
| :- | :- |
| `type` | The Item type from the provider, or `'unknown'` if absent. |
| `kind` | The Item type if it is known to this library, otherwise `'unknown'`. |
| `raw` | A private copy of the complete Item, including unknown fields and content parts. |
| `id`, `role`, `status`, `content`, `name`, `namespace`, `arguments`, `call_id`, `output` | Copied from the raw Item when present. |

Known Item types are `message`, `reasoning`, `function_call`, `function_call_output`, `file_search_call`,
`web_search_call`, `computer_call`, `image_generation_call`, `code_interpreter_call` and `local_shell_call`.  Item
types added to the API in future are kept, with a `kind` of `'unknown'`.

## Streaming Overview

Set `stream=true` in the request to receive the response incrementally as Server-Sent Events.  `responses.create()`
then returns a stream object immediately, or `nil` and an error if the request could not be started.  Events are
delivered while the calling thread processes messages, for example in `processing.sleep()`.

```lua
stream, err = client.responses.create({
   model  = 'gpt-5',
   input  = 'Write a haiku about the sea.',
   stream = true
})

if err then raise err.message end

stream.onEvent(function(Event:table)
   if Event.type is 'response.output_text.delta' then io.write(Event.delta) end
end)

while stream.state() is 'pending' or stream.state() is 'open' do
   processing.sleep(0.1)
end

response, err = stream.result()
if err then print(f'Stream failed: {err.message}') end
```

Streams are never retried.  For streams, the `timeout` option limits the time spent connecting and waiting for data,
so a long response that continues to produce events is not interrupted.

### Stream Methods

| Method | Description |
| :- | :- |
| `onEvent(Callback)` | Subscribes `Callback(Event)` to events, in order, and returns a subscription with a `close()` method.  Events are not replayed, so subscribe before processing messages. |
| `state()` | Returns the current state.  See below. |
| `result()` | Returns the final response table and error once the stream is terminal.  Before then, returns `nil` and a `not_terminal` error. |
| `cancel()` | Stops the request.  The stream enters the `cancelled` state. |
| `close()` | Cancels the stream if it is still running and releases its resources.  The stream enters the `closed` state. |

`cancel()` and `close()` can be called repeatedly, including from an event callback.  Subscriptions are released when
the stream reaches a terminal state.  If a callback raises an exception, only that subscription is closed.

The stream states are:

| State | Description |
| :- | :- |
| `pending` | The request has been sent and no data has been received. |
| `open` | Events are being received. |
| `completed` | The response completed successfully.  This is the only state in which `result()` returns a response. |
| `failed` | The provider reported a failure, returned an HTTP error, or sent a malformed event. |
| `incomplete` | The response ended early, for example on reaching an output token limit.  The error `code` gives the reason. |
| `interrupted` | The connection ended or timed out before a terminal event. |
| `cancelled` | `cancel()` was called. |
| `closed` | `close()` was called. |

### Stream Events

Each event passed to `onEvent()` is a table with the following fields:

| Field | Description |
| :- | :- |
| `type` | The event type, such as `response.output_text.delta` or `response.completed`. |
| `sequenceNumber` | The provider's sequence number. |
| `delta` | The incremental text or arguments for delta events. |
| `item` | An [Item table](#item-tables) for events that carry an Item. |
| `response` | A [response table](#response-tables) for events that carry a response. |
| `raw` | The complete decoded event. |
| `index` | The event's position in the stream, starting at `1`. |
| `eventID` | The SSE `id` field. |
| `eventName` | The SSE `event` field, or `'message'`. |

Commonly used event types include `response.output_text.delta`, `response.output_item.done`,
`response.function_call_arguments.delta`, `response.completed`, `response.failed` and `response.incomplete`.  Refer
to the OpenAI documentation for the complete list.

If the provider omits the `output` array from the terminal `response.completed` event, the response returned by
`result()` is rebuilt from the Items received in `response.output_item.done` events, in output index order.  The
`raw` field of the response is not changed.

### Stream Limits

The `streamLimits` client option is a table that bounds the resources used by each stream.  A stream that exceeds a
limit fails with a `transport` error.

| Limit | Description | Default |
| :- | :- | :- |
| `maxBytes` | Maximum total bytes received. | `16777216` |
| `maxEventBytes` | Maximum size of a single event. | `1048576` |
| `maxEvents` | Maximum number of events. | `100000` |
| `maxJSONDepth` | Maximum nesting depth of an event's JSON, up to `128`. | `32` |
| `diagnosticBytes` | Maximum size of the `diagnostic` field in stream errors. | `4096` |

## Function Tools

Function tools let the model ask the application to run a function.  The model replies with `function_call` Items
that name the function and give its arguments as a JSON string.  The application runs each function, then sends a
`function_call_output` Item with the same `call_id` in its next request.

Tools are declared in the request's `tools` array.  Function and custom tools can be grouped in `namespace` tools, and
tools can also be declared in an `additional_tools` input Item.  Requests are rejected before they are sent if a
function tool has an invalid name or no `parameters` table, if names are duplicated within a scope, if namespaces are
nested or empty, or if a strict schema breaks the rules below.

### Strict Schemas

Function tools are strict by default.  In strict mode the model's arguments are guaranteed to match the schema, but
the schema must meet the following rules, which are checked for every strict function tool:

* Every `object` schema has a `properties` table, a native `required` array and `additionalProperties=false`.
* Every property is listed in `required`.
* The rules apply recursively to object properties, array `items` and `anyOf` alternatives, to a depth of 32.

To make a strict property optional, allow `null` as well as its type, for example
`type=array<str> { 'string', 'null' }`.  The `text.format` schema of a structured output request is not checked by
the library.

### openai.toolRegistry()

`Registry = openai.toolRegistry([Options])`

Creates an allow-list of Tiri functions that the model can call.  The registry declares the functions to the model
and dispatches the model's `function_call` Items to them.  Only registered functions can be dispatched, and arguments
are validated against the registered schema before any application code runs.  The registry never dispatches a call
automatically.

Valid options are:

| Option | Description | Default |
| :- | :- | :- |
| `approve` | Callback called as `approve(Info)` before a consequential function runs.  `Info` contains the `name`, `namespace`, `callID` and a copy of the `arguments`.  It must return `true` to allow the call. | `nil` |
| `maxArgumentBytes` | Maximum size of a call's JSON arguments. | `262144` |
| `maxArgumentDepth` | Maximum nesting depth of a call's JSON arguments. | `32` |

### Registry.register()

`Registry = Registry.register(Name, Parameters, Handler, [ToolOptions])`

Registers a function that the model can call, and returns the registry so that calls can be chained.  An exception is
raised for an invalid name, an invalid strict schema or a duplicate registration.

`Handler` is called as `Handler(Arguments, Call)` with a private copy of the decoded arguments and the raw
`function_call` Item.  It can return a string, which is sent to the model as it is, or any JSON-compatible value,
which is encoded as JSON.

`ToolOptions` is an optional table:

| Option | Description | Default |
| :- | :- | :- |
| `description` | Description of the function, shown to the model. | `nil` |
| `strict` | Enables [strict schema](#strict-schemas) mode. | `true` |
| `consequential` | Requires the registry's `approve` callback to allow each call.  Use this for functions with side effects, such as sending messages or modifying files. | `false` |
| `namespace` | Groups the function in a `namespace` tool of this name. | `nil` |

A namespaced function is dispatched only for a call whose `namespace` and `name` both match.  The same name can be
registered once without a namespace and once in each namespace.

### Registry.describeNamespace()

`Registry = Registry.describeNamespace(Namespace, Description)`

Sets the description of a namespace tool, shown to the model.

### Registry.declarations()

`Tools = Registry.declarations()`

Returns a native array of tool declarations for every registered function, sorted by name.  Functions without a
namespace are returned as `function` tools, and namespaced functions are grouped into one `namespace` tool per
namespace.  The declarations are independent copies, ready for a request's `tools` array or an `additional_tools`
input Item.

### Registry.dispatch()

`Output, Error = Registry.dispatch(Call)`

Validates and runs one `function_call` Item, which can be raw or a typed Item from `response.functionCalls()`.  On
success, returns a `function_call_output` Item with the call's `call_id`.

The checks are applied in order, and the handler runs only if all of them pass:

1. The Item must be a `function_call` with a valid `name`, `call_id` and optional `namespace`.
2. The function must be registered under that name and namespace.
3. The arguments must be valid JSON that decodes to an object, within the size and depth limits.
4. The arguments must match the registered schema.
5. A consequential function must be approved by the `approve` callback.

On failure, the error table has `kind='tool'` and includes the call's `name`, `namespace` and `callID`.  Schema
failures also include a `path` such as `$.city`.  Error codes are:

| Code | Meaning |
| :- | :- |
| `invalid_call` | The Item is not a valid `function_call`. |
| `tool_not_allowed` | No function is registered with this name and namespace. |
| `invalid_arguments` | The arguments are not valid JSON, do not decode to an object, or exceed the limits. |
| `argument_*` | The arguments do not match the schema, for example `argument_type`, `argument_required` or `argument_additional`. |
| `approval_required` | A consequential call was not approved. |
| `handler_failed` | The handler raised an exception.  The exception message is not included. |
| `invalid_output` | The handler returned a value that cannot be encoded as JSON. |

Argument validation supports the JSON Schema keywords `type`, `enum`, `const`, `anyOf`, `properties`, `required`,
`additionalProperties`, `minProperties`, `maxProperties`, `items`, `minItems`, `maxItems`, `uniqueItems`, `minimum`,
`maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf`, `minLength`, `maxLength` and `pattern`.  Patterns use
Tiri's ECMAScript-compatible regular expressions and match anywhere in the string unless anchored.  Other keywords
are ignored.

The following example runs a complete tool loop, sending function outputs back to the model until it gives a final
answer:

```lua
registry = openai.toolRegistry()

registry.register('get_weather', {
   type = 'object',
   properties = { city={ type='string' } },
   required = array<str> { 'city' },
   additionalProperties = false
}, function(Arguments:table):table
   return { city=Arguments.city, forecast='Sunny', high=21 }
end, { description='Get the weather forecast for a city' })

history = openai.history(array<table> { { role='user', content='What is the weather in Wellington?' } })
response:table = nil

while true do
   response, err = client.responses.create({
      model = 'gpt-5',
      input = history.items(),
      tools = registry.declarations()
   })

   if err then raise err.message end

   history.appendResponse(response)
   calls = response.functionCalls()
   if #calls is 0 then break end

   -- Every call needs an output, so failures are reported back to the model.

   for call in values(calls) do
      output, call_err = registry.dispatch(call)
      if output then
         history.append(output)
      else
         history.functionOutput(call.call_id, { error=call_err.code })
      end
   end
end

print(response.outputText())
```

## Conversation History

### openai.history()

`History = openai.history([Initial])`

Creates a caller-managed conversation history.  `Initial` is an optional native array of Items to start with.  The
history stores private copies of every Item it is given, so later changes by the caller do not alter it.

To continue a conversation, pass `History.items()` as the `input` of the next request.  The history keeps reasoning,
`function_call` and `function_call_output` Items, which some models require in later turns.

| Method | Description |
| :- | :- |
| `append(Item)` | Adds one Item, raw or typed.  Returns the history. |
| `appendResponse(Response)` | Adds every output Item of a response.  Returns the history. |
| `functionOutput(CallID, Output)` | Adds a `function_call_output` Item.  `Output` is sent as it is if it is a string, otherwise it is encoded as JSON.  Returns the history. |
| `items()` | Returns a copy of the stored Items as a native array. |
| `count()` | Returns the number of stored Items. |
| `reset()` | Removes all Items.  Returns the history. |

Every request sends the complete history again, so input token use, latency and cost grow with the length of the
conversation.  Trimming or summarising the history is the application's decision.  When `store` is enabled, the
Responses API's `previous_response_id` field is an alternative that avoids resending earlier turns.

## Errors

Failures are returned as an error table with the following fields:

| Field | Description |
| :- | :- |
| `kind` | Broad error category.  See below. |
| `code` | Specific error code, either from the provider or from the library. |
| `message` | Human-readable message, with credentials redacted. |
| `retryable` | `true` if repeating the request may succeed. |
| `httpStatus` | HTTP status code, or `0` if no response was received. |
| `requestID` | The provider's request ID, if any.  Include it when reporting problems to OpenAI. |
| `param` | The request parameter that caused the error, if reported by the provider. |
| `diagnostic` | The start of the response body, limited to `diagnosticBytes`, with credentials redacted. |
| `diagnosticTruncated` | `true` if a stream error's `diagnostic` was truncated. |
| `path` | Location of the problem for request validation and tool argument errors, such as `$.tools`. |
| `category` | Category assigned by a request policy, if one is attached. |

Not every field is present in every error.  The `kind` field is one of:

| Kind | Meaning |
| :- | :- |
| `authentication` | HTTP 401 or 403, or the credential provider supplied no valid token. |
| `rate_limit` | HTTP 429, or a rate or usage limit reported in a stream. |
| `not_found` | HTTP 404. |
| `invalid_request` | Any other HTTP 4xx status, or the request failed validation before it was sent. |
| `server` | HTTP 5xx. |
| `response` | The provider's response was malformed, or a stream reported a failure. |
| `transport` | The connection failed, a limit was exceeded, or a stream event was malformed. |
| `timeout` | The request timed out. |
| `stream_interrupted` | A stream ended without a terminal event. |
| `cancelled` | The stream was cancelled. |
| `capability` | A request policy rejected an unsupported feature. |
| `tool` | `Registry.dispatch()` rejected a call. |
| `http` | Any other HTTP failure. |

Request validation errors have the `invalid_request` kind and one of the codes `invalid_model`, `invalid_input`,
`invalid_stream`, `invalid_text`, `invalid_text_format`, `invalid_tools`, `invalid_tool`, `duplicate_tool`,
`invalid_strict_schema`, `invalid_json_value` or `json_encoding`.

### Retries

Non-streaming requests that fail with a retryable error are retried immediately, up to `retry.maxAttempts` attempts
in total.  HTTP 408, 409, 429 and 5xx responses, timeouts and connection failures are retryable.  There is no delay
between attempts.

A retried `responses.create()` request may be billed more than once if the first attempt reached the server.  Set
`retry={ maxAttempts=1 }` when duplicate requests are unacceptable, and handle retries in the application.

## Request Policies

The `policy` client option attaches a request policy, which can restrict what a client may send.  The `ai/chatgpt`
library uses a policy to apply the rules of ChatGPT-plan access; see the [ChatGPT API](./Tiri-ChatGPT-API).

A policy is a table with any of the following functions:

| Function | Description |
| :- | :- |
| `validate(Request)` | Called with the validated copy of each `responses.create()` request.  Returns the request to send, or `nil` and an error table to reject it. |
| `translateError(Error)` | Called for HTTP and stream errors.  Returns a replacement error table, for example with a `category` field. |
| `capabilities()` | Returns a table of fields that replace those reported by `client.capabilities()`. |

## Custom Transports

The `transport` and `streamTransport` options replace the built-in HTTP client.  They are intended for test fixtures
and for embedding the library in an application with its own HTTP stack.  Both receive the `Authorization` header,
so they must be trusted.

The `transport` function handles non-streaming requests and is called synchronously:

`Response = transport(Request)`

The `Request` table contains the `method`, the full `url`, a `headers` table, the JSON `body` and the `timeout` in
seconds.  The function returns a table with the numeric HTTP `status`, the response `body` as a string, and an
optional `headers` table.  An exception raised by the transport is reported as a retryable `transport` error.

```lua
client = openai.client({
   credential   = openai.apiKey('test-key'),
   baseURL      = 'http://127.0.0.1:12345/v1',
   testLoopback = true,

   transport = function(Request:table):table
      return {
         status = 200,
         body   = '{"id":"resp_1","output":[{"type":"message","role":"assistant",' ..
            '"content":[{"type":"output_text","text":"Hello"}]}]}'
      }
   end
})

response = client.responses.create({ model='test-model', input='Hi' })
print(response.outputText())
```

The `streamTransport` function is called as `streamTransport(Options)` for streaming requests, and returns a stream
object, or `nil` and an error table.  `Options` contains the `url`, `method`, `headers`, `body`, `timeout`,
`testLoopback` and `limits` that would be used by the built-in streaming transport.  The returned object must provide
the [stream methods](#stream-methods).

## Limitations

The following are not supported:

* Background responses, the Conversations API and the Realtime API.
* File uploads and image generation.
* Automatic retry with backoff, and retrying streams.
* WebSocket `response.steer` events and automatic reconnection.

Hosted tools other than web search are passed through to the API unchanged, but the library does not handle their
output Items specially and `capabilities()` reports them as unsupported.

The library targets the OpenAI HTTP API.  Other services that implement a compatible Responses API may work through
the `baseURL` option, but are not tested.
