The OAuth library provides an OAuth 2.0 client for Tiri, with optional OpenID Connect (OIDC) identity validation.  It
supports the authorisation code flow with S256 PKCE, the device authorisation flow, token refresh, token revocation
and local token expiry checks.  Presets are provided for Google and Microsoft, and any other provider can be
configured with explicit endpoints.

Load the library with:

```lua
import 'net/oauth2'
```

The import exposes the `oauth2` namespace.  The library depends on the Crypto, HTTP and Network modules and the
`json` and `net/url` packages, which are loaded automatically.

```lua
import 'net/oauth2'

client = oauth2.client({
   provider     = 'google',
   clientID     = 'my-app.apps.googleusercontent.com',
   clientSecret = 'my-client-secret',
   scope        = 'https://mail.google.com/',

   presentAuthorization = function(URL:str)
      print('Open this link in your browser to sign in:')
      print(URL)
   end
})

token, message, details = client.authorizeWeb()
if token then
   print('Signed in; token expires at ' .. tostring(token.expires_at))
else
   print(f'Sign-in failed: {message}')
end
```

## Table of Contents

<!-- toc -->

[Overview](#overview)

### Functions

[oauth2.client()](#oauth2client)\
[Endpoint Configuration](#endpoint-configuration)\
[Redirect URIs](#redirect-uris)

### Client Methods

[Client.authorizeWeb()](#clientauthorizeweb)\
[Client.buildAuthUrl()](#clientbuildauthurl)\
[Client.exchangeCodeForTokens()](#clientexchangecodefortokens)\
[Client.refreshToken()](#clientrefreshtoken)\
[Client.revokeToken()](#clientrevoketoken)\
[Client.validateToken()](#clientvalidatetoken)\
[Client.authorizeDevice()](#clientauthorizedevice)\
[Client.cancel()](#clientcancel)

### Usage

[Client Fields](#client-fields)\
[Token Records](#token-records)\
[Failure Results](#failure-results)\
[OpenID Connect](#openid-connect)\
[Custom Transports](#custom-transports)\
[Security Notes](#security-notes)\
[Limitations](#limitations)

<!-- /toc -->

## Overview

All operations are synchronous.  While an operation runs, it processes messages on the calling thread until it
completes, so callbacks are also invoked on that thread.  Callbacks must return promptly and may call `cancel()` to
stop the operation.

Each client permits one pending authorisation attempt or active operation at a time.  Use a separate client for each
account.  The client does not store tokens, select accounts or write anything to disk.  Saving token records, and
serialising refreshes of the same account (including across processes), is the application's responsibility.

Methods that contact the provider return a token record on success.  On failure they return `nil`, a message that is
safe to display, and a [details table](#failure-results) with a stable failure code.  Only invalid configuration and
incorrect API usage raise exceptions.

## Functions

### oauth2.client()

`Client = oauth2.client(Config)`

Creates an OAuth 2.0 client for a registered application.  The `Config` table is validated and copied when the client
is created, so later changes to `Config` or its nested tables have no effect.  An exception is raised if the
configuration is invalid.

`clientID` is required, along with either `provider` or `custom_endpoints`.  Valid options are:

| Option | Description | Default |
| :- | :- | :- |
| `clientID` | The registered client ID.  Required; at most 256 bytes. | |
| `clientSecret` | Client secret, sent using `client_secret_post` authentication.  Omit for public and native clients.  No other client authentication method is supported. | `nil` |
| `provider` | Provider preset, either `'google'` or `'microsoft'`.  Ignored if `custom_endpoints` is set. | `nil` |
| `custom_endpoints` | Endpoint table for any other provider.  See [Endpoint Configuration](#endpoint-configuration). | `nil` |
| `scope` | Space-separated list of scopes to request.  Including `openid` requires the `oidc` option. | Endpoint `default_scope` |
| `requiredScopes` | Native string array of scopes that must be granted, e.g. `array<str> { 'openid' }`.  Each must also appear in `scope`. | `nil` |
| `redirectURI` | Loopback redirect URI.  See [Redirect URIs](#redirect-uris). | `'http://127.0.0.1:0/callback'` |
| `open_browser` | Callback called as `open_browser(URL)` to present the authorisation URL.  Takes precedence over `presentAuthorization`. | `nil` |
| `presentAuthorization` | Callback called as `presentAuthorization(URL)` when `open_browser` is not set. | `nil` |
| `presentDevice` | Callback called as `presentDevice(Info)` by the device flow.  See [Client.authorizeDevice()](#clientauthorizedevice). | `nil` |
| `timeout` | Deadline for each HTTP request, in seconds.  Range `0.05..120`. | `30` |
| `authorizationTimeout` | Deadline for an entire authorisation attempt, in seconds.  Range `0.05..1800`. | `300` |
| `maxResponseBytes` | Maximum size of an HTTP response body.  Range `1024..1048576`. | `262144` |
| `oidc` | Trusted issuer configuration that enables OpenID Connect validation.  See [OpenID Connect](#openid-connect). | `nil` |
| `tokenParams` | Table of fixed string parameters added to authorisation code and refresh token requests, e.g. `{ resource='https://api.example.com' }`.  Protocol and credential parameters cannot be replaced. | `nil` |
| `allowIssuedClientID` | Permits a client ID issued by the provider during consent to be used in place of `clientID`. | `false` |
| `resolveClientID` | Callback called as `resolveClientID(Params)` by `authorizeWeb()` with the validated redirect parameters.  It returns the client ID issued during consent.  Requires `allowIssuedClientID`. | `nil` |
| `transport` | Replacement HTTP transport, for test fixtures and embedding.  See [Custom Transports](#custom-transports). | `nil` |
| `testLoopback` | Permits endpoints on the literal address `127.0.0.1`, including over plain HTTP.  For test fixtures only. | `false` |

Option names are case-sensitive.  The snake-case names `client_id`, `client_secret` and `redirect_uri` are rejected
with an error that names their replacements.

The `open_browser`, `presentAuthorization` and `presentDevice` callbacks are copied to the returned client and can be
replaced there at any time.  All other options are fixed when the client is created.

### Endpoint Configuration

The `custom_endpoints` table describes a provider's endpoints.  When it is not set, the preset named by `provider` is
used instead.

| Field | Description |
| :- | :- |
| `auth_endpoint` | Authorisation endpoint URL.  Required.  Must not contain a query string; use `auth_params` instead. |
| `token_endpoint` | Token endpoint URL.  Required. |
| `revoke_endpoint` | RFC 7009 revocation endpoint URL.  Required by `revokeToken()`. |
| `device_endpoint` | RFC 8628 device authorisation endpoint URL.  Required by `authorizeDevice()`. |
| `supports_device_flow` | Must be `true` to enable `authorizeDevice()`. |
| `default_scope` | Scope requested when the `scope` option is not set. |
| `auth_params` | Table of extra string parameters added to every authorisation URL. |

Endpoint URLs must use HTTPS with a DNS name or IPv4 address.  User credentials, fragments, whitespace and
backslashes are not permitted, and IPv6 literals are not supported.

The provider presets supply the following configuration.  Neither enables the device flow.

| Provider | Endpoints | Default scope | Notes |
| :- | :- | :- | :- |
| `google` | Authorisation, token and revocation. | `https://mail.google.com/` | Adds `access_type=offline` so that a refresh token is issued. |
| `microsoft` | Authorisation and token, using the `common` tenant. | `https://outlook.office.com/SMTP.Send` | No revocation endpoint is available. |

The library never forces the consent screen.  Pass `prompt='consent'` through `ExtraParams` if the provider must ask
the user again, for example to obtain a new Google refresh token.

### Redirect URIs

The redirect URI must be an IPv4 loopback HTTP URI in the form `http://127.0.0.1:Port/Path`, as recommended for
native applications by RFC 8252.  The port must be stated explicitly, and the path may contain only letters, digits,
`/`, `_` and `-`.  Query strings, fragments, host names such as `localhost` and IPv6 addresses are not supported.

A port of `0` asks `authorizeWeb()` to listen on an ephemeral port, and the URI sent to the provider uses the port
that was bound.  Most providers accept any port for loopback redirects, but if yours requires an exact match, register
and configure a fixed port.  `buildAuthUrl()` always requires a non-zero port.

## Client Methods

### Client.authorizeWeb()

`Token, Message, Details = Client.authorizeWeb([ExtraParams])`

Performs the complete authorisation code flow using a temporary loopback listener, and is the recommended way for a
desktop application to sign a user in.

1. A listener is bound to `127.0.0.1` on the redirect URI's port.
2. A new attempt is created and its authorisation URL is passed to `open_browser`, or `presentAuthorization` if that
   is not set.  The callback can return `false` to report that it could not present the URL.
3. The method waits for the browser to be redirected back to the listener.  The first request with the correct
   method, path, `Host` header and `state` completes the attempt.  Invalid requests are rejected and do not affect
   the attempt.
4. The listener is closed and the authorisation code is exchanged for tokens.

The entire flow is limited to `authorizationTimeout` seconds.  The listener accepts at most four sockets, and each
connection has five seconds to send a request of no more than 8KB.  The page returned to the browser contains fixed
text only.

`ExtraParams` is an optional table of additional string parameters for the authorisation URL, such as `login_hint`
or `prompt`.  These override the endpoint's `auth_params` but cannot replace `response_type`, `client_id`,
`redirect_uri`, `scope`, `state`, `nonce` or the PKCE parameters.

```lua
token, message, details = client.authorizeWeb({ login_hint='user@example.com' })
if not token then
   if details.code is 'access_denied' then
      print('Sign-in was declined.')
   else
      print(f'Sign-in failed: {message}')
   end
end
```

Failure codes specific to this method include:

| Code | Meaning |
| :- | :- |
| `presentation_required` | Neither `open_browser` nor `presentAuthorization` is set. |
| `browser_failed` | The presentation callback returned `false`. |
| `access_denied` | The user declined consent. |
| `timeout` | No valid redirect was received within `authorizationTimeout`. |
| `cancelled` | `cancel()` was called. |
| `web_flow_failed` | An unexpected error occurred, including an exception raised by a callback. |

### Client.buildAuthUrl()

`URL = Client.buildAuthUrl([ExtraParams])`

Creates a pending authorisation attempt and returns its authorisation URL.  Use this method instead of
`authorizeWeb()` when the application receives the redirect itself, for example through an existing HTTP server.
Complete the attempt by calling `exchangeCodeForTokens()`.

Each attempt generates a new `state` value, an S256 PKCE verifier and, for OIDC clients, a `nonce`.  The client's
`state` and `pkce` fields expose these values until the attempt is consumed or cancelled.  The attempt expires after
`authorizationTimeout` seconds.  `ExtraParams` is handled as for `authorizeWeb()`.

An exception is raised if the redirect URI's port is `0`, if `ExtraParams` contains a reserved or non-string
parameter, or if an attempt or operation is already pending.  Call `cancel()` before starting a replacement attempt.

### Client.exchangeCodeForTokens()

`Token, Message, Details = Client.exchangeCodeForTokens(Code, [IssuedClientID])`

Exchanges the authorisation code from a redirect for tokens, completing the attempt created by `buildAuthUrl()`.

This method does not see the redirect request, so the application must validate it first.  Confirm that the request
used the expected method, path and `Host`, that no parameter is duplicated, and that its `state` matches the client's
`state` field.  If the redirect contains an `error` parameter, the user declined or the provider failed, and the
code must not be exchanged.

The attempt is consumed before the token request is sent, so a failed exchange cannot be retried with the same code.
The exchange fails with `no_attempt` if no attempt is pending or the attempt has expired, and the token request must
also complete before the attempt expires.

`IssuedClientID` is an optional client ID issued by the provider during consent.  It requires the
`allowIssuedClientID` option and replaces `clientID` for this exchange and for refreshes of the resulting token.

```lua
import 'net/oauth2'
module crypto as mCrypto

client = oauth2.client({
   provider    = 'microsoft',
   clientID    = '00000000-0000-0000-0000-000000000000',
   redirectURI = 'http://127.0.0.1:8400/callback'
})

auth_url = client.buildAuthUrl()
-- Present auth_url to the user, then receive the redirect at http://127.0.0.1:8400/callback.

function onRedirect(Params:table):<table, str, table>
   -- The caller has already checked the method, path, Host header and duplicate parameters.
   if not Params.state or not client.state then return nil, 'Invalid redirect' end

   -- A mismatched state is ignored so that the attempt remains pending.
   err, equal = mCrypto.ConstantTimeEqual(Params.state, client.state)
   if err != ERR_Okay or equal != 1 then return nil, 'Invalid redirect' end

   if Params.error != nil then
      client.cancel()
      return nil, 'Sign-in was declined'
   end

   return client.exchangeCodeForTokens(Params.code)
end
```

### Client.refreshToken()

`Token, Message, Details = Client.refreshToken(Previous)`

Obtains a new token record using a refresh token.  `Previous` is normally the token record previously returned by
this client.  Clients that do not use OIDC can pass the refresh token string instead.

OIDC clients require the previous record, because a new ID token must match its issuer, subject, client ID and
original nonce.  If the provider does not return a new ID token, the previous identity is retained.  The refresh fails
with `identity_required` if the record does not hold a validated identity from the configured issuer.

If the provider does not issue a replacement refresh token, the previous refresh token is copied to the new record.
Providers that rotate refresh tokens invalidate the previous token, so the application must save the new record
before the next refresh.

```lua
refreshed, message, details = client.refreshToken(token)
if refreshed then
   token = refreshed
   saveToken(token) -- Application-defined storage
elseif details.code is 'invalid_grant' then
   -- The refresh token is expired or revoked; the user must sign in again.
end
```

### Client.revokeToken()

`Success, Message, Details = Client.revokeToken(Token, [Hint])`

Revokes an access token or refresh token at the endpoint's `revoke_endpoint`, as defined by RFC 7009.  `Hint` is an
optional token type hint, either `'access_token'` or `'refresh_token'`.

Returns `true` if the provider responded with HTTP 200, which may have an empty body.  Otherwise returns `nil`, a
message and a details table.  The failure code is `unsupported` if no revocation endpoint is configured, and
`invalid_request` if the parameters are invalid.

Revocation does not alter the caller's token record.  The application should delete any saved copy itself.

### Client.validateToken()

`Valid, Message = Client.validateToken(Token)`

Checks whether a token record holds an access token that has not reached its `expires_at` time.  A record without an
expiry time is treated as unexpired.

This check is local only.  It does not contact the provider or verify the token's signature or identity, so a token
that passes the check can still be rejected by the provider.  To refresh before expiry, compare the current time
against the record's `refresh_at` field instead.

### Client.authorizeDevice()

`Token, Message, Details = Client.authorizeDevice()`

Performs the device authorisation flow defined by RFC 8628.  The flow suits devices that cannot open a browser: the
user completes authorisation on another device by visiting a URL and entering a short code.

The device flow is available only if `custom_endpoints` includes a `device_endpoint` and sets
`supports_device_flow=true`, and a `presentDevice` callback is set.  It is not supported by the provider presets or
by OIDC clients, and fails with `unsupported_device_flow` in those cases.

The `presentDevice` callback receives a table with the fields to show to the user:

| Field | Description |
| :- | :- |
| `user_code` | The code that the user enters. |
| `verification_uri` | The URL that the user visits. |
| `expires_in` | Seconds until the code expires. |

The device code itself is a credential and is never passed to the callback.  The callback can return `false` to
cancel the flow.

After presentation, the token endpoint is polled at the interval requested by the provider, five seconds by default.
`slow_down` responses add five seconds to the interval, and transport failures and timeouts double it.  Polling ends
when the user completes authorisation, the provider denies or expires the request, the earlier of the code's expiry
and `authorizationTimeout` is reached, or the operation is cancelled.  `tokenParams` are not sent with device flow
requests.

```lua
client = oauth2.client({
   clientID = 'my-device-app',
   scope    = 'api offline_access',

   custom_endpoints = {
      auth_endpoint        = 'https://auth.example.com/authorize',
      token_endpoint       = 'https://auth.example.com/token',
      device_endpoint      = 'https://auth.example.com/device/code',
      supports_device_flow = true
   },

   presentDevice = function(Info:table)
      print(f'Visit {Info.verification_uri} and enter the code {Info.user_code}')
   end
})

token, message = client.authorizeDevice()
```

### Client.cancel()

`Client.cancel()`

Cancels the pending authorisation attempt or active operation.  Pending attempt data, including the `state` and `pkce`
fields, is cleared immediately.  An active operation detects the cancellation while processing messages and fails
with the `cancelled` code.

This method may be called at any time, including from a callback, and does nothing if no attempt or operation is
pending.  It cannot interrupt a callback or custom transport that blocks without returning.

## Client Fields

| Field | Description |
| :- | :- |
| `clientID` | The configured client ID. |
| `scope` | The requested scope. |
| `redirectURI` | The configured redirect URI. |
| `state` | The pending attempt's `state` value, or `nil`. |
| `pkce` | The pending attempt's PKCE values as a table containing `code_verifier`, `code_challenge` and `code_challenge_method`, or `nil`. |
| `open_browser` | Authorisation URL presentation callback.  Can be replaced. |
| `presentAuthorization` | Alternative authorisation URL presentation callback.  Can be replaced. |
| `presentDevice` | Device flow presentation callback.  Can be replaced. |

The `clientID`, `scope`, `redirectURI`, `state` and `pkce` fields are informational, and changing them has no effect
on the client.  The `state` and `pkce` values are secrets for the duration of an attempt and must not be logged.

## Token Records

Successful operations return a token record containing the following fields.  The values are validated, and fields
returned by the provider that are not listed here are discarded.

| Field | Description |
| :- | :- |
| `access_token` | The access token. |
| `token_type` | Always `'Bearer'`. |
| `refresh_token` | The refresh token, or `nil` if none was issued. |
| `expires_in` | Access token lifetime in seconds, as reported by the provider, or `nil`. |
| `expires_at` | Expiry time in Unix seconds, or `nil` if the provider did not report a lifetime. |
| `refresh_at` | Suggested time to refresh, in Unix seconds.  This is up to 60 seconds before `expires_at`, and never earlier than `earliest_refresh_at`. |
| `earliest_refresh_at` | Earliest refresh time requested by the provider, in Unix seconds, or `nil`. |
| `scope` | The granted scopes.  If the provider omits them, the previously granted or requested scopes are assumed. |
| `id_token` | The raw OIDC ID token, or `nil`. |
| `identity` | Validated OIDC identity, or `nil`.  See below. |
| `validated_oidc` | `true` if `identity` holds a validated identity. |
| `clientID` | The client ID that the token was issued to. |
| `nonce` | The OIDC nonce of the original authorisation attempt, or `nil`. |

The `identity` table contains the `issuer`, `subject` (the user's stable identifier at the issuer), `clientID`, and
`claims`, which holds all claims from the validated ID token.  Records from clients that do not use OIDC never contain
an identity.

Granted scopes are checked on every token response.  The operation fails with `invalid_token` if the provider grants
a scope that was not requested, or does not grant every scope in `requiredScopes`.

Token records contain credentials and personal data.  Store them securely and do not log them.

## Failure Results

When an operation fails, the third result is a details table:

| Field | Description |
| :- | :- |
| `code` | A stable failure code, listed below. |
| `message` | A message that is safe to display, normally in the form `OAuth request failed (code)`. |
| `status` | The HTTP status of the provider's response, or `0` if no response was received. |
| `bodyBytes` | Size of the provider's response body in bytes, or `0`. |

Error descriptions, response bodies, headers and URLs returned by the provider are never included, because they can
echo credentials.

The following codes are reported by the library:

| Code | Meaning |
| :- | :- |
| `busy` | Another attempt or operation is pending on this client. |
| `cancelled` | The operation was cancelled by `cancel()` or by a presentation callback. |
| `timeout` | A request or the authorisation attempt exceeded its deadline. |
| `transport` | The HTTP request could not be completed. |
| `invalid_endpoint` | An endpoint URL failed validation. |
| `invalid_response` | The provider's response was not a valid JSON object. |
| `response_limit` | The response body exceeded `maxResponseBytes`. |
| `http_error` | The provider returned an HTTP error without a recognised OAuth error code.  Redirects are reported this way and are never followed. |
| `invalid_token` | The token response failed validation, including OIDC ID token validation and scope checks. |
| `no_attempt` | `exchangeCodeForTokens()` was called with no pending attempt, or the attempt expired. |
| `invalid_code` | The authorisation code is missing or too long. |
| `invalid_client` | An issued client ID was supplied without `allowIssuedClientID`, or is invalid. |
| `invalid_refresh_token` | No usable refresh token was supplied to `refreshToken()`. |
| `identity_required` | An OIDC refresh was attempted without a validated token record. |
| `unsupported` | `revokeToken()` was called without a revocation endpoint. |
| `invalid_request` | `revokeToken()` received invalid parameters. |
| `presentation_required` | No presentation callback is set for the requested flow. |
| `presentation_failed` | The `presentDevice` callback raised an exception. |
| `browser_failed` | The authorisation URL presentation callback returned `false`. |
| `web_flow_failed` | An unexpected error occurred in `authorizeWeb()`. |
| `unsupported_device_flow` | The device flow is not enabled for this client. |
| `invalid_device_response` | The device authorisation response was invalid. |
| `device_flow_failed` | An unexpected error occurred in `authorizeDevice()`. |

The following standard OAuth error codes are passed through from the provider's error response:

`invalid_request`, `invalid_client`, `invalid_grant`, `invalid_scope`, `unauthorized_client`,
`unsupported_grant_type`, `access_denied`, `authorization_pending`, `slow_down`, `expired_token`,
`temporarily_unavailable` and `server_error`.

## OpenID Connect

OIDC validation is enabled by setting the `oidc` option to a table that names a trusted issuer.  It is required when
`scope` includes `openid`.  The ID token from each token response is then verified, and the result is returned in the
token record's `identity` field.

```lua
client = oauth2.client({
   clientID = 'my-app',
   scope    = 'openid email offline_access',

   custom_endpoints = {
      auth_endpoint  = 'https://login.example.com/authorize',
      token_endpoint = 'https://login.example.com/token'
   },

   oidc = { issuer='https://login.example.com' },

   presentAuthorization = function(URL:str)
      print(f'Sign in at: {URL}')
   end
})

token = client.authorizeWeb()
if token then
   print(f'Signed in as {token.identity.subject}')
end
```

The `oidc` table accepts the following options:

| Option | Description | Default |
| :- | :- | :- |
| `issuer` | The trusted issuer URL, which must exactly match the `iss` claim.  Required. | |
| `discoveryURL` | Discovery document URL.  Must have the same origin as `issuer`. | Issuer + `/.well-known/openid-configuration` |
| `jwksURL` | Pins the exact JWKS URL.  Required if the discovery document names a JWKS URL on another origin. | `nil` |
| `cacheSeconds` | Maximum lifetime of the cached discovery document and keys, in seconds.  Range `0..3600`. | `300` |
| `clockSkew` | Permitted clock difference when checking time claims, in seconds.  Range `0..300`. | `60` |
| `requireCallbackIssuer` | Requires the redirect to `authorizeWeb()` to include an `iss` parameter that matches `issuer`. | `false` |

The discovery document and key set are fetched when a token is first validated, and are cached privately by each
client.  Cache entries live for no longer than 300 seconds, `cacheSeconds` or the server's `Cache-Control` and `Age`
headers, whichever is shortest.  If an ID token refers to an unknown key, the key set is fetched again, at most once
per minute.

ID tokens are verified as follows:

* The signature must use RS256 with an RSA key from the issuer's key set.  Other algorithms, and tokens with `crit`,
  `jku`, `jwk`, `x5u` or `b64` headers, are rejected.  A key set may contain at most 32 keys with unique key IDs.
* `iss` must equal `issuer`, `sub` must be present, and `exp`, `iat`, `nbf` and `auth_time` must be valid within the
  permitted clock skew.
* `aud` must contain the client ID.  If it contains other audiences, `azp` must equal the client ID.
* `nonce` must match the attempt's nonce.  On refresh, a `nonce` claim may be omitted, but must match if present.
* On refresh, `sub` and any `auth_time` claim must match the previous identity.
* `at_hash` is verified against the access token if present.

The issuer is never derived from an unverified token, and token headers or claims cannot cause requests to other
addresses.  For Microsoft accounts, configure a specific tenant's issuer and endpoints rather than the `common`
preset.  A redirect to `authorizeWeb()` that includes an `iss` parameter is always checked against `issuer`.

## Custom Transports

The `transport` option replaces the built-in HTTP client.  It is intended for test fixtures and for embedding the
library in an application with its own HTTP stack.  The transport is a synchronous function:

`Response = transport(Request)`

The `Request` table contains:

| Field | Description |
| :- | :- |
| `method` | `'GET'` or `'POST'`. |
| `url` | The validated endpoint URL. |
| `form` | Table of form parameters to send as `application/x-www-form-urlencoded`, or `nil` for `GET`. |
| `deadline` | The monotonic time, in seconds, by which the request must complete. |

The function returns a table with the numeric HTTP `status`, the response `body` as a string, and optionally a
`headers` table with lower-case names.  An exception raised by the transport fails the request with the `transport`
code.

The transport receives credentials, so it must be trusted.  It is responsible for enforcing the deadline, TLS
certificate checks and response size limits, and must not follow redirects.

```lua
client = oauth2.client({
   clientID    = 'test-client',
   scope       = 'api',
   redirectURI = 'http://127.0.0.1:12345/callback',

   custom_endpoints = {
      auth_endpoint  = 'https://issuer.invalid/authorize',
      token_endpoint = 'https://issuer.invalid/token'
   },

   transport = function(Request:table):table
      return { status=200, body='{"access_token":"fixture","token_type":"Bearer","expires_in":3600}' }
   end
})

client.buildAuthUrl()
token = client.exchangeCodeForTokens('fixture-code')
```

## Security Notes

* Authorisation URLs, `state` and `pkce` values, authorisation codes and token records are all secrets.  The library
  never prints, logs or stores them, and applications should do the same.  Show the authorisation URL to the user,
  but do not write it to log files.
* Avoid enabling HTTP or network debug logging while handling credentials.
* Protocol JSON is parsed with a strict decoder that rejects duplicate members, invalid escapes, malformed UTF-8 and
  trailing data, with a nesting depth limit of 24.
* `testLoopback` and `transport` weaken the library's network checks and are intended for tests.

## Limitations

The following are not supported:

* Implicit and hybrid grants.
* Client authentication methods other than `client_secret_post`.
* OIDC ID token signatures other than RS256.
* OIDC with the device flow.
* IPv6 redirect URIs and endpoint addresses.

The Google and Microsoft presets provide endpoint and default scope configuration for the authorisation code flow.
Application registration, permitted scopes and consent requirements are configured with each provider.
