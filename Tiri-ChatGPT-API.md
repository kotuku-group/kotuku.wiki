The ChatGPT library implements Sign-in with ChatGPT, which lets an application use a person's ChatGPT plan to access
OpenAI models instead of an API key.  It manages account registration, browser sign-in, protected credential storage,
token refresh and sign-out, and provides [OpenAI API](./Tiri-OpenAI-API) clients that apply the restrictions of the
ChatGPT-plan route.

The ChatGPT-plan route is an OpenAI preview and this library should be treated as an alpha-stage project.  This release implements the contract as checked on 1 October 2026, and
OpenAI may change it.  The library is not the Codex coding-agent runtime.

Load the library with:

```lua
import 'ai/chatgpt'
```

The import exposes the `chatgpt` namespace.  The library is part of the `ai/openai` package and depends on the
`net/oauth2` package and the Crypto module.  Add `import 'ai/openai'` as well if the
application uses `openai` functions directly, such as `openai.toolRegistry()`.

```lua
import 'ai/chatgpt'

accounts = chatgpt.accountManager({
   applicationName = 'My Application',

   presentAuthorization = function(URL:str)
      print('Open this link in your browser to sign in with ChatGPT:')
      print(URL)
   end
})

account = accounts.active()
if not account or account.status() is chatgpt.status.signedOut or
   account.status() is chatgpt.status.reauthorisationRequired then
   account, err = accounts.signIn()
   if err then raise err.message end
end

models, err = account.models()
if err then raise err.message end

client = account.openAI()
stream, err = client.responses.create({
   model = models[0].id,
   input = array<table> { { role='user', content='Say hello in five words.' } }
})
if err then raise err.message end

while stream.state() is 'pending' or stream.state() is 'open' do
   processing.sleep(0.1)
end

response, err = stream.result()
if response then print(response.outputText()) else print(f'Request failed: {err.message}') end
```

## Table of Contents

<!-- toc -->

[Overview](#overview)

### Functions

[chatgpt.accountManager()](#chatgptaccountmanager)\
[chatgpt.protectedStore()](#chatgptprotectedstore)\
[chatgpt.policy()](#chatgptpolicy)\
[chatgpt.classifyError()](#chatgptclassifyerror)\
[chatgpt.status](#chatgptstatus)\
[chatgpt.usageSettingsURL](#chatgptusagesettingsurl)

### Manager Methods

[Manager.signIn()](#managersignin)\
[Manager.reauthorise()](#managerreauthorise)\
[Manager.accounts()](#manageraccounts)\
[Manager.active()](#manageractive)\
[Manager.select()](#managerselect)\
[Manager.disconnect()](#managerdisconnect)\
[Manager.usageSettings()](#managerusagesettings)\
[Manager.apiKeyClient()](#managerapikeyclient)

### Accounts

[Account.info()](#accountinfo)\
[Account.status()](#accountstatus)\
[Account.models()](#accountmodels)\
[Account.openAI()](#accountopenai)\
[Account.credential()](#accountcredential)\
[Account.refresh()](#accountrefresh)

### Usage

[Account Status](#account-status)\
[Making Requests](#making-requests)\
[Errors and Recovery](#errors-and-recovery)\
[Token Refresh](#token-refresh)\
[Credential Storage](#credential-storage)\
[Custom Stores](#custom-stores)\
[Security Notes](#security-notes)\
[Limitations](#limitations)

<!-- /toc -->

## Overview

An account manager stores one or more registrations.  A registration is created the first time a person signs in,
and holds the client ID that OpenAI issues to the application for that person, their verified identity, and their
current token set.  One registration is the active account, which is restored when the application starts again.
Two registrations remain separate even if they share an email address.

Applications work with account objects rather than tokens.  Refresh tokens and ID tokens never leave the manager.
An account object provides model listing and `ai/openai` clients that are bound to that account's credentials, and
access tokens are refreshed automatically before requests are sent.

Sign-in, refresh and revocation are synchronous.  They process messages on the calling thread until complete, and
callbacks are invoked on that thread.  Methods return `nil` (or `false`) and an [error table](#errors-and-recovery)
on failure.  Exceptions are raised only for invalid configuration, incorrect API usage and credential storage
failures.

## Functions

### chatgpt.accountManager()

`Manager = chatgpt.accountManager(Options)`

Creates an account manager and loads its saved state.  If no state exists, a new state is created with a random,
stable installation identifier (`ext_agent_host_id`) and saved immediately.  An exception is raised if the options are
invalid, or if the saved state cannot be read or fails validation.

Valid options are:

| Option | Description | Default |
| :- | :- | :- |
| `applicationName` | The application's name, shown to the person when they register.  Required; at most 128 bytes without control characters. | |
| `openBrowser` | Callback called as `openBrowser(URL)` to open the sign-in page.  Takes precedence over `presentAuthorization`. | `nil` |
| `presentAuthorization` | Callback called as `presentAuthorization(URL)` when `openBrowser` is not set. | `nil` |
| `openSettings` | Callback called as `openSettings(URL)` by `usageSettings()`.  Falls back to `openBrowser`. | `nil` |
| `storage` | A custom credential store.  See [Credential Storage](#credential-storage). | `chatgpt.protectedStore()` |
| `storagePath` | File path for the default store. | `'user:config/ai_chatgpt_credentials.json'` |
| `authTimeout` | Timeout for each OAuth HTTP request, in seconds. | `30` |
| `authorizationTimeout` | Time allowed for the person to complete browser sign-in, in seconds. | `300` |
| `redirectURI` | Loopback redirect URI for sign-in.  See the [OAuth API](./Tiri-OAuth-API#redirect-uris). | `'http://127.0.0.1:0/auth/callback'` |

Sign-in requires either `openBrowser` or `presentAuthorization`.  The URL passed to them contains single-use values
and, for returning accounts, an ID token hint.  Show it only to the person signing in, and never log or store it.

Run one account manager per credential file.  See [Credential Storage](#credential-storage) for details.

### chatgpt.protectedStore()

`Store = chatgpt.protectedStore([Path])`

Creates the default file-backed credential store, which `accountManager()` uses when no `storage` option is given.
`Path` defaults to `user:config/ai_chatgpt_credentials.json`.  See [Credential Storage](#credential-storage).

### chatgpt.policy()

`Policy = chatgpt.policy([Options])`

Creates the ChatGPT-plan request policy.  Account clients attach this policy automatically, so it is only needed for
custom integrations or for checking requests in advance.  `Options` can contain an `onError(Error)` callback, which
receives every classified error.

The policy's `validate(Request)` function applies the rules in [Making Requests](#making-requests), and returns the
adjusted request or `nil` and an error.  Its `translateError(Error)` function classifies errors in the same way as
`chatgpt.classifyError()`.

### chatgpt.classifyError()

`Classified = chatgpt.classifyError(Error)`

Returns a copy of an `ai/openai` or `net/oauth2` error table, with `category` and `retryable` set if its `code` is
recognised.  See [Errors and Recovery](#errors-and-recovery).

### chatgpt.status

A table of the [account status](#account-status) values, such as `chatgpt.status.enabled`.  Compare against these
constants rather than literal strings.

### chatgpt.usageSettingsURL

The URL of the ChatGPT usage settings page, `https://chatgpt.com/#settings/Usage`.  People manage each application's
access to their ChatGPT plan on this page.

## Manager Methods

### Manager.signIn()

`Account, Error = Manager.signIn([AccountID], [SignInOptions])`

Signs in through the system browser, using a temporary listener on `127.0.0.1` to receive the redirect.  On success,
the account becomes the active account and is returned.

Without `AccountID`, the person signs in and approves the application, OpenAI issues a client ID for the
registration, and a new registration is created.

With `AccountID`, the person signs in to an existing registration again.  The saved client ID, ID token hint and
email login hint are sent, and the person who signs in must be the same as the stored account, otherwise the sign-in
fails with `identity_mismatch`.

The ID token is verified against OpenAI's published keys before anything is saved.  If the person did not grant
ChatGPT-plan usage, the account is saved with the `identity_only` status.

`SignInOptions` is an optional table for existing registrations:

| Option | Description |
| :- | :- |
| `consent` | `true` asks OpenAI to show the consent screen again. |
| `forceReconsent` | `true` adds the `force_reconsent` parameter.  Use it only when OpenAI has confirmed it for your integration. |

Sign-in failures use the codes of the [OAuth API](./Tiri-OAuth-API#failure-results), such as `access_denied` when
the person declines, `timeout` and `cancelled`.  The library adds `account_not_found`, `identity_mismatch` and
`invalid_registration`.

### Manager.reauthorise()

`Account, Error = Manager.reauthorise(AccountID, [SignInOptions])`

Signs in to an existing registration again.  This is the same as `signIn()` with a required `AccountID`.  Pass
`{ consent=true }` to show the consent screen, for example after the person has changed the application's plan usage
permissions.

### Manager.accounts()

`Accounts = Manager.accounts()`

Returns a native array of summary tables for every stored registration, suitable for an account selection list.
Summaries never contain tokens.

| Field | Description |
| :- | :- |
| `id` | The registration's identifier within this manager. |
| `clientID` | The client ID issued to the application for this registration. |
| `subject` | The person's stable identifier at OpenAI. |
| `email` | The person's email address, if known. |
| `label` | Display label: the email address, or the subject if there is none. |
| `status` | The [account status](#account-status). |
| `active` | `true` for the active account. |
| `planUsage` | `true` if the status is `plan_usage_enabled`. |

### Manager.active()

`Account = Manager.active()`

Returns the [account object](#account-methods) for the active account, or `nil` if no account is active.

### Manager.select()

`Account, Error = Manager.select(AccountID)`

Makes a stored registration the active account, saves the selection and returns its account object.  Returns `nil`
and an `account_not_found` error if the registration does not exist.  `Manager.switch()` is an alias.

List models again after switching, because the models available differ between accounts.

### Manager.disconnect()

`Success, Error = Manager.disconnect(AccountID, [DisconnectOptions])`

Signs out of an account.  The refresh token is revoked at OpenAI where possible.  The account's tokens are then
removed from storage whether or not revocation succeeded, its status becomes `signed_out`, and it is no longer the
active account.

The registration is kept so that the person can sign in again later.  Set `forget=true` in `DisconnectOptions` to
delete the registration as well.

Returns `true` if revocation was confirmed or there was no refresh token to revoke.  If revocation failed, returns
`false` and an error table whose `localCredentialsCleared` field is `true` and `remoteRevocationConfirmed` field is
`false`.  In that case, ask the person to remove the application's access in their ChatGPT settings.

```lua
for summary in values(accounts.accounts()) do
   ok, err = accounts.disconnect(summary.id, { forget=true })
   if not ok and err and err.localCredentialsCleared then
      print(f'Signed out of {summary.label}, but OpenAI did not confirm revocation.')
   end
end
```

### Manager.usageSettings()

`URL = Manager.usageSettings()`

Opens the ChatGPT usage settings page through the `openSettings` callback, or `openBrowser` if that is not set, and
returns its URL.  Use this to help the person enable plan usage for the application or check their usage limits.

### Manager.apiKeyClient()

`Client = Manager.apiKeyClient(Key, [ClientOptions])`

Creates an ordinary [OpenAI API](./Tiri-OpenAI-API) client that uses an API key and is billed to that API account.
`ClientOptions` accepts any `openai.client()` option except `credential`.

This is the fallback for when ChatGPT-plan usage is unavailable.  The manager never changes how usage is billed on its
own; call this only after the person has chosen to use an API key.

## Account Methods

Account objects are returned by `active()`, `select()` and `signIn()`.  Each object refers to a registration by its
ID, so it always reflects the manager's current state.

### Account.info()

`Info = Account.info()`

Returns the account's [summary table](#manageraccounts), or `nil` if the registration has been deleted.

### Account.status()

`Status = Account.status()`

Returns the account's [status](#account-status), or `signed_out` if the registration has been deleted.

### Account.models()

`Models, Error = Account.models()`

Returns the models that this account can use, in the format of the OpenAI API's
[models.list()](./Tiri-OpenAI-API#clientmodelslist).  Only models that the provider marks as listed are returned.
Pass a model's `id` to requests unchanged.

### Account.openAI()

`Client = Account.openAI([ClientOptions])`

Returns an [OpenAI API](./Tiri-OpenAI-API) client that uses this account's credentials and the ChatGPT-plan policy.
`ClientOptions` accepts the `openai.client()` options, such as `timeout`, `retry` and `streamLimits`, with these
exceptions:

* `credential` and `policy` are owned by the account; supplying either raises an exception.
* `baseURL` is always `https://api.openai.com/v1`, because the account's tokens are only valid there.  Any other value
  raises an exception.

The client's `capabilities()` reports `nonStreaming=false`, `previousResponseID=false`, `chatGPTPlan=true` and a
credential with `billing='chatgpt_plan'`.

### Account.credential()

`Credential = Account.credential()`

Returns the account's credential provider, for integrations that construct their own requests.  Each call to its
`authorization()` function refreshes the access token if necessary.

### Account.refresh()

`Account, Error = Account.refresh()`

Refreshes the account's tokens immediately and returns the account object.  This is not normally necessary, because
tokens are refreshed automatically before requests.

## Account Status

| Constant | Value | Meaning |
| :- | :- | :- |
| `chatgpt.status.signedOut` | `signed_out` | Not signed in.  Call `signIn()` with the account's ID. |
| `chatgpt.status.identityOnly` | `identity_only` | Signed in, but the person did not grant ChatGPT-plan usage. |
| `chatgpt.status.enabled` | `plan_usage_enabled` | Signed in with ChatGPT-plan usage. |
| `chatgpt.status.refreshing` | `refreshing` | Tokens are being refreshed. |
| `chatgpt.status.usageLimited` | `usage_limited` | The plan's usage limit has been reached. |
| `chatgpt.status.ineligible` | `ineligible` | The account or plan is not eligible for this route. |
| `chatgpt.status.revoked` | `revoked` | Access was revoked.  Tokens have been removed. |
| `chatgpt.status.temporarilyUnavailable` | `temporarily_unavailable` | The service is temporarily unavailable, or a token refresh is not yet permitted. |
| `chatgpt.status.reauthorisationRequired` | `reauthorisation_required` | The person must sign in again.  Tokens have been removed. |

The status is set to `plan_usage_enabled` or `identity_only` when the person signs in or tokens are refreshed.  It
changes to one of the failure statuses when a request or refresh fails with the corresponding error category, and
the change is saved.

The status records the last known state of the account; it is not cleared by a later successful request, and it
does not prevent requests from being sent.  Use it to explain the account's state in the user interface, and use the
error returned by each request to decide what to do next.

## Making Requests

Account clients apply the ChatGPT-plan policy to every `responses.create()` request.  The policy checks the request
before anything is sent, and fails with a `capability` error that names the problem in `param` if the request is not
supported.

* **Streaming is mandatory.**  The policy sets `stream=true`, so `responses.create()` always returns a
  [stream](./Tiri-OpenAI-API#streaming), even if `stream` is not set.  Setting `stream=false` is an error.
* **Requests are stateless.**  The policy sets `store=false`, and `store=true` is an error.  The `input` must be a
  native array of Items that holds the complete conversation; a string input is rejected.  Use
  [openai.history()](./Tiri-OpenAI-API#conversation-history) to maintain it.
* **System messages are not supported.**  Use the `instructions` field or a `developer` role message instead.
* **Some fields are not supported.**  The fields `background`, `conversation`, `max_output_tokens`,
  `max_tool_calls`, `metadata`, `moderation`, `multi_agent`, `previous_response_id`, `prompt`,
  `prompt_cache_retention`, `safety_identifier`, `temperature`, `top_logprobs`, `top_p`, `truncation` and `user` are
  rejected.
* **Only some tools are supported.**  The `tools` array may contain `function`, `custom` and `namespace` tools, and
  `web_search`.  Namespaces and `additional_tools` input Items may contain only `function` and `custom` tools.  Hosted
  tools such as `file_search`, `code_interpreter`, `image_generation` and `mcp` are rejected.

OpenAI's preview documentation recommends grouping function tools in namespaces, although the policy also accepts
them at the top level.  Use the `namespace` option of [Registry.register()](./Tiri-OpenAI-API#registryregister) to
group them.

The policy does not check whether the model is available to the account.  Choose models from `account.models()`.

```lua
import 'ai/chatgpt'
import 'ai/openai'

history = openai.history(array<table> {
   { role='developer', content='Answer in one short paragraph.' },
   { role='user', content='What causes the seasons?' }
})

stream, err = client.responses.create({ model=model_id, input=history.items() })
if err then raise err.message end

stream.onEvent(function(Event:table)
   if Event.type is 'response.output_text.delta' then io.write(Event.delta) end
end)

while stream.state() is 'pending' or stream.state() is 'open' do
   processing.sleep(0.1)
end

response, err = stream.result()
if response then history.appendResponse(response) end
```

## Errors and Recovery

Errors use the [OpenAI API's error table](./Tiri-OpenAI-API#errors), with diagnostics bounded and redacted in the
same way.  ChatGPT-plan failures add a `category` field, which is the field to act on:

| Category | Meaning | Suggested action |
| :- | :- | :- |
| `ineligible` | The account or plan is not eligible for this route.  Also used for HTTP 403. | Explain, and offer another account or `apiKeyClient()`. |
| `usage_limited` | The plan's usage limit has been reached. | Explain, and offer `usageSettings()` or `apiKeyClient()`.  Do not retry automatically. |
| `temporarily_unavailable` | The service is temporarily unavailable (including HTTP 503), or a token refresh is not yet permitted. | Retry later with a bounded backoff.  If `retryAt` is present, wait until that Unix time. |
| `unsupported_capability` | The request used a feature that this route does not support. | Change the request.  This is normally a programming error. |
| `invalid_authorization_context` | The token is not valid for this use.  Also used for HTTP 401. | Call `reauthorise()`.  Tokens have been removed. |
| `revoked` | The person or OpenAI revoked access. | Call `reauthorise()`.  Tokens have been removed. |
| `reauthorisation_required` | The refresh token is expired, invalid or reused, or the identity changed. | Call `reauthorise()`.  Tokens have been removed. |
| `client_configuration` | OpenAI rejected the issued client ID. | Report the problem.  Credentials are kept so that the configuration can be diagnosed. |
| `identity_only` | ChatGPT-plan usage was not granted.  The error has the code `plan_usage_not_enabled` and a `settingsURL`. | Open `usageSettings()`, then `reauthorise()` with `{ consent=true }`. |

Of the categories, only `temporarily_unavailable` is retryable.  Streams are never retried by the client, so apply
a delay in the application rather than retrying in a tight loop.

Errors arrive at two points.  Credential problems, such as `identity_only` or `reauthorisation_required`, are
returned by `responses.create()` itself, because no request is sent.  Errors reported by OpenAI are returned by the
stream's `result()`.  Handle both in the same way:

```lua
function handleFailure(Err:table)
   if Err.category is 'usage_limited' then
      print('Your ChatGPT usage limit has been reached.')
   elseif Err.category is 'temporarily_unavailable' then
      print('ChatGPT is temporarily unavailable; please try again shortly.')
   elseif Err.category is 'identity_only' then
      accounts.usageSettings()
   elseif account.status() is chatgpt.status.reauthorisationRequired or
      account.status() is chatgpt.status.revoked then
      accounts.reauthorise(account.info().id)
   else
      print(f'Request failed: {Err.message}')
   end
end

stream, err = client.responses.create({ model=model_id, input=history.items() })
if err then
   handleFailure(err)
else
   while stream.state() is 'pending' or stream.state() is 'open' do processing.sleep(0.1) end
   response, err = stream.result()
   if err then handleFailure(err) end
end
```

The library also reports the following codes:

| Code | Meaning |
| :- | :- |
| `account_not_found` | No registration exists with the given ID. |
| `refresh_in_progress` | A refresh of the same account is already running, for example when a callback triggers a nested request.  Retryable. |
| `refresh_not_available` | The provider does not permit a refresh until `retryAt`. |
| `plan_usage_not_enabled` | The account has the `identity_only` status. |
| `token_expired` | The access token expired and could not be refreshed. |
| `identity_mismatch` | A sign-in or refresh returned a different person from the stored account. |
| `invalid_registration` | Sign-in did not return a valid issued client ID or identity. |

## Token Refresh

Before each request, an account's credential checks its access token.  If the token has reached its suggested
refresh time, it is refreshed first, and the new token set, including any rotated refresh token, replaces the old one
in a single save.  The refreshed identity must match the stored account.

Refreshes of an account are serialised within the process.  If the provider has set an earliest refresh time, no
refresh is attempted before then, and the suggested refresh time is never earlier than it.  A request that needs a
refresh before it is permitted fails with `refresh_not_available` and a `retryAt` time, without contacting OpenAI.

## Credential Storage

The default store, `chatgpt.protectedStore()`, saves the manager's state as JSON in a single file, by default
`user:config/ai_chatgpt_credentials.json`.  Each save replaces the file atomically with owner-only permissions, using
the Crypto module: mode `0600` on Linux, and a protected access control list on Windows.  The tokens themselves are
not encrypted, and no operating system credential vault is used, so the file's protection depends on the permissions
of the user account.

The state is validated before every save and after every load.  Files larger than 1 MiB, more than 64 registrations,
and records that fail validation are rejected with an exception.

The default store does not coordinate between processes.  If two processes use the same file, both may refresh the
same account, and because refresh tokens rotate, one of them will be left with a revoked token.  Run one account
manager per credential file, or supply a store that coordinates access.

### Custom Stores

The `storage` option accepts any table with these functions:

| Function | Description |
| :- | :- |
| `loadState()` | Returns the saved state table, or `nil` if there is none.  Raises an exception if the state cannot be read. |
| `saveState(State)` | Saves the state table, replacing the previous state atomically.  Raises an exception on failure. |

The functions `load` and `save` are accepted as alternative names.  A custom store holds the same tokens as the
default store, so it must provide equivalent confidentiality and atomic replacement.  Treat the state as opaque and
save it exactly as given.

## Security Notes

* The sign-in URL, tokens and credential file are secrets.  The library never prints or logs them, and does not
  include them in errors.  Avoid enabling HTTP or network debug logging while signed in.
* Account clients only send tokens to `https://api.openai.com/v1`, and requests never fall back to API-key billing.
* If a credential file may have been exposed, call `disconnect()` for each account to revoke its refresh token, and
  ask the person to review the application's access in their ChatGPT settings.  Disconnecting removes local tokens
  even when revocation cannot be confirmed.

## Limitations

The following are not supported on the ChatGPT-plan route:

* Non-streaming requests, stored responses and `previous_response_id`.
* Background responses and the Conversations API.
* Hosted tools other than `web_search`.
* Coordination of refreshes between processes that share a credential file.
* Encryption of stored tokens beyond file permissions.
