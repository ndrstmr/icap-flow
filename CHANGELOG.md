# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- TLS to an IPv6 literal host: without a peer name in the `ClientTlsContext`, the certificate is checked against the address without brackets. Before, the brackets were part of the expected name, and a valid certificate was refused.

## [4.2.0]

### Added
- `Transport\BlockingTransport`: a transport that blocks the process while it waits for the network; `SynchronousStreamTransport` implements it.
- Optional `encapsulatedRequest` parameter on `IcapClient::__construct()` to send a fixed, header-only `HttpRequest` (`req-hdr`, RFC 3507 §4.9.1) with all `scanFile*()` requests of that client.
- `VerdictInterface` contract for pluggable, service-bound fail-closed verdicts (`CicapVerdict` implements it; `IcapClient::__construct()` and `IcapClient::forServer()` now accept `?VerdictInterface`). A verdict receives only `200`, `204` and `206`, and `100` on a partial preview; the client rejects every other status first.
- `VirusHeaderVerdict` (`docs/virus-header-verdict.md`): fail-closed verdict evaluating configured virus headers and optional policy-block headers across all occurrences, accepting only `204` after the whole file as clean.
- Optional `$blockReason` parameter and `getBlockReason()` on `DTO\ScanResult` for policy blocks without a virus name (`isInfected()` stays `true`, `getVirusName()` is `null`, server text is never logged).

### Changed
- The Composer package leaves out the tests, `docs/` and the development files; they stay in the repository.
- With a `BlockingTransport`, `scanFile*()` reads the file in the process (`BlockingFilesystemDriver` of amphp/file), without worker processes or `proc_open`. This includes `IcapClient::forServer()` and `SynchronousIcapClient::create()`. A filesystem call that hangs then holds the process past `operationTimeout`.

### Fixed
- A failed start of a file worker ends the affected scans with `IcapStorageException`, the cause in `previous`, and the next scan starts new workers. Before, the start error or an `Amp\Parallel\Context\StatusError` passed through.

## [4.1.0]

### Added
- PHP 8.3 support (`php: ^8.3`), until its end of life on 31 December 2027. Client code and runtime dependencies
  are unchanged; version 4.0.0 requires PHP 8.4.
- PHP 8.3 in the unit and reference-service integration CI matrices. Native syntax checks, symbol checks against
  an installation without development dependencies, and the quickstarts detect compatibility problems hidden by
  development polyfills.

## [4.0.0]

### Security
- **Behaviour change:** Custom preview strategies no longer receive error or unexpected statuses; decisions
  inconsistent with the response status now raise `IcapProtocolException` instead of ending or continuing the exchange.
- Virus headers and the other response headers the client evaluates
  (`Encapsulated`, `Preview`, `ISTag`, `Options-TTL`, `Max-Connections`) are
  now matched case-insensitively, for live and cached responses alike.
  Before, a server sending `x-virus-name` instead of `X-Virus-Name` got an
  infected file reported as clean, also in the preview flow. Conflicting
  repeats of a single-valued field in a server response are rejected with
  `IcapMalformedResponseException` (in a cached answer they are a miss, see
  M13); `IcapResponse::$headers` keeps the server's spelling. *(B01)*
- Request metadata is checked before the first byte goes out. `RequestFormatter`,
  and with it `request()`, rejects ICAP and encapsulated HTTP methods, URIs,
  request and status lines and header fields that would break the wire format
  (CR/LF and other control characters, non-token names, non-string values)
  with `InvalidArgumentException`; `IcapRequest` refuses header values that
  are neither a string nor an array instead of casting them. The scan helpers
  apply the same header check; before, a header name ending in LF and values
  with other control characters got through. `Host` and `Encapsulated` always
  come from the formatter and `Preview`/`Allow` from the preview flow: caller
  values for them are ignored in any spelling instead of replacing them or
  going out twice. `scanFile()`
  sends no preview and drops a caller `Preview` the same way; `Allow` and
  other extra headers pass (in the verified mode the helpers set `Allow: 204`,
  see M01). *(B04)*
- Service paths must be an absolute path with an optional query, and the
  configured host must be a host name or an IP address, in the ICAP and in the
  TCP URI. A missing leading slash, user info, a fragment or a `/` or `?` in
  the host can no longer move the URI authority, path or query. IPv6 server
  addresses are bracketed in ICAP and TCP URIs, so a host like `::1` now
  connects. *(N04)*
- `AmpConnectionPool` no longer identifies a TLS context by its object hash.
  Once a context was collected, its hash could belong to a later context that
  trusts other authorities, and that context was served the idle socket the
  first one had opened. Each context object now gets a token the pool never
  issues twice. *(B07)*
- A socket goes back to the connection pool only after the exchange was
  validated. `AsyncAmpTransport::request()` hands out the raw response before
  status or verdict are checked, so it now always closes its socket, with or
  without a pool. The strict preview flow releases after status and verdict
  are checked and closes on an exception, a `100 Continue` after `ieof`, an
  unexpected status and a `close` token in `Connection` (any spelling, also in
  `keep-alive, close`), including interim and preview responses. Reuse is
  therefore limited to `scanFileWithPreview()` on a session-capable transport.
  *(M06, first stage)*
- A preview size can no longer decide an allocation. An explicit
  `scanFileWithPreview()` size must lie between 0 and 1 MiB and is checked
  before the file or a socket is opened. A `Preview` value from a cached
  OPTIONS response is used only if it is a non-negative decimal, checked before
  any integer cast (an entry with another value is a miss, see M13), and a
  larger value is clamped to 1 MiB. Before, a cached
  `Preview: 67108864` made a one-byte file ask PHP for 64 MiB and killed the
  process, and a value too large for an integer was cast to something else.
  `Preview: 0` is valid now and goes out as a body section holding only
  `0\r\n\r\n`, never as `null-body`; before, an explicit 0 was refused and a
  cached 0 was replaced by 1024. *(B06)*
- A source that fails no longer ends a body. `ChunkedBodyEncoder` writes the
  terminator, and `ieof`, only after the end of the stream was observed: a
  failing read, an empty read before the end and a rewind that is needed but
  fails raise an `IcapStorageException`, where they used to end the loop and
  send the shortened body as complete. *(B08)*
- `scanFile()` and `scanFileWithPreview()` take the file size from the open
  handle instead of a second path lookup, refuse a handle without one instead
  of announcing `Content-Length: 0`, and send `ieof` only after the end of the
  file was observed at the length the handle reported. A file that grew or
  shrank behind that size now fails the scan before the final chunk, in the
  preview, in the rest of a preview flow and in the whole body of
  `scanFile()`, instead of ending as a complete body of another size with a
  clean result. `RequestFormatter` checks full bodies and complete previews;
  `ChunkedBodyEncoder` checks the preview continuation. A stream body whose
  message announces a single plain `Content-Length` has to deliver exactly
  that many bytes, so it holds for a
  stream passed to `request()` as well, and for a preview that ends in `ieof`;
  a preview that carries only the start of the body is exempt, since its
  `Content-Length` still describes the whole body, and a body without such a
  field is sent as before. A change that keeps the size is not detected: the
  application keeps the file unchanged and releases only that same object (see B09).
  *(M07, first stage)*
- `scanFile()` and `scanFileWithPreview()` close the file they opened when the
  operation ends (one that a hanging file call holds when that call returns,
  see B09), whatever the outcome and also while failed Futures and
  their trace arguments are still referenced, and a cancellation requested
  before the call opens no file. `scanFile()` now opens its file inside the
  returned Future, so an unreadable file fails the Future instead of throwing
  at the call, as `scanFileWithPreview()` already did. The handle is also
  closed when the size lookup on it throws. A stream the caller passes in a
  request body stays open. *(M08)*
- Writing a request is bounded now. `AmpTransportSession::write()` handed
  its chunks to `Socket::write()`, which takes no cancellation: against a
  server that stopped reading, the call stayed suspended for good, holding
  session, socket and upload source, and neither `streamTimeout` nor the
  caller's `Cancellation` ended it. Every `write()` call now has one window
  of `streamTimeout` seconds for all its chunks (the preview and the
  continuation of a strict preview flow each get their own), looks at the
  caller's cancellation before it pulls the first chunk and around every
  write, and ends a stalled write by closing the socket. Before the first
  chunk is pulled, whenever the producer hands one back (an empty one too)
  and before the call returns, the window is checked on a monotonic clock as
  well, so a slow producer, or one that blocks the event loop, can neither
  run on past the window nor finish the write after it. A call that was
  cancelled, or whose window was over, before it began pulls nothing from
  the producer and sends nothing. A write that ends in a
  cancellation, in the timeout or in any other failure closes the session
  for good, so a later `release()` cannot hand a half-sent request to the
  pool. *(B05)*
- The transport's own timeouts surface as `IcapTimeoutException`: the window
  for acquiring the socket (pool, connect, TLS handshake), for writing the
  request and for reading the response. A cancellation by the caller, also a
  `TimeoutCancellation` of theirs, stays an `Amp\CancelledException`. A
  connection cancelled beforehand does not reach the connector, and a socket
  it hands back after the caller gave up or the window passed is closed, not
  used. Before, both came out as `CancelledException`, so a caller who gave
  up could not be told from a server that was too slow, and the async
  transport never threw `IcapTimeoutException`; code that caught
  `CancelledException` to detect the transport's timeout has to catch
  `IcapTimeoutException` as well. A read that ends early closes the session
  too, and timers and cancellation subscriptions are removed explicitly on
  every way out, also while the exception of a failed Future and its trace
  arguments are still referenced. A connect that exceeds `socketTimeout`
  still raises `IcapConnectionException`. *(M10, first stage)*
- The synchronous transport no longer loses part of a request, waits for ever
  on a peer that stopped reading, or takes a timeout for the end of the
  response. `SynchronousStreamTransport` ignored what `fwrite()` returned, so
  a short write or a failed one left a hole in the request and the next chunk
  went out behind it. Each chunk is now sent completely, carrying on at the
  offset a short write reached; a write that returns `false` ends the call
  with `IcapConnectionException`. A blocking `send()` is bounded by the stream
  timeout on Linux only (on macOS it never returns while the peer does not
  read), so the request now goes out through a non-blocking socket that is
  waited for with `stream_select()`: a peer that takes nothing for a whole
  `streamTimeout` ends the call with `IcapTimeoutException` on every platform,
  and one that reads slowly is waited for. `streamTimeout` keeps its fraction
  of a second (it was cut to whole seconds, so 0.5 became 0), and a value of
  zero, below zero or not finite gives up at once instead of waiting for ever.
  A read that timed out is reported as `IcapTimeoutException`; before, a
  silent server ended as an `IcapMalformedResponseException` about a
  connection closed too early, which a real end of the stream with an
  incomplete frame still is. A failed read is an `IcapConnectionException`.
  The caller's cancellation is also looked at after connecting and between the
  parts of a short write and the waits for a full buffer; a wait that is
  already running is not interrupted, so use `AsyncAmpTransport` where that
  matters. *(M09)*
- OPTIONS cache keys follow PSR-6 and PSR-16 now. The client named an entry
  `host:port/service`, and the adapters put the caller's prefix in front of
  it and kept the ISTag and the list of tracked keys under `__icap_istag` and
  `__icap_keys`. `:` and `/` are reserved in both PSRs and a longer prefix or
  service passes the 64 characters a backend must accept, so a conforming
  backend may refuse such a key, and with it the OPTIONS lookup and the
  preview size lookup fail. A prefix and key that add up to the same text as
  another pair, or a caller key that is a meta name, also met in one backend
  entry. The client now names an entry by a hash of host, port, service and
  security profile (see M13), the same key in `options()` and in the preview
  size lookup, and `Psr6OptionsCache` and `Psr16OptionsCache` turn prefix and
  key into 64 hex digits, each part hashed with its length, whatever key a
  caller passes. The prefix keeps adapters apart; it is no longer put in front
  of the key. The new keys start a cold cache: entries stored under the old
  keys are neither read nor deleted, so clean a shared backend yourself if you
  want them gone. A custom `OptionsCacheInterface` receives that hash as its
  key. *(M12)*
- The OPTIONS cache checks what it holds. The PSR adapters built a response from whatever the backend returned (a
  status stored as a string was a `TypeError`), `Options-TTL` and `Preview` were cast to int, and nothing bounded an
  entry. An entry is now one versioned item with its key, start and end, valid for the `Options-TTL` of the server (a
  decimal, never cast) but at most an hour (`OptionsCacheInterface::MAX_TTL_SECONDS`) from the arrival of the answer;
  an answer without a usable `Options-TTL` is not kept, which is the client's decision and no statement of the server.
  The built-in caches check the entry's key and lifetime; a custom cache is responsible for both. Whatever the
  `OptionsCacheInterface`, an answer with a status other than 200, more than 64 KiB (fields and body) or
  100 field values, a field without a value, malformed fields, a `Preview` that is not one decimal, `Options-TTL` and
  `ISTag` fields that contradict each other, or an `Encapsulated` layout with a header section (`req-hdr`, `res-hdr`),
  is a miss; so is an answer that the limits of the reading client (`maxResponseSize`, `maxHeaderCount`,
  `maxHeaderLineLength`) would have refused from the server. The key holds the security profile of the client (plain,
  or its TLS settings), so that clients with other TLS settings do not share an entry. **Behaviour change:** a cached
  answer with another status, or a `Preview` that was no decimal, raised an exception; it is a miss now: `options()`
  asks the server, and the preview size falls back to 1024. *(M13)*
- **Behaviour change:** the ISTag no longer flushes the cache. It belongs to one service but invalidated the entries of
  all, and the list of keys behind it lost entries between processes. The PSR adapters store no ISTag item and no list
  of keys now, `InMemoryOptionsCache` no global tag; the consistency is the TTL's, so a changed service shows when its
  entry ends, and nothing invalidates earlier or across processes. A custom `OptionsCacheInterface` must not flush on
  a tag either. *(M14)*
- `InMemoryOptionsCache` holds at most 64 entries (`maxEntries`) and drops what has ended whenever it stores; before,
  an entry went only when its own key was asked for again. The PSR adapters bound the lifetime and size of an entry;
  the number of entries in a shared backend is the backend's to bound. *(M15)*
- The client's log no longer carries what callers and servers put into a
  request or a response. `request()` and `options()` logged the full `uri`
  (query included), the `host` and the message of the exception of a failed
  request, and the parsers' messages repeated the status line or header line
  they refused, so tokens, user ids and server text reached central logs. The
  three events and their messages stay (`info` started and completed,
  `warning` failed); their context is now `method` (`OPTIONS`, `REQMOD`,
  `RESPMOD`, `other` for any other method), `port`, `statusCode`, `infected`
  and, for a failure, `exception_class` (was `exception`), never the message,
  a trace or the exception itself, and only the class name of an anonymous
  class. `ResponseParser` and the header check the transports run say that a
  status line or header line was invalid instead of repeating it, with the same
  `IcapMalformedResponseException`. Other exception messages (a connect error,
  a file path) still reach the caller; the client just does not log them.
  *(M16)*
- `Config` checks its values where it is built, and everything that builds one
  goes through that check. Before, only `withLimits()` and an empty
  `withVirusFoundHeaders([])` checked anything: the constructor took a host
  with a path or a space, a port of 0 or 70000, a negative, `NAN` or infinite
  timeout, a limit of 0 and a virus header that is not a header name, and the
  error came with the first request. `withVirusFoundHeaders()` read index 0 of
  its argument before looking at it, so names with string keys gave an
  "Undefined array key" warning and a `TypeError`. The constructor now raises
  an `\InvalidArgumentException` that names the setting, also when it is
  reached through a wither or `IcapClient::forServer()`: the host must be a
  host name or an IP address by the rules of the ICAP and socket URIs (nothing
  is resolved), the port 1 to 65535, `socketTimeout` finite and above 0,
  `streamTimeout` finite and 0 or more, each limit 1 or more, and
  `virusFoundHeaders` a non-empty list of header names, kept in the order
  given. A `streamTimeout` of 0 stays valid; it gives up at once and never
  waits without limit. *(N01)*
- `options()` accepts a 200 and nothing else, for the response of the server
  and for one from the cache. A 204, 206, a 1xx other than 100, a 2xx other
  than 200, a 3xx or a 6xx came back as the capability description, and its
  `Options-TTL` and `ISTag` were cached. They now raise
  `IcapProtocolException` (`100` as before); 4xx stays `IcapClientException`
  and 5xx `IcapServerException`. A rejected response is not cached, and a
  cached entry with another status is a miss (see M13). Scans keep their own
  status rules. *(N02)*
- A response now ends where its own layout says, in the transports and in
  `ResponseParser` alike. The framing looked for `\r\n0\r\n\r\n` and took the
  first one for the end of the message: a chunk payload that contains it (any
  binary data may), or a whole forged ICAP response inside a payload, cut the
  response short, and the rest of the real one, forged part included, stayed
  on the socket and was read as the answer to the next request. `null-body=N`
  (N bytes of encapsulated headers follow) and `opt-body` were taken for "no
  body", and bytes read past the end of a message were thrown away. One
  decoder (`ResponseDecoder`) now frames and parses: the `Encapsulated` layout
  gives the length of the header section, the body is read as chunks (hex size,
  exactly that many bytes, CRLF, last chunk, trailer), and terminators or
  responses inside a chunk are data. Bytes read behind the end of a response
  are an `IcapMalformedResponseException` whether the response is kept or not,
  in `request()` and in a session, and the connection is closed instead of
  pooled: a connection carries one outstanding request at a time (RFC 3507
  §4.1), so they answer nothing. Bytes that arrive later are not waited for.
  `ResponseParser::parse()` refuses a string with bytes behind its response.
  A one-shot `request()` closes its socket after the response, as before. *(B02)*
- Responses that are not legal are refused, not read as clean. The old parser
  took `-1`, `ZZ`, `10000000000000000` and `ffffffffffffffff` as chunk sizes for
  an empty body, raised a `ValueError` for `8000000000000000`, skipped the two
  bytes behind a chunk without looking at them and accepted a missing last
  chunk. Now an `IcapMalformedResponseException`, without a partial result, a
  PHP warning or a `ValueError`, follows as soon as the bytes arrive for: a
  chunk size that is not hex digits or does not fit the size limit (checked
  digit by digit before any cast or multiplication, offsets of the
  `Encapsulated` header likewise), bad chunk extensions, a missing CRLF behind
  the data, an invalid trailer, an `Encapsulated` header with a negative,
  repeated, unknown or misordered entry or a layout that is not a response form
  of RFC 3507 §4.4.1 (`req-hdr` together with `res-hdr` is the form of a RESPMOD
  request), a header section that does not end where the layout says, a
  start line of the wrong kind, a bare CR or LF, and the end of the stream
  inside the response. A final response without `Encapsulated` (a 200 or 206,
  an OPTIONS answer too) is refused instead of read as a clean scan with a
  plain body; a 100, a 204 and a 4xx/5xx may still leave the header out. A 100
  and a 204 carry no message, so their layout, if given, is `null-body=0`: a
  204 with a `res-body` came back as a clean scan with the bytes of that body,
  and a 100 with one made the strict preview send the rest of the file. Header
  fields are checked as they arrive, before whitespace is trimmed or a fold is
  joined, in the head and in encapsulated header sections: the name must be a
  token and the value free of control characters (`: v`, `X Bad: v`,
  `X-Virus-\x01Name: EICAR` and `X-A: v\x01` were read as a clean scan). The
  limits for the number and length of header lines now also apply to
  encapsulated header sections, chunk lines and trailers. *(B03, F-4-3)*
- The framing no longer searches the whole buffer again for every fragment of
  a response. It kept no state, so a response that came in many small
  fragments cost about the square of its size (64-byte fragments: 3.6 ms for
  100 kB, 12 ms for 200 kB, 44 ms for 400 kB, 177 ms for 800 kB). The decoder
  keeps its place and looks at each byte a constant number of times, whatever
  the fragmentation: 3.4 µs per KiB at every size. *(M03)*
- `AmpConnectionPool` limits connections, not only idle sockets. `maxConnectionsPerHost`
  capped the idle sockets of a host when one came back, and every `acquire()`
  without an idle socket opened another connection: a limit of 1 let twelve
  through, so an upload spike could use up local file descriptors and the
  connections or licences of the scanner. Connections being set up, in use and
  idle now count against `maxConnectionsPerHost` (per host and port, whatever
  the TLS context, so contexts do not add up to more) and against the new
  `maxConnections` (the whole pool, default the same number). Room is reserved
  before the connector is asked, and a failed or cancelled connect, a socket
  its holder closes without giving it back, a socket that was collected and one
  whose peer hung up and which its holder read to the end (the pool closes it
  whole, as amphp tells it only about the reading end) give it back once. A
  full pool fails with `IcapConnectionException`, so a pool with the default
  of 8 now refuses the ninth concurrent scan. An optional queue (`maxWaiters`,
  `waitTimeout`) lets calls wait first come, first served, each for a finite
  time (`IcapTimeoutException`) that ends at its deadline on the monotonic
  clock, also when something held up the event loop and the timer has not run:
  such a call is served nothing, and what it was granted just before goes
  back. The caller's cancellation ends a wait as `CancelledException`, a call
  cancelled beforehand asks neither the idle sockets nor the connector, and a
  connection a connector hands over after the caller gave up or the pool was
  closed is closed. Only an idle socket gives way for a new connection, the
  oldest first, never one in use. Without a pool the application still limits
  its own concurrency. *(M04)*
- Idle sockets of the pool age out completely and are looked at before they
  are handed out again. Only the entries an `acquire()` popped were checked: a
  young socket on top hid old ones below it, other hosts and TLS contexts were
  never visited, emptied buckets stayed, and the clock was the wall clock.
  Now every acquire, and an unreferenced timer that runs only while something
  is idle and goes with `close()` and with the pool, close what has been idle
  longer than `maxIdleSeconds` in every bucket, on a monotonic clock, and
  drop empty buckets. Before the pool hands out an idle
  socket it reads it once, with a cancellation that is already requested, so
  nothing keeps watching the socket afterwards: a socket whose server closed
  its end, or that received bytes after the response (the next scan used to
  take them for its own answer), is closed and the call connects anew. That
  is no liveness guarantee: a request on a socket that died a moment later
  fails as before, and neither the pool nor the transports repeat it. *(M05)*
- The pool takes back only what it lent out. A socket given back twice while
  it is idle is pooled once (a second release after it was handed out again
  cannot be told from its new holder's; a session guards against that), one
  it never issued is closed, and one given back for another host, port or TLS
  context than it was lent for is closed instead of landing in that bucket.
  After `close()` idle sockets are closed, waiting calls fail
  with `IcapConnectionException`, a connect still in the making is closed
  when it ends, and sockets in use stay with their holders and are closed
  when they come back. `tuneFromOptions()` reads `Max-Connections` as a
  positive decimal number of at most nine digits (anything else is an
  `IcapMalformedResponseException`; `(int)` had read `2.5` and `2abc` as 2 and
  `1e3` as 1000) and takes an optional `Config` to apply it to that
  endpoint; without it the number lowers every endpoint of the pool. A cap
  that falls below what is in use stops new connections, lets running scans
  finish and closes what comes back beyond it, and idle sockets above it at
  once; a cap that rises again serves the calls that wait. The pool keeps the
  number of at most 256 endpoints and refuses a further one with an
  `IcapConnectionException` instead of forgetting it; `close()` empties them.
  *(M06, second stage)*
- One operation has one end. `Config::$operationTimeout` (60 seconds by
  default, finite and above 0; also `Config::withTimeouts()` and the
  `operationTimeout` of `RetryingIcapClient`) is a point on the monotonic clock
  that is fixed when a public method is called. It covers the cache, the wait
  for the pool, connecting, TLS, the upload, the preview, the continuation and
  the answers, and in the decorator every attempt and pause. Before, each phase
  had a full timeout of its own and every retry began again, so a scan could
  take as long as the phases added up to. The end travels as the cancellation of
  the call: a nested call, the `request()` a scan helper makes and a wrapped
  client can end earlier, never later; separate and parallel calls have budgets
  of their own. The end is looked at, not only waited for: a producer, a cache
  or a transport that holds the event loop cannot turn a late result into a
  success (an OPTIONS answer from the cache included), and an exchange that
  was over time is not returned to the pool. The end of the
  operation is an `IcapTimeoutException`; the caller's cancellation, also a
  `TimeoutCancellation`, stays a `CancelledException` and wins. An expired call
  closes its socket and its file handle (one that a hanging file call holds
  when that call returns, see B09) and leaves no write behind. The
  synchronous transport bounds every native wait by the time that is left. A
  producer that does not return cannot be interrupted from outside, and an
  inner client that ignores its cancellation is waited for; the end is looked
  at when control comes back. A cache write started before the deadline cannot
  be undone if it finishes after it. **Behaviour change:** the operation has an
  `operationTimeout` budget, including uploads that used to run as long as the
  peer kept reading: raise it for larger files or slower scanners.
  *(M10, second stage)*
- The phases of a connection and of an answer have limits of their own.
  `tlsHandshakeTimeout` bounds the TLS handshake, which `Socket\connectTls()`
  bounded by nothing but the whole connection setup (the setup waits for it
  where it is longer than `streamTimeout`). `responseStartTimeout` is the time
  the server has to begin its answer once the request is sent (the time a scan
  needs); from the first byte on, the answer has `streamTimeout` to arrive in
  full, a maximum that no byte starts again. Before, one window covered the scan
  and the transfer alike, and the synchronous transport restarted its read
  timeout with every byte, so an answer dripped a byte at a time had no end. A
  read that returns after its limit has passed, or after the caller has
  cancelled, is a timeout or a cancellation, never a late result or a framing
  error. Both new settings default to `streamTimeout`. A connect that exceeds
  `socketTimeout` still raises `IcapConnectionException`. *(M10, second stage)*
- A retry repeats only what is safe to repeat, waits as long as the caller
  allows and treats a preview like every other answer. **Behaviour change:**
  `RetryingIcapClient` repeats `options()` after an ICAP 5xx and nothing else:
  a 5xx or a failed write does not prove that the server did not process the
  bytes of an upload, so `request()`, `scanFile()` and `scanFileWithPreview()`
  get one attempt (`maxAttempts` counts the first attempt as before; code that
  relied on the decorator for scans repeats them itself, where it knows that
  scanning the file again is safe). The pause before the next
  attempt is a random share, from nothing up to all of it, of the capped
  exponential delay (`random` is a seam for tests); it ends with the caller's
  cancellation and the end of the operation, and even a pause of 0 hands the
  event loop over. The delays are computed without overflow, and `NAN` and
  `INF` are refused as parameters. A 4xx or 5xx answer to a preview is an
  `IcapClientException` or `IcapServerException`, before any custom preview
  strategy is called.
  Previously a preview error was an `IcapProtocolException` in the built-in strategy.
  *(N03)*
- **Verified mode for c-icap + ClamAV** (`verdict: new CicapVerdict('/avscan')` on `IcapClient`, also `forServer()`;
  [`docs/cicap-clamav.md`](docs/cicap-clamav.md)). The default rules reported an infected file of this service as clean
  and took the `204` or unchanged message it sends for a file it did not scan for a clean scan. The mode is made for
  one service (another is an `InvalidArgumentException`), reads the infection headers by value and count, and calls a
  file clean only after a `204` to a message that was sent whole. Any other answer without a scan is an
  `IcapProtocolException`, including a `204` to a preview, a `100` with infection headers, and ClamAV's limit and
  encrypted-file reports. New: `IcapResponse::$encapsulatedStatus`, `IcapRequest::isPartialPreview()`. The reference
  service in `docker-compose.yml` is pinned by digest. *(M01)*

### Added
- `scanFileDiscardingBody()` and `scanFileWithPreviewDiscardingBody()` (interface `DiscardingIcapClient`, implemented by
  `IcapClient`, `SynchronousIcapClient` and `RetryingIcapClient`) receive the response without keeping its body: it is
  read as it arrives, checked to its last byte and dropped. A server that echoes a large file back (no `Allow: 204`,
  RFC 3507 §4.6) is no longer refused at the 10 MiB limit, and the memory does not grow with the size. The call takes
  an explicit budget for the bytes of one response; the result has an empty body and `IcapResponse::$discardedBodyBytes`.
  The existing methods keep their body and their limit. A transport has to implement `DiscardingTransport` and its
  sessions `DiscardingTransportSession` (the built-in ones do); a client with another transport or parser, and for the
  preview variant one with a preview strategy of its own, throws `LogicException`. Bytes that came in behind a response
  are an `IcapMalformedResponseException` ([`docs/file-sources.md`](docs/file-sources.md)). *(M02)*

### Changed
- **Behaviour change:** `scanFile()` and `scanFileWithPreview()` read the file through `amphp/file` (new requirement,
  `^4.0`) in worker processes (`amphp/parallel`, at most 8 and one for path lookups, `proc_open` needed) and no longer
  hold the event loop. The driver set with `Amp\File\filesystem()` is not used. *(B09)*
- A file call that hangs in the operating system ends the operation at its deadline; the handle is closed when the
  call returns. At most 64 file calls are pending, and a call keeps its place until it has returned. *(B09)*
- **Behaviour change:** the file is opened once, and its size is that of the open file, not of a lookup of the path.
  The path names a regular file of the local file system (a device, FIFO or directory is refused with
  `IcapStorageException`; no stream-wrapper URL; a relative path is taken from the working directory of the call), and
  the application keeps the file and path stable during the scan and releases only the same unchanged object
  ([`docs/file-sources.md`](docs/file-sources.md)). *(B09, M07 second stage)*
- **Behaviour change:** a custom `RequestFormatterInterface` receives the file of the scan helpers as a `LocalFile` body
  and passes it to `ChunkedBodyEncoder`; a scan whose request did not read the file to its end fails with
  `IcapStorageException`. *(B09)*
- `composer.json` sets floors for the packages `amphp/file` pulls in, the lowest versions that run without deprecation
  notices on PHP 8.4 and 8.5: `amphp/cache` 2.0.1, `amphp/process` 2.0.3, `amphp/parallel` 2.3.3. *(B09)*
- **Behaviour change:** a failed TLS handshake and a socket that breaks during the request or the answer are an
  `IcapConnectionException` (the Amp exception is `previous`), like a failed connect; they used to reach the caller
  as Amp exceptions. *(M11)*
- **Behaviour change:** `options()` with a cached answer and `scanFileWithPreview()` with a cached preview size fail
  the returned Future instead of throwing at the call. *(M11)*
- New `IcapStorageException` (extends `RuntimeException`) for an unreadable file or stream, replacing the plain
  `\RuntimeException`, and for a failing OPTIONS cache backend (PSR-6/PSR-16 adapters). *(M11)*
- `composer.json` declares the runtime packages the library uses itself.
  `amphp/amp` (`async`, `Future`, `Cancellation`) and `amphp/byte-stream`
  (`ClosedException`) were only there through `amphp/socket`. The minimum
  versions are the first that run without deprecation notices on PHP 8.4 and
  8.5, measured with the lowest installable runtime packages: `amphp/amp`
  3.1.1, `revolt/event-loop` 1.0.8 and `amphp/socket` 2.3.1 (3.0.0, 1.0.0 and
  2.3.0 gave notices), and `amphp/dns` 2.1.2, a floor for what `amphp/socket`
  pulls in, whose own constraint still allows 2.0.x. `amphp/byte-stream` 2.0.0
  is clean. `composer.lock` keeps every package and version; only its hash
  changes. *(N07)*
- The documentation no longer promises subclass access to
  `IcapClient::executeRaw()`: the class has been `final` since 2.0.0, so
  `protected` leaves the method without access from outside. The 3.0.0 notes,
  the README, the migration guide and the docblock say so, and the example
  in `AmpConnectionPool::tuneFromOptions()` uses the `IcapResponse` that
  `options()` returns. *(N06)*
- CI: the integration against the reference service (c-icap + ClamAV) also runs on pull requests, on PHP 8.4 and 8.5,
  once its EICAR healthcheck passes. Skipped, incomplete and risky tests and an empty suite fail the unit and
  integration jobs (Pest 3 exits with 0 for them; `.github/phpunit-verdict.sh` checks the verdict of PHPUnit, and a
  missing event log is a failure). The `CI gate` job fails when a check of the event failed or did not run, and
  `workflow_dispatch` runs every check on a release candidate. Actions are pinned to commit SHAs, the token only
  reads outside the coverage deploy, and every job has a time limit. *(N08, M17)*
- **Behaviour change:** a preview is always continued on the connection it began on (RFC 3507 §4.5).
  `SynchronousStreamTransport` is now a `SessionAwareTransport`, so `scanFileWithPreview()` and its discarding variant
  send the rest of the file after `100 Continue` on the same connection, as the async transport does, instead of
  sending the whole file again in a second request on a new one. The two-request fallback is removed: with a transport
  that does not implement `SessionAwareTransport` both methods throw `LogicException` at the call, before a file is
  opened or a connection is made; scans without a preview and `request()` still work with it. A session that takes less
  than the whole rest of the file fails the scan with `IcapStorageException`. Each write of a session has one window of
  `streamTimeout` on both transports (`TransportSession::write()`), so with `SynchronousStreamTransport` the rest of a
  previewed file now has to go out within it, as with the async transport; before, the second request only limited the
  time the peer went without taking a byte. `request()`, `options()` and `scanFile()` of the synchronous transport keep
  that limit.

## [3.0.0] - 2026-05-01

`v3.0.0` is a deliberately small breaking release. It carries no new features
and no architectural rework — it is a cleanup pass that closes three known-stale
corners of the v2 API so the surface can be frozen for the upcoming Symfony
bundle (`ndrstmr/icap-flow-bundle`). Migration: see
[`docs/migration-v2-to-v3.md`](docs/migration-v2-to-v3.md). For most call sites
the upgrade is a no-op other than bumping the constraint to `^3.0`.

### Removed
- **BREAKING (v3.0.0):** `Ndrstmr\Icap\Exception\IcapResponseException` is gone.
  The class was `@deprecated since 2.0` (with `#[\Deprecated]` since v2.2) and
  served only as a catch-all bucket for status codes outside the recognised
  taxonomy. Both throw sites (`IcapClient::interpretResponse()`'s fail-secure
  backstop, `DefaultPreviewStrategy::handlePreviewResponse()`'s `default`
  branch) now throw `IcapProtocolException` instead — semantically more honest:
  a status that is neither a clean-scan signal (204/200/206) nor a recognised
  failure (100/4xx/5xx) is a protocol violation. Callers using
  `catch (IcapExceptionInterface $e)` are unaffected. Callers catching
  `IcapResponseException` directly should switch to `IcapProtocolException` or
  `IcapExceptionInterface`. *(v3-F — Quelle: Claude, Codex)*

### Changed
- **BREAKING (v3.0.0):** `IcapClient::executeRaw()` is now `protected`. It was
  never part of `IcapClientInterface` and exists solely to support the internal
  preview flow, where `100 Continue` is a legitimate intermediate response.
  Exposing it as part of the public surface let callers bypass the fail-secure
  status-code interpretation in `interpretResponse()`. External callers must use
  `request()`, `scanFile()`, `scanFileWithPreview()` or `options()` instead.
  `IcapClient` is `final`, so no subclass has access either.
  *(v3-V — Quelle: Claude, Codex)*
- **BREAKING (v3.0.0):** `IcapClient::options()` and
  `SynchronousIcapClient::options()` now return `Future<IcapResponse>` /
  `IcapResponse` instead of `Future<ScanResult>` / `ScanResult`. OPTIONS is a
  capability-discovery method (RFC 3507 §4.10), so a virus-verdict wrapper was
  always semantically wrong — callers want the raw headers (`Preview`,
  `Options-TTL`, `Methods`, `Allow`, `Service`, `ISTag`, `Max-Connections`).
  Fail-secure semantics are preserved: 4xx still throws `IcapClientException`,
  5xx throws `IcapServerException`, `100 Continue` throws
  `IcapProtocolException`. The pre-existing `assertSuccessfulStatus()` helper
  (extracted from `interpretResponse()`) is the single source of truth for the
  failure branches. Migration: replace `$result->isInfected()` /
  `$result->getOriginalResponse()->headers` with `$result->headers` directly.
  *(v3-W — Quelle: Claude, Codex)*

## [2.2.0] - 2026-04-30

### Added
- **PSR-6 and PSR-16 OPTIONS-cache adapters** (v2.2-X): `Psr6OptionsCache` and
  `Psr16OptionsCache` delegate to any PSR-6 `CacheItemPoolInterface` or PSR-16
  `CacheInterface` implementation (Redis, APCu, Memcached, …). Both support key
  prefixing, ISTag-based flush-on-change, and TTL pass-through. The PSR interfaces
  are listed as `suggest` in composer.json — no hard dependency added.
- **OPTIONS-cache ISTag invalidation** (v2.2-T): `OptionsCacheInterface::set()`
  accepts an optional `?string $istag` parameter. `InMemoryOptionsCache` tracks
  the last known ISTag and flushes all cached entries when it changes (RFC 3507
  §4.10.2 — ISTag reflects server config/signature updates). `IcapClient::options()`
  now extracts the `ISTag` header from the response and passes it to the cache.
- **Injectable clock for InMemoryOptionsCache** (v2.2-U): the constructor accepts
  an optional `(Closure(): int)|null $clock` parameter, replacing the internal
  `advanceClockForTesting()` test seam with a clean dependency-injection approach.
  Tests use a controlled clock closure; production code defaults to `time()`.
- **Pool idle-eviction** (v2.2-Q): `AmpConnectionPool` now records when each
  socket became idle and evicts entries older than `maxIdleSeconds` (default
  30 s) on the next `acquire()`. Prevents stale socket accumulation in
  long-running PHP workers (Swoole, RoadRunner, ReactPHP). The constructor
  accepts optional `maxIdleSeconds` and `clock` parameters for tuning and
  deterministic testing.
- **OPTIONS-driven preview size auto-detection** (v2.2-K): `scanFileWithPreview()`
  now accepts `?int $previewSize = null`. When null, the client queries the
  OPTIONS cache for the server's advertised `Preview` header (RFC 3507 §4.10.2)
  and uses that value. Falls back to 1024 when no cache entry exists or the
  response carries no `Preview` header. Explicit values still take precedence.
  (Issue #58)
- **OPTIONS Max-Connections pool tuning** (v2.2-L): `AmpConnectionPool` accepts
  an optional `serverMaxConnections` constructor parameter. When set, the
  effective idle cap becomes `min(localCap, serverMaxConnections)` per
  RFC 3507 §4.10.2. (Issue #59)
- `NullConnectionPool` (v2.2-E2): implements `ConnectionPoolInterface` with
  no keep-alive — every `acquire()` opens a fresh connection, every `release()`
  closes it. Useful for testing and explicit no-pool configurations.
  (Issue #57)

### Deprecated
- **`IcapResponseException`** (v2.2-F): constructor now carries a PHP 8.4
  `#[\Deprecated]` attribute with `since: '2.0'`. Instantiation triggers
  `E_USER_DEPRECATED`. Use `IcapProtocolException`, `IcapClientException`
  (4xx), or `IcapServerException` (5xx) instead. Will be removed in v3.0.0.

### Fixed
- **Per-IO timeout for session-aware transports** (v2.2-P):
  `AmpTransportSession` now creates a fresh `TimeoutCancellation` for each
  `readResponse()` call instead of sharing a single session-lifetime timer.
  For multi-round-trip flows (strict RFC 3507 §4.5 preview-continue), the
  old timer accumulated across all IO phases — a server that legitimately
  takes close to `streamTimeout` for a scan after `100 Continue` would
  trigger a spurious `CancelledException`. Each IO phase now gets the full
  `streamTimeout` window independently.

### Changed
- **Strict header-name validation** (v2.2-S): `IcapClient::validateIcapHeaders()`
  now rejects any character outside the RFC 7230 §3.2.6 `tchar` set.
  The previous blacklist regex only blocked control characters and the
  colon; separator tokens like parentheses, brackets, slash, at-sign,
  etc. slipped through. The new whitelist regex accepts only
  `ALPHA / DIGIT / "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" /
  "-" / "." / "^" / "_" / "`" / "|" / "~"`. (Issue #62)
- **obs-fold support in ResponseFrameReader** (v2.2-R):
  `findEncapsulatedHeader()` now unfolds RFC 7230 §3.2.4 obsolete line
  folding (continuation lines starting with SP or HTAB) before parsing
  the `Encapsulated` header value. Servers that fold long header values
  across multiple lines (e.g. c-icap) previously caused the framer to
  miss the body offset, truncating the response at the head separator.
  (Issue #63)
- **Integration CI hardened** (v2.2-N): removed `continue-on-error: true` from
  the integration job. Integration tests now run on push-to-main and a nightly
  schedule (03:15 UTC) instead of on every PR, avoiding flaky ClamAV image
  bootstrapping on shared runners. Failures are now hard failures. (Issue #61)

## [2.1.2] - 2026-04-28

### Fixed
- **Streaming preview continuation (OOM fix)**: `IcapClient::scanFileWithPreviewStrict()`
  now uses `ChunkedBodyEncoder::encodeRemainderFromStream()` instead of
  `stream_get_contents()` to send the post-preview body. The remainder is
  streamed in 8 KiB chunks from the current file position, eliminating the
  risk of out-of-memory errors on large files. Finding F, Claude + Codex ×2.
  (Issue #56)
- **3 risky unit tests**: added explicit assertions to Mockery-only tests
  (`LoggerIntegrationTest`, `OptionsCacheTest`, `RetryingIcapClientTest`) so
  they pass under `failOnRisky=true`.
- **SynchronousStreamTransportTest warning**: suppressed the expected
  `E_WARNING` from `stream_socket_client()` so the test passes under
  `failOnWarning=true`.

### Added
- `ChunkedBodyEncoder::encodeRemainderFromStream(resource $stream): iterable<string>`
  — reads from the current stream position in `CHUNK_SIZE` blocks without
  rewinding, emitting proper HTTP/1.1 chunked-transfer frames.
- `tests/Wire/ChunkedBodyEncoderTest.php` — 4 unit tests covering position
  preservation, chunked framing, empty remainder, and multi-chunk encoding.
- `tests/PreviewContinueStrictTest.php` — new end-to-end test verifying
  128 KiB streaming continuation with chunk-level payload verification.

### Changed
- **`phpunit.xml.dist`**: `failOnRisky` and `failOnWarning` set to `true`.
- **`composer.json`**: PHPStan script now passes `--memory-limit=1G` for
  CI stability on constrained runners.

## [2.1.1] - 2026-04-28

### Security
- **TLS pool-key isolation** (`AmpConnectionPool::key()`): the pool key now
  includes `spl_object_hash()` of the `ClientTlsContext` so that two configs
  pointing at the same `host:port` but carrying different TLS identities
  (certs, peer name, CA bundle) never share idle sockets. Pre-2.1.1 builds
  are vulnerable to cross-tenant socket reuse in multi-tenant deployments.
  Finding A, 4/4 reviewers. (Issue #53)

### Fixed
- **`DefaultPreviewStrategy` 200/206 verdict**: RFC 3507 §4.3.3 / §6 allows
  servers to respond `200 OK` or `206 Partial Content` with a virus-name
  header during a preview exchange if malware is detected in the first chunk.
  The strategy now maps these responses to `ABORT_INFECTED` (when a
  configured virus header is present) or `ABORT_CLEAN` (otherwise), making
  the `ABORT_INFECTED` code path in `IcapClient` reachable for the first time.
  The constructor accepts an optional `list<string> $virusFoundHeaders`
  parameter (default `['X-Virus-Name']`); `IcapClient` forwards
  `Config::getVirusFoundHeaders()` automatically. Finding B, Claude + Codex ×2.
  (Issue #54)

### Changed
- **`SECURITY.md`** "What this library does NOT guarantee" section updated to
  reflect the features that have been present since v2.0/v2.1 (`RetryingIcapClient`,
  `InMemoryOptionsCache`, `AmpConnectionPool`). Finding C, Claude + Jules.
  (Issue #55)
- **`ConnectionPoolInterface`** phpdoc: removed broken `{@see NullConnectionPool}`
  reference; replaced with a forward note for the v2.2 implementation.
  Finding E, Codex. (Issue #57)
- **Cookbook `02-custom-preview-strategy.php`**: corrected the McAfee example
  strategy to inspect `X-Virus-ID` on 200/206 responses instead of mapping
  200 unconditionally to `ABORT_CLEAN` (security anti-pattern). Added caveat
  comment. Finding H, Claude.
- **Cookbook `03-options-request.php`**: removed stale "next milestone after
  v2.0.0" claim; `InMemoryOptionsCache` has been available since v2.0.
  Finding G, Claude. (Issue #57)

## [2.1.0] - 2026-04-25

### Added — keep-alive transport
- **Connection pooling** in `AsyncAmpTransport`. New
  `Ndrstmr\Icap\Transport\ConnectionPoolInterface` with default
  `AmpConnectionPool` (LIFO stack per `host:port[:tls]` key,
  configurable cap, drops closed sockets on acquire and on release).
  Transport accepts an optional pool argument and reuses sockets
  across requests; without a pool the v2.0 single-shot behaviour is
  preserved unchanged. Closed (rather than released) on framing
  errors or `Connection: close` from the server.
- **`SessionAwareTransport`** capability surface plus
  `TransportSession` and the `AmpTransportSession` implementation —
  open one socket, run several write/read round-trips before
  release/close. Used by the new strict preview-continue path.
- **Strict RFC 3507 §4.5 preview-continue** in
  `IcapClient::scanFileWithPreview()`. When the transport supports
  sessions (the default async transport does), preview and
  continuation travel on the **same** socket as one logical ICAP
  request: the client sends only the chunked body remainder after
  the `100 Continue`, no second `RESPMOD` head. The synchronous
  transport keeps the v2.0 two-request approximation.
- `ChunkedBodyEncoder` extracted from `RequestFormatter::chunkBody`;
  reused by both the formatter and the §4.5 continuation path.

### Tests
- `tests/Transport/AmpConnectionPoolTest.php` — six pool-internals
  cases driven by `Amp\Socket\createSocketPair`.
- `tests/PreviewContinueStrictTest.php` — fake-server pair asserts
  that the connector is invoked **exactly once** for preview +
  continuation, that phase 1 is a real `RESPMOD` and phase 2 is
  body-only.
- Final unit-suite count at v2.1.0: **91 passed, 187 assertions**.

## [2.0.0] - 2026-04-25

### Why a major release
v1.0.0 had several RFC-3507-blocking bugs that no real ICAP server (c-icap, Symantec, Sophos, Kaspersky, Trend Micro) would have accepted, plus a fail-open security bug in the response interpreter. Closing those required wire-format changes that are by definition breaking.

### Breaking changes
- **Minimum PHP version is 8.4.** The CI matrix tests 8.4 and 8.5.
- `IcapRequest`: removed `mixed $body`; encapsulated payload is now modelled by two typed slots (`?HttpRequest $encapsulatedRequest`, `?HttpResponse $encapsulatedResponse`) plus a `bool $previewIsComplete` flag.
- `RequestFormatterInterface::format()` now returns `iterable<string>` instead of one big `string`. Transports stream chunks onto the socket, so multi-GB encapsulated bodies are never buffered.
- `TransportInterface::request()` now accepts `iterable<string>` for the raw request.
- `IcapClient::scanFile()` and `IcapClient::scanFileWithPreview()` gained an optional `array $extraHeaders = []` parameter.
- `Config` constructor signature changed: TLS context, DoS limits and the multi-vendor virus-header list moved into named-argument territory; the legacy single-string `$virusFoundHeader` param is still accepted but the canonical accessor is `getVirusFoundHeaders(): list<string>`.
- `interpretResponse()` is no longer fail-open on status 100 — a stray 100 outside the preview flow now raises `IcapProtocolException`. 4xx responses raise `IcapClientException`, 5xx raise `IcapServerException`.
- New runtime dependency: `psr/log ^3.0`.
- New explicit dependency: `revolt/event-loop ^1.0` (was a hidden transitive in v1).
- `tests/RequestFormatterTest.php` deleted (it asserted the broken wire format and blocked any real fix). Replaced by `tests/Wire/RequestFormatterWireTest.php` with hand-computed RFC-3507 byte fixtures.

### Added — RFC 3507 correctness
- Real `Encapsulated` offsets, computed from the rendered HTTP header block length. No more hardcoded `null-body=0` when a body is present.
- HTTP-in-ICAP nesting: the encapsulated block is a real HTTP/1.1 request or response, not naked file bytes.
- String- **and** stream-resource bodies are always chunk-encoded.
- `0; ieof\r\n\r\n` terminator when the preview window is the complete payload (RFC 3507 §4.5).
- `Allow: 204` is sent on every preview request.
- `ResponseParser` honours the server's `Encapsulated` header to locate the HTTP body inside the encapsulated block; null-body responses now return `body=''` as RFC 3507 §4.4.1 mandates.
- `ResponseParser` accepts both `ICAP/1.0` and `ICAP/1.1` status lines.
- `ResponseParser` honours RFC 7230 §3.2.4 obsolete header line folding (whitespace-prefixed continuation lines), required to parse c-icap's multi-line `X-Violations-Found` header (§6.4).

### Added — security hardening
- **Fail-secure on 100 Continue** outside a preview exchange (`IcapProtocolException`).
- **CRLF / NUL / control-character validation** on `$service` and on every user-supplied ICAP header name and value, before any byte is written to the socket.
- **TLS / `icaps://`** via `Config::withTlsContext(ClientTlsContext)` — `AsyncAmpTransport` switches to `Socket\connectTls()`. `SynchronousStreamTransport` explicitly rejects TLS at runtime.
- **DoS limits**: `maxResponseSize` (default 10 MB), `maxHeaderCount` (100), `maxHeaderLineLength` (8 KB) — enforced in both transports' read loops and in the parser.
- **`SynchronousStreamTransport` hardening**: connect timeout from `Config::getSocketTimeout()` (was hardcoded 5 s), `stream_set_timeout()` per connection, try/finally `fclose()`, bounded `fread()` loop replacing the unbounded `stream_get_contents()`.
- **Full status-code matrix**: 4xx → `IcapClientException(code)`, 5xx → `IcapServerException(code)`, 206 inspected for virus header, 200 unchanged, 204 clean.

### Added — ecosystem fit
- **PSR-3 logger** optional injection on `IcapClient`. Three structured events per request (`info` started / `info` completed / `warning` failed) with method, URI, host, port, status code, infected flag.
- **Multi-vendor virus headers**: `Config::withVirusFoundHeaders(list<string>)` and `getVirusFoundHeaders(): list<string>`. The client returns the first header that the server actually sent.
- **Custom request headers** on `scanFile()` / `scanFileWithPreview()` — `X-Client-IP`, `X-Authenticated-User`, etc. — with CRLF guard and library-managed-headers-win semantics.
- **External cancellation**: every public method (`request`, `options`, `scanFile`, `scanFileWithPreview`) takes an optional `?Amp\Cancellation` parameter. `AsyncAmpTransport` combines it with the internal `TimeoutCancellation` via `CompositeCancellation`. `SynchronousStreamTransport` honours it opportunistically between read/write iterations.
- **OPTIONS-response cache** (RFC 3507 §4.10.2 `Options-TTL`): new `Ndrstmr\Icap\Cache\OptionsCacheInterface` with default `InMemoryOptionsCache`. Optional last constructor argument on `IcapClient`. On a cache hit, no transport call, no parser call — the parsed `IcapResponse` is returned synchronously and still runs through `interpretResponse()` for the fail-secure status pass.
- **`RetryingIcapClient` decorator**: configurable exponential backoff (default 3 attempts, 0.1 s base, 2× factor, 5 s cap) that retries **only** on `IcapServerException` (5xx). 4xx, parse errors, connection errors, cancellation propagate after the first attempt.

### Added — transport / wire framing
- **Encapsulated-aware response framing** via the new `Ndrstmr\Icap\Transport\ResponseFrameReader`. The transport now knows when an ICAP response ends from the bytes themselves (head separator + Encapsulated-derived body offset + chunked terminator) instead of relying on the server closing the socket. Removes the v2-pre-release `Connection: close` request-side hack and unblocks keep-alive pooling for v2.1.
- DoS limits enforced inside the framing reader as well as in the parser, so a hostile server can't push us off a cliff before the head is even complete.

### Added — exception taxonomy
- New marker interface `Ndrstmr\Icap\Exception\IcapExceptionInterface`. Every concrete exception implements it.
- `IcapProtocolException`, `IcapTimeoutException`, `IcapClientException`, `IcapServerException`, `IcapMalformedResponseException` (extends `IcapProtocolException`).
- `IcapClient` is now `final` and implements the new `IcapClientInterface` contract. `RequestFormatter`, `ResponseParser`, `DefaultPreviewStrategy`, `SynchronousStreamTransport` are also `final`.
- `#[\Override]` attributes on every interface implementation.

### Added — test infrastructure
- `tests/Wire/RequestFormatterWireTest.php` and `tests/Wire/ResponseParserWireTest.php` with hand-computed RFC-3507 byte fixtures.
- `tests/Security/FailSecureAndValidationTest.php` and `tests/Security/ParserDosLimitsTest.php` covering every branch of the new status matrix and DoS limits.
- `tests/CancellationTest.php`, `tests/OptionsCacheTest.php`, `tests/RetryingIcapClientTest.php`, `tests/Transport/ResponseFrameReaderTest.php` covering the M3 follow-up surface.
- `tests/Integration/IcapServerSmokeTest.php` against a real ICAP server (skips gracefully when `ICAP_HOST` is unset). Verified end-to-end against `mnemoshare/clamav-icap` — OPTIONS, EICAR detection (via `X-Violations-Found`), clean-file verdict.
- `docker-compose.yml` for local integration runs against `mnemoshare/clamav-icap:0.14.5`.
- CI matrix expanded to PHP 8.4 + 8.5; new integration job; `roave/security-advisories` in dev-deps; PHPStan upgraded to 2.x; `beStrictAboutCoverageMetadata` and a separate Integration testsuite in `phpunit.xml.dist`.
- Final unit-suite count: **84 passed, 167 assertions** at v2.0.0 release.

### Removed
- v1 `mixed $body` on `IcapRequest`.
- v1 wire format with hardcoded `Encapsulated: null-body=0`.
- v1 `tests/RequestFormatterTest.php` (bug-cementing test).
- The fail-open mapping of ICAP 100 to `ScanResult(isInfected=false)`.

## [1.0.0] - 2025-06-18 (deprecated)

> **Deprecated.** v1.0.0 ships with several RFC-3507-blocking bugs and a fail-open response mapper. Use v2.0.0+. The full list of v1 findings is in [`docs/review/consolidated_task-list.md`](docs/review/consolidated_task-list.md).

### Added
- Initial release of the IcapFlow library.
- User-friendly `ScanResult` DTO for easy interpretation of scan results.
- Dual API with a fully asynchronous core (`IcapClient`) and a simple `SynchronousIcapClient` wrapper.
- Extensible Preview-Handling via the `PreviewStrategyInterface`.
- Factory methods (`::create()`) for easy, dependency-free instantiation.
- Support for ICAP `REQMOD`, `RESPMOD`, and `OPTIONS` methods.
- Streaming for large file processing via stream resources (note: in v1 the preview path still buffered the whole file — fixed in v2).
- Comprehensive test suite (>80 % coverage), static analysis (PHPStan Level 9), and a full CI/CD pipeline.
