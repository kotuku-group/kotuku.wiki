The SMTP library provides an asynchronous SMTP client for sending email from Tiri.  It supports implicit TLS and
STARTTLS, `PLAIN`, `LOGIN` and `XOAUTH2` authentication, plain text and HTML messages, file attachments, inline
resources for HTML, and structured result details that indicate whether a failed message is safe to retry.  Presets
are provided for Gmail, Outlook, Yahoo and iCloud.

Load the library with:

```lua
import 'net/smtp'
```

The import exposes the `smtp` namespace.  The library depends on the Network and Crypto modules, which are loaded
automatically.

```lua
import 'net/smtp'

client = smtp.smtpClient({
   provider = 'gmail',
   username = 'user@gmail.com',
   password = 'app-password'
})

ok, text, details = client.sendSync({
   from    = 'Sender <user@gmail.com>',
   to      = 'friend@example.com',
   subject = 'Hello',
   body    = 'Plain text content'
})

if ok then
   print('Accepted as ' .. details.messageID)
else
   print(f'{details.code}: {text}')
end
```

Each call to `send()` or `sendSync()` opens a new SMTP session, delivers one message, and closes the session with
`QUIT` once the message has been accepted.  A client handles one session at a time.

## Index

<!-- toc -->

[Functions](#functions)

&nbsp;&nbsp;&nbsp;&nbsp;[smtp.smtpClient()](#smtpsmtpclient) | [smtp.send()](#smtpsend) | [smtp.prepare()](#smtpprepare) | [smtp.providers](#smtpproviders)

[Client Methods](#client-methods)

&nbsp;&nbsp;&nbsp;&nbsp;[Client.send()](#clientsend) | [Client.sendSync()](#clientsendsync) | [Client.disconnect()](#clientdisconnect) | [Client.setOAuth2Token()](#clientsetoauth2token) | [Client.isBusy()](#clientisbusy)

[Message Fields](#message-fields)

&nbsp;&nbsp;&nbsp;&nbsp;[Addresses](#addresses) | [Message Body](#message-body) | [Attachments](#attachments) | [Custom Headers](#custom-headers)

[Result Details](#result-details)

&nbsp;&nbsp;&nbsp;&nbsp;[Acceptance And Retrying](#acceptance-and-retrying)

[Security](#security)

&nbsp;&nbsp;&nbsp;&nbsp;[TLS](#tls) | [Authentication](#authentication)

[OAuth2](#oauth2) | [Operational Notes](#operational-notes)

<!-- /toc -->

## Functions

### smtp.smtpClient()

`Client = smtp.smtpClient(Config)`

Creates an SMTP client from a configuration table.  The function validates the configuration and returns a client
object; no network connection is made until a message is sent.  It raises `ERR_InvalidValue` if the host is missing,
the provider name is unknown, the port is out of range, the hostname or username contains a line break or null byte,
the OAuth2 token is invalid, or `oauth2TokenProvider` is not a function.

Valid options are:

| Option | Description | Default |
| :- | :- | :- |
| `provider` | Preset name from `smtp.providers`, such as `'gmail'`.  Explicit `host`, `port` and `starttls` values take precedence over the preset. | `nil` |
| `host` | SMTP server address.  Required unless a provider is set. | `nil` |
| `port` | SMTP server port, in the range `1..65535`. | `465` with `ssl`, `587` with `starttls`, otherwise `25` |
| `ssl` | Use implicit TLS from the moment of connection.  When combined with a provider, `ssl` replaces the preset's STARTTLS port and mode. | `false` |
| `starttls` | Require an upgrade to TLS with `STARTTLS`.  The session fails if the server does not offer it.  Ignored when `ssl` is set. | `false` |
| `username` | Account name for authentication.  Authentication is only attempted when a username is set. | `nil` |
| `password` | Password or app password, used for `AUTH PLAIN` or `AUTH LOGIN`. | `nil` |
| `oauth2Token` | OAuth2 access token.  Selects `AUTH XOAUTH2` in preference to the password. | `nil` |
| `oauth2TokenProvider` | Synchronous function that returns the current access token.  Called once per session and takes precedence over `oauth2Token`. | `nil` |
| `hostname` | Name sent with `EHLO` or `HELO`. | `'localhost'` |
| `verifyCert` | Verify the server's TLS certificate.  Set to `false` only for testing against servers with self-signed certificates. | `true` |
| `allowInsecureAuth` | Permit credentials to be sent over an unencrypted connection. | `false` |
| `timeout` | Limit in seconds for an entire session, including the connection. | `60` |

The client is configured from a copy of `Config`, so later changes to the table have no effect.

### smtp.send()

`Success, Message, Details = smtp.send(Config)`

Creates a temporary client and sends a single message synchronously.  `Config` combines the client options of
`smtp.smtpClient()` with the message fields described in [Message Fields](#message-fields).

```lua
ok, text, details = smtp.send({
   provider = 'outlook',
   username = 'user@outlook.com',
   password = 'password',
   from     = 'user@outlook.com',
   to       = { 'alice@example.com', 'bob@example.com' },
   subject  = 'Weekly report',
   body     = 'The report is attached.',
   attachments = { { path='documents:report.pdf' } }
})
```

Unlike `smtp.smtpClient()`, an invalid configuration does not raise an error.  It returns `false` with a `Details`
table whose `code` is `invalid_config`.

### smtp.prepare()

`Envelope = smtp.prepare(Message)`

Validates a message and builds its envelope and RFC 5322 content without sending it.  This is the function that the
client uses internally, and it is useful for inspecting generated output or for handing a message to another
transport.  It raises `ERR_InvalidValue` for malformed input and `ERR_File` if an attachment cannot be read.

The returned table contains:

| Field | Description |
| :- | :- |
| `from` | Envelope sender used for `MAIL FROM`.  An empty string represents the null reverse-path. |
| `recipients` | Array of bare recipient mailboxes from `to`, `cc` and `bcc`, in that order. |
| `data` | Complete message headers and body with CRLF line endings.  The content is not dot-stuffed. |
| `messageID` | The `Message-ID` value, including angle brackets. |

```lua
envelope = smtp.prepare({
   from    = 'Sender <sender@example.com>',
   to      = 'Recipient <recipient@example.com>',
   bcc     = 'archive@example.com',
   subject = 'Preview',
   body    = 'Hello'
})

print(envelope.data)              -- Headers and body; Bcc is not present
print(envelope.recipients.concat(', '))  -- recipient@example.com, archive@example.com
```

### smtp.providers

A table of provider presets used by the `provider` option.  All presets use STARTTLS on port `587`.

| Provider | Host | Notes |
| :- | :- | :- |
| `gmail` | `smtp.gmail.com` | Requires an app password or an OAuth2 token with the `https://mail.google.com/` scope. |
| `outlook` | `smtp-mail.outlook.com` | |
| `yahoo` | `smtp.mail.yahoo.com` | |
| `icloud` | `smtp.mail.me.com` | Requires an app-specific password. |

Presets are looked up when a client is created, so applications can add their own entries:

```lua
smtp.providers.fastmail = { host='smtp.fastmail.com', port=465, ssl=true }
client = smtp.smtpClient({ provider='fastmail', username='user@fastmail.com', password='app-password' })
```

## Client Methods

### Client.send()

`Started, Message, Details = Client.send(Message, Callback)`

Starts sending a message asynchronously and returns immediately.  `Callback` is called exactly once as
`Callback(Success, Message, Details)` when the session finishes, including when the send fails immediately.  The caller
must keep processing messages, for example with `processing.sleep()`, until the callback fires.

```lua
client.send({
   from    = 'user@gmail.com',
   to      = 'friend@example.com',
   subject = 'Status update',
   body    = 'All systems normal.'
}, function(Success:bool, Text:str, Details:table)
   if Success then
      print('Sent ' .. Details.messageID)
   else
      print(f'Failed at {Details.stage}: {Text}')
   end
end)

processing.sleep()
```

The return value is `true` when the session has started.  If the message is invalid, the client is busy, or the
connection fails immediately, `send()` returns `false` with the same `Message` and `Details` that are passed to the
callback.

Exceptions raised by the callback are caught and written to the log; they do not affect the client.

### Client.sendSync()

`Success, Message, Details = Client.sendSync(Message, [Timeout])`

Sends a message and waits for the result.  Messages continue to be processed while waiting, so other asynchronous work
in the program is not blocked.

The optional `Timeout` overrides the client's `timeout` option, in seconds.  If the program receives a termination
request while waiting, the session is cancelled and the result code is `cancelled`.

After the message is accepted, `sendSync()` waits up to two seconds for the server's reply to `QUIT` before closing the
connection.

### Client.disconnect()

`Client.disconnect()`

Aborts the active session.  A pending callback is called with `Success` set to `false` and a `code` of `cancelled`.
Calling `disconnect()` on an idle client has no effect.

### Client.setOAuth2Token()

`Success, Message = Client.setOAuth2Token(Token)`

Replaces the stored OAuth2 access token for subsequent sessions.  Returns `true` on success, or `false` and an error
message if the client is busy or the token is invalid.  A valid token is a non-empty string of at most 65536 bytes
without control characters.

If the client was created with `oauth2TokenProvider`, the provider continues to take precedence over the stored
token.

### Client.isBusy()

`Busy = Client.isBusy()`

Returns `true` while a session is active.  Calling `send()` on a busy client fails with the code `busy`.

## Message Fields

| Field | Description |
| :- | :- |
| `from` | Required.  Sender as `'user@example.com'` or `'Display Name <user@example.com>'`. |
| `to`, `cc`, `bcc` | A single address, or an array or table of addresses.  At least one recipient is required across all three fields.  Bcc addresses receive the message but are never written to the headers. |
| `replyTo` | Optional `Reply-To` address. |
| `subject` | Subject text.  Non-ASCII text is encoded automatically. |
| `body` | Plain text content. |
| `html` | HTML content.  If `body` is also set, the message is sent as `multipart/alternative`. |
| `attachments` | Array of attachment tables.  See [Attachments](#attachments). |
| `envelopeFrom` | Bare ASCII mailbox used for `MAIL FROM`, defaulting to the mailbox in `from`.  An empty string selects the null reverse-path `MAIL FROM:<>`, as used for bounce notifications. |
| `messageID` | Identifier in angle brackets, such as `'<1234@example.com>'`.  When `nil`, a random identifier is generated using the domain of the `from` address. |
| `inReplyTo` | Optional identifier of the message being replied to, in angle brackets. |
| `references` | Optional array of identifiers in angle brackets, written in order to the `References` header. |
| `headers` | Optional array of `{ name=, value= }` tables for custom header fields.  See [Custom Headers](#custom-headers). |

A single address string is treated as one address; it is not split on commas.  Use an array to send to several
recipients.

```lua
client.sendSync({
   from    = 'Support <support@example.com>',
   to      = array<str> { 'alice@example.com', '"Smith, Bob" <bob@example.com>' },
   cc      = 'team@example.com',
   bcc     = 'audit@example.com',
   replyTo = 'noreply@example.com',
   subject = 'Ticket #4521 resolved',
   body    = 'Your ticket has been resolved.',
   inReplyTo  = '<ticket-4521@example.com>',
   references = { '<ticket-4521@example.com>' }
})
```

### Addresses

Mailboxes must be ASCII.  Internationalised addresses (SMTPUTF8) are not supported.  Each mailbox is validated before
anything is sent: the local part must be a dot-atom or a quoted string of at most 64 bytes, the domain must be a valid
host name or an address literal such as `[192.0.2.1]`, and the complete address is limited to 254 bytes.  Invalid
addresses raise `ERR_InvalidValue` during preparation.

Display names may contain any text.  Names that contain special characters are quoted, and non-ASCII names are encoded
as RFC 2047 encoded-words.

### Message Body

Line endings in `body` and `html` are normalised to CRLF.  Text that is pure ASCII with lines shorter than 999 bytes is
sent as `7bit`; anything else is sent as UTF-8 with Base64 transfer encoding.

The MIME structure is chosen from the fields provided:

| Content | MIME Structure |
| :- | :- |
| `body` only | `text/plain` |
| `html` only | `text/html` |
| `body` and `html` | `multipart/alternative` |
| `html` with inline attachments | `multipart/related` containing the HTML and its resources |
| Any of the above with regular attachments | `multipart/mixed` containing the content followed by the attachments |

A message with neither `body` nor `html` is sent with an empty plain text body.

### Attachments

Each attachment table supports the following fields:

| Field | Description | Default |
| :- | :- | :- |
| `path` | Path of a file to attach. | `nil` |
| `content` | Attachment data as a string.  Takes precedence over `path`. | `nil` |
| `name` | File name presented to the recipient. | File name from `path`, otherwise `'attachment'` |
| `contentType` | MIME type of the attachment. | Derived from the file extension of `name` |
| `disposition` | `'attachment'` or `'inline'`. | `'attachment'` |
| `contentID` | Bare Content-ID such as `'logo@example.com'`.  Required for inline attachments and not permitted otherwise. | `nil` |

Either `path` or `content` must be provided.  Attachments are Base64 encoded, and non-ASCII or long file names are
encoded with RFC 2231 parameter continuations.  When `contentType` is not set and the extension is not recognised, the
type defaults to `application/octet-stream`.

Inline attachments embed resources such as images in an HTML message.  They require a non-empty `html` field and a
`contentID` that is unique within the message.  The HTML refers to the resource with a `cid:` URL:

```lua
client.sendSync({
   from    = 'news@example.com',
   to      = 'reader@example.com',
   subject = 'Monthly newsletter',
   html    = '<p><img src="cid:logo@example.com" alt="Logo"></p><p>Welcome to this month\'s edition.</p>',
   body    = 'Welcome to this month\'s edition.',
   attachments = {
      { path='images:logo.png', disposition='inline', contentID='logo@example.com' },
      { content=csv_data, name='figures.csv' }
   }
})
```

### Custom Headers

The `headers` field adds header fields to the message in the order given.  Names may repeat.

```lua
headers = {
   { name='List-Unsubscribe', value='<mailto:unsubscribe@example.com>' },
   { name='X-Priority', value='1' }
}
```

Names and values must be ASCII without line breaks or control characters.  Long values are folded at whitespace, and
each indivisible token must fit within the 998 byte line limit.  The following names are reserved because the library
generates them, and using one raises `ERR_InvalidValue`: `From`, `To`, `Cc`, `Bcc`, `Reply-To`, `Subject`, `Date`,
`Message-ID`, `In-Reply-To`, `References`, `MIME-Version`, `Content-Type`, `Content-Transfer-Encoding`,
`Content-Disposition`, `Return-Path` and `Received`.

## Result Details

`send()`, `sendSync()` and `smtp.send()` all report results as `Success, Message, Details`.  `Message` is a
human-readable description, including the server's reply where relevant.  `Details` is a table that is independent of
the client, so it can be retained or modified freely.

| Field | Description |
| :- | :- |
| `code` | Result code.  See the table below. |
| `stage` | Stage of the session at which the result was determined. |
| `acceptance` | Whether the server took responsibility for the message: `accepted`, `rejected`, `not_sent` or `unknown`. |
| `retryable` | `true` if the same message can be safely sent again later. |
| `messageID` | The message's `Message-ID`, when the message was prepared successfully. |
| `smtpCode` | Numeric SMTP reply code, when a server reply determined the result. |
| `enhancedStatus` | Enhanced status code such as `5.1.1`, when the server provided one. |
| `recipient` | The rejected recipient, for `recipient_rejected` results. |
| `transportError` | Kōtuku error code for socket and TLS failures, when available. |

Result codes:

| Code | Meaning |
| :- | :- |
| `accepted` | The server accepted the message. |
| `invalid_message` | The message failed validation, or an attachment could not be read. |
| `invalid_config` | The client configuration passed to `smtp.send()` is invalid. |
| `busy` | The client is already processing a session. |
| `startup_failed` | The session timer could not be created. |
| `connection_failed` | The connection could not be established, or was lost or rejected by the server. |
| `transport_failed` | A socket read or write failed during the session. |
| `tls_failed` | TLS negotiation failed, or the server does not support STARTTLS. |
| `auth_failed` | Authentication was rejected, credentials would be sent without encryption, or no supported mechanism is available. |
| `oauth2_provider_failed` | The `oauth2TokenProvider` function raised an error or returned an invalid token. |
| `sender_rejected` | The server rejected `MAIL FROM`. |
| `recipient_rejected` | The server rejected a recipient.  `recipient` identifies the address. |
| `data_rejected` | The server rejected the `DATA` command or the message content. |
| `message_too_large` | The message exceeds the size limit advertised by the server's `SIZE` extension. |
| `timeout` | The session did not complete within the timeout. |
| `cancelled` | The session was cancelled by `disconnect()` or by program termination. |

Stages, in session order, are `preparation`, `connection`, `tls`, `authentication`, `envelope`, `data` and
`acceptance`.

### Acceptance And Retrying

`acceptance` describes the delivery state of the message:

| Value | Meaning |
| :- | :- |
| `accepted` | The server accepted responsibility for the message.  This does not confirm delivery to the recipient's inbox. |
| `rejected` | The server returned a negative reply. |
| `not_sent` | The session ended before the message content was transmitted. |
| `unknown` | The connection failed after the message content was transmitted but before the server replied.  The server may have accepted the message. |

`retryable` is `true` for temporary `4xx` rejections, and for timeouts and connection or transport failures that
occur before the message content was transmitted.  It is always `false` when `acceptance` is `unknown`, because
resending could deliver a duplicate message.  Permanent `5xx` rejections, invalid messages and configuration errors are
not retryable.

The library does not retry automatically.  Retry scheduling is the responsibility of the application:

```lua
ok, text, details = client.sendSync(message)
if not ok then
   if details.retryable then
      queueForRetry(message)
   elseif details.acceptance is 'unknown' then
      print('Delivery state unknown for ' .. details.messageID .. '; check before resending.')
   else
      print(f'Permanent failure ({details.code}): {text}')
   end
end
```

## Security

### TLS

Use `ssl` for servers that expect TLS immediately, usually on port `465`, or `starttls` for servers that upgrade a
plain connection, usually on port `587`.  When `starttls` is set and the server does not offer `STARTTLS`, the session
fails rather than continuing without encryption.  Data received from the server before the TLS handshake begins is
treated as an error, which protects against STARTTLS command injection (CVE-2011-0411).

Server certificates are verified by default.  Setting `verifyCert` to `false` disables verification and should be
limited to testing.

### Authentication

Authentication is attempted when `username` is set together with a password, `oauth2Token` or
`oauth2TokenProvider`.  The mechanism is selected as follows:

1. `XOAUTH2` if an OAuth2 token or token provider is configured.  The session fails if the server does not offer
   `XOAUTH2`; the library does not fall back to the password.
2. `PLAIN` if the server offers it.
3. `LOGIN` if the server offers it.

Credentials are never sent over an unencrypted connection unless `allowInsecureAuth` is `true`.

Passwords and tokens are redacted from result messages and log output, including their Base64-encoded forms, even if
the server echoes them back in a reply.

## OAuth2

The SMTP library uses OAuth2 access tokens but does not obtain, refresh or store them.  Use the
[OAuth API](./Tiri-OAuth-API) to authorise the account and refresh tokens, and persist the token record in the
application.

For a token that is valid for the lifetime of the client, pass it as `oauth2Token` and replace it with
`setOAuth2Token()` when it is refreshed.  For long-running clients, `oauth2TokenProvider` returns the current token at
the start of each session:

```lua
import 'net/oauth2'
import 'net/smtp'

account = oauth2.client({ provider='google', clientID=client_id, scope='https://mail.google.com/' })

-- token_record was previously obtained through account.authorizeWeb() or a similar flow
if not account.validateToken(token_record) then
   token_record, text = account.refreshToken(token_record)
   if not token_record then raise ERR_Failed, text end
   -- Persist the new record here; the refresh token may have been rotated
end

client = smtp.smtpClient({
   provider = 'gmail',
   username = 'user@gmail.com',
   oauth2TokenProvider = function():str
      return token_record.access_token
   end
})
```

The token provider is called synchronously and must return a string.  Blocking work inside the provider, such as a
network refresh, cannot be interrupted by the session timeout, so it is best to refresh tokens before sending.  If the
provider raises an error or returns an invalid token, the session fails with `oauth2_provider_failed` and the
provider's error details are not exposed.

A complete example is available in `examples/io/smtp_oauth2.tiri`.

## Operational Notes

The `timeout` option covers the entire session, from connecting to the server's acceptance of the message.

The client sends `EHLO` and falls back to `HELO` for servers that do not support `EHLO`, provided that neither
STARTTLS nor authentication is required.  When the server advertises the `SIZE` extension, oversized messages are
rejected with `message_too_large` before any content is sent.

The message `Date` header is generated in UTC.

Large messages are written in chunks so that attachments do not exceed the socket's write queue limits.  Server replies
are limited to 64 KB.

The SMTP protocol exchange is written to the debug log with credentials redacted.  Run `origo` with `--log-api` to
view it.  Failure messages are also logged at this level.

For a runnable command-line wrapper around this library, see `apps/send_email.tiri`.
