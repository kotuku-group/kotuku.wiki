# Tiri SMTP API

The `net/smtp` package sends email through an SMTP server with implicit TLS or STARTTLS, PLAIN/LOGIN/XOAUTH2 authentication, and MIME text, HTML and attachments.  Import it with `import 'net/smtp'`; the import exposes the `smtp` namespace and loads Network and Crypto.

```lua
import 'net/smtp'

client = smtp.smtpClient({ provider='gmail', username='sender@gmail.com', password='app-password' })
ok, text, details = client.sendSync({
   from='Sender <sender@gmail.com>', to='friend@example.com', subject='Hello', body='Kia ora'
})
if ok then
   print('Server accepted ' .. details.messageID)
else
   print(f'{details.code}: {text} (acceptance={details.acceptance})')
end
```

Server acceptance means that the SMTP server accepted responsibility for the message.  It does not establish inbox delivery.  The client opens a new session for each message and uses an all-or-nothing recipient policy: any rejected recipient stops the transaction before DATA, even if earlier recipients were accepted.

## Client configuration

`smtp.smtpClient(Config)` creates an idle reusable client.  Invalid configuration raises an exception.  Configuration is copied at construction; update a stored access token through `setOAuth2Token()`.

| Field | Meaning and default |
| --- | --- |
| `provider` | Optional preset: `gmail`, `outlook`, `yahoo` or `icloud`.  Presets require STARTTLS on port 587.  Explicit options override preset values. |
| `host` | SMTP host.  Required unless supplied by a preset. |
| `port` | Defaults to 465 with `ssl`, 587 with `starttls`, otherwise 25. |
| `ssl` | Set to `true` for implicit TLS.  Takes precedence over STARTTLS. |
| `starttls` | Set to `true` to require STARTTLS.  Missing support or failed negotiation ends the session. |
| `verifyCert` | Verify the server certificate; defaults to `true`. |
| `username`, `password` | Authentication account and password or app password.  A username and credentials are required to enter authentication. |
| `oauth2Token` | Non-empty access-token string; selects XOAUTH2 instead of password authentication.  At most 65536 bytes, without control characters. |
| `oauth2TokenProvider` | Synchronous function returning an access-token string once per session that enters XOAUTH2.  Takes precedence over the stored token and password. |
| `allowInsecureAuth` | Permit authentication without TLS; defaults to `false`. |
| `hostname` | Name sent with EHLO; defaults to `localhost`. |
| `timeout` | Whole-session timeout in seconds; defaults to 60. |

A provider is called after transport security and XOAUTH2 capability checks, immediately before AUTH.  Provider exceptions, empty or invalid tokens, and OAuth rejection end authentication without password fallback.  SMTP diagnostics redact credentials and do not expose provider exception text.

## Sending and lifecycle

`client.sendSync(Message, Timeout)` returns `(Success, Text, Details)`.  It processes framework messages while waiting; optional `Timeout` limits the synchronous wait in addition to the configured session timer.

`client.send(Message, Callback)` starts asynchronous sending.  On successful startup it returns `true`; final completion calls `Callback(Success, Text, Details)` exactly once.  Keep processing messages, for example with `processing.sleep()`, until completion.  Immediate preparation, busy-client or startup failures return `(false, Text, Details)` and also invoke the supplied callback exactly once.  Completion callback exceptions are contained.  A callback's details table and an immediate return table are separate copies.

```lua
client.send({ from='sender@example.com', to='friend@example.com', body='Hello' },
   function(Success, Text, Details)
      print(f'{Details.code}: {Text}')
   end)
while client.isBusy() do processing.sleep(0.1) end
```

`client.isBusy()` reports whether a session is active, including the brief QUIT cleanup period after acceptance.  `client.disconnect()` cancels an active session and releases it; repeated calls while idle have no effect.  Cancellation after acceptance preserves the accepted result.  QUIT errors, disconnects and timeouts also preserve acceptance.

`smtp.send(Config)` combines client configuration and message fields for one synchronous send, returning the same three values.  Invalid client configuration returns an `invalid_config` result.  Existing callers that use only `(Success, Text)` or two callback arguments remain compatible.

`client.setOAuth2Token(Token)` returns `true` when the stored token is replaced.  Busy clients and invalid tokens return `(false, Text)` and preserve the previous token.  Updates require an idle client; a configured provider still takes precedence.

## Structured results

Every completed operation supplies a fresh `Details` snapshot.  Session cleanup and later sends do not change previous results.  Treat snapshots as read-only application data.

| Field | Meaning |
| --- | --- |
| `code` | Stable library outcome identifier; see below. |
| `stage` | `preparation`, `connection`, `tls`, `authentication`, `envelope`, `data` or `acceptance`. |
| `smtpCode` | Numeric server reply code, when a reply caused the result. |
| `enhancedStatus` | Enhanced reply status, such as `5.1.1`, when present. |
| `recipient` | Mailbox involved in an RCPT failure. |
| `transportError` | Native framework/network error code, when available. |
| `acceptance` | `not_sent`, `rejected`, `accepted` or `unknown`. |
| `retryable` | Whether available evidence permits a retry; always false for accepted or uncertain submissions. |
| `messageID` | Prepared message identifier, when preparation succeeded. |

Outcome codes are `accepted`, `invalid_config`, `invalid_message`, `busy`, `startup_failed`, `connection_failed`, `transport_failed`, `tls_failed`, `auth_failed`, `oauth2_provider_failed`, `message_too_large`, `sender_rejected`, `recipient_rejected`, `data_rejected`, `timeout` and `cancelled`.  The human-readable `Text` preserves the server's full reply with credential redaction; applications should branch on the structured fields.

`not_sent` identifies a definite pre-submission failure.  `rejected` records an explicit SMTP rejection.  Temporary 4xx rejections can be retried; permanent 5xx rejections require a correction.  A timeout or transport failure before submission may also be retryable.  Cancellation, invalid input, missing TLS/authentication capability and provider errors do not request a retry.

`unknown` means DATA submission may have reached the server but its final acknowledgement was not received.  Retrying can create duplicate email.  Inspect application/server records using the Message-ID before deciding what to do; do not interpret an uncertain result as a confirmed rejection.  Retry scheduling, backoff, durable queues and duplicate handling belong to the application.  SMTP never automatically resends a message.

## Message preparation and fields

`smtp.prepare(Message)` validates and composes a message without connecting.  It returns `{ from, recipients, data, messageID }`, where `from` is the selected envelope sender, `recipients` includes To/Cc/Bcc mailboxes, and `data` is RFC MIME content with CRLF endings, before SMTP dot stuffing.  Invalid message input raises an exception.

| Field | Meaning |
| --- | --- |
| `from` | Required visible sender: a bare mailbox or `Display Name <mailbox>`. |
| `envelopeFrom` | Optional bare ASCII envelope sender, defaulting to the mailbox in `from`.  `''` explicitly selects `MAIL FROM:<>`. |
| `to`, `cc`, `bcc` | A mailbox string or an array/table of mailbox strings.  At least one recipient is required.  Bcc is included only in the envelope. |
| `replyTo` | Optional visible Reply-To address. |
| `subject` | Subject string; defaults to empty.  Unicode is encoded automatically. |
| `body` | Plain text string. |
| `html` | HTML string.  With non-empty `body`, creates a plain/HTML alternative. |
| `messageID` | Optional ASCII Message-ID in angle brackets, e.g. `<order-42@example.com>`. |
| `inReplyTo` | Optional single identifier in the same format. |
| `references` | Ordered array/table of identifiers, oldest first. |
| `headers` | Ordered array/table of `{ name=, value= } custom header records. |
| `attachments` | Ordered array/table of attachment records; see below. |

Ordered sequence tables use consecutive zero-based numeric keys.  Native arrays are recommended.  Identifiers use ASCII dot atoms around `@`, or a domain literal on the right, with angle brackets for message/thread identifiers and at most 900 bytes including brackets.  Whitespace, multiple identifiers and injected controls are rejected.

Absent `messageID` generates a random identifier using the visible From mailbox domain.  `envelopeFrom` affects only MAIL FROM and its optional SIZE parameter; it does not alter From, Reply-To or the generated identifier domain.  The client does not generate Return-Path.  Mailboxes must be ASCII; SMTPUTF8 is unsupported.

### Custom fields and reply threads

```lua
message = {
   from='sender@example.com', envelopeFrom='bounce@example.net', to='friend@example.com', body='A reply',
   messageID='<reply-42@example.com>', inReplyTo='<parent@example.com>',
   references=array<str> { '<root@example.com>', '<parent@example.com>' },
   headers=array<table> { { name='X-Tag', value='support' }, { name='X-Tag', value='order-42' } }
}
prepared = smtp.prepare(message)
print(prepared.messageID)
```

Custom names must be non-empty ASCII field names without a colon or spaces.  Values must be ASCII without CR, LF, null bytes or other prohibited controls; horizontal tabs are permitted.  Caller-supplied ASCII encoded words are accepted.  Unicode custom values require caller-selected encoding because the composer cannot infer the syntax of arbitrary structured fields.  Folding uses whitespace boundaries only; an indivisible value exceeding the 998-byte physical line limit is rejected.

The reserved names, compared without case sensitivity, are From, To, Cc, Bcc, Reply-To, Subject, Date, Message-ID, In-Reply-To, References, MIME-Version, Content-Type, Content-Transfer-Encoding, Content-Disposition, Return-Path and Received.  All other permitted custom names may repeat; their input order is preserved.  Dedicated references preserve identifier order and fold between identifiers.  A custom Bcc field cannot reveal hidden recipients because it is rejected.

## Attachments and inline resources

An attachment requires `content` (a binary string) or `path` (a readable file).  A supplied content string takes precedence.  Optional `name` defaults to the path's basename or `attachment`; `contentType` is inferred from common filename extensions or defaults to `application/octet-stream`.  Binary payloads are base64 encoded, and Unicode or long filenames use MIME parameter encoding/continuations.

`disposition` defaults to `attachment`.  Set it to `inline` for an HTML resource and supply a unique, non-empty `contentID` without angle brackets, for example `logo@example.com`.  Content-ID follows the identifier syntax above.  Inline resources require non-empty HTML; duplicate/malformed IDs, unsupported dispositions, and Content-ID on a regular attachment are rejected.

```lua
message = {
   from='sender@example.com', to='friend@example.com', body='See the logo in the HTML version.',
   html='<p><img src="cid:logo@example.com"></p>',
   attachments=array<table> {
      { path='logo.png', disposition='inline', contentID='logo@example.com' },
      { path='report.pdf' }
   }
}
```

The composer places HTML first in `multipart/related`, followed by inline resources.  A plain-text alternative wraps the related HTML in `multipart/alternative`.  Regular attachments remain outside that group in `multipart/mixed`.  Containers with no corresponding content are omitted:

```text
multipart/mixed
   multipart/alternative
      text/plain
      multipart/related
         text/html
         inline resources
   regular attachments
```

Attachments are composed in memory; streaming and connection pooling are not provided.

## OAuth refresh ownership

SMTP consumes access tokens; the application refreshes and persists them through [net/oauth2](./Tiri-OAuth-API.md).  Obtain an initial record through authorisation with the mail scope, then retain the complete record, including any rotated refresh token.  Refresh before starting SMTP, and serialise refreshes for an account.

```lua
import 'net/oauth2'
import 'net/smtp'
import 'json'

account = oauth2.client({ provider='google', clientID='registered-client-id', scope='https://mail.google.com/' })
record_path = 'mail-token.json'
token_record = json.decode(io.readAll(record_path))
if not account.validateToken(token_record) then
   current, text = account.refreshToken(token_record)
   if not current then raise ERR_Failed, text end
   io.writeAll(record_path, json.encode(current))
   token_record = current
end

client = smtp.smtpClient({ provider='gmail', username='sender@gmail.com',
   oauth2TokenProvider=function():str return token_record.access_token end })
ok, text, details = client.sendSync({ from='sender@gmail.com', to='friend@example.com', body='Hello' })
```

`validateToken()` checks local expiry, not server validity.  Refresh sufficiently early for the expected session duration.  A provider should retrieve a token already maintained by the application: blocking refresh work inside its synchronous function cannot be interrupted by the SMTP event-loop timeout.  After refreshing outside SMTP, an application may instead call `client.setOAuth2Token(current.access_token)` while idle.

The repository example `examples/io/smtp_oauth2.tiri` uses the same token-record and refresh APIs.  SMTP does not perform provider-specific refresh requests or save credentials.

## Command-line use and validation

`apps/send_email.tiri` exposes `envelope-from`, `message-id`, `in-reply-to` and repeatable `references` options alongside its existing message options.  Use `dry-run` to inspect composed MIME without sending.  Failures report the structured code/stage and identify uncertain acceptance explicitly.

The installed package is covered by `package_smtp` in CTest.  Tests use loopback servers only.  Independent STARTTLS, certificate rejection, credential-redaction and MIME parsing checks use Python 3's standard library and a public test certificate; Python 3 must be available on PATH when running the SSL-enabled suite.
