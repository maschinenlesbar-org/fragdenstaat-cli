# Developing `fragdenstaat-cli`

A TypeScript client + CLI for the public, read-only endpoints of the
**FragDenStaat.de** API — Germany's Freedom-of-Information portal (software:
[Froide](https://github.com/okfde/froide), operator: Open Knowledge Foundation
Deutschland). This document covers the architecture and the API-specific details
that matter when editing it. For domain terms see [GLOSSARY.md](GLOSSARY.md); for
data terms see [DATA_LICENSE.md](DATA_LICENSE.md).

## Commands

```bash
npm install
npm run build       # compiles every workspace (tsc -b) to its dist/
npm run typecheck   # tsc -b over every workspace, as build
npm test            # pretest builds, then `node --test` over each workspace's dist/test
npm run coverage    # the same tests in one run, with a coverage report
npm start -- --help # run the built CLI (node apps/cli/dist/src/cli/index.js)
npm run docs        # TypeDoc -> out/ (first: npm ci --prefix tools/docs)
npm run bump -- <patch|minor|major>  # bump apps/cli, commit, tag vX.Y.Z
```

Run one test file after building: `node --test apps/cli/dist/test/cli.test.js`.

## Architecture

Two layers, two seams — the same blueprint as the sibling `*-cli` repos.

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/fragdenstaat-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/fragdenstaat-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/fragdenstaat-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (fds.ts: a mock of the API)
apps/mcp/            # @maschinenlesbar.org/fragdenstaat-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { FragDenStaatClient } from
  "@maschinenlesbar.org/fragdenstaat-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/fragdenstaat-client/internal/engine`) for what
  the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and fixtures
  from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/   # typed API client, usable as a library on its own
    types.ts     # Tastypie envelope + typed list-item interfaces
    enums.ts     # request status/resolution, message kind, region kind
    query.ts     # dependency-free query-string builder
    http.ts      # Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, JSON decode, error mapping
    errors.ts    # FdsError / FdsApiError / FdsNetworkError / FdsParseError / FdsValidationError
    validate.ts  # Problem rules + assertValid (input checks shared with the CLI)
    params.ts    # per-endpoint filter interfaces
    client.ts    # FragDenStaatClient — resource groups over the engine
    operations.ts # the skills' use cases: findPublicBody / findRequests / getRequestOutcomes / findDocuments / findLaws / getRequest / getDocument / searchReference
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O + client factory (CliDeps / CliIO), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option -> EngineOptions, render helpers
    commands/    # one file per resource group + a small `common.ts` helper
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Two seams make it testable in-process (no subprocesses):**

- **`Transport`** (`http.ts`) — a single `(HttpRequest) => Promise<HttpResponse>`.
  The default uses `node:http`/`https`; tests inject a recording mock. This is the
  only HTTP seam. The engine holds every transport to the same contract, so a custom
  one (a `fetch` adapter, a test double) needs none of it itself: each call runs under
  the overall `timeoutMs` deadline (the request carries an `AbortSignal`,
  `HttpRequest.signal`, that fires then with the timeout error as its reason, and the
  call rejects at the deadline whether the transport stops or not; the built-in transport
  stops with the signal's reason, and for a signal some other caller aborted (the MCP
  server's tool call: its deadline, a cancellation) it says "Request aborted by its caller
  before it finished", never a deadline it didn't have); `maxResponseBytes` is checked on the body it returns
  (`GET <url> failed: Response exceeded the size limit of N bytes (maxResponseBytes;
  --max-response-bytes on the CLI)`); headers may come as a plain record in any case,
  a `Headers` object or a `Map`; the body may be a `Buffer`, any `ArrayBuffer` view or
  an `ArrayBuffer` (from any realm). Whatever else a transport throws or returns — a
  plain `Error`, a string, `null`, a response without a valid status — becomes an
  `FdsNetworkError` (URL redacted, the original as `cause`). Every network failure names
  the request, `<METHOD> <url> failed: <reason>` (userinfo redacted), the default
  transport's own errors and the engine's deadline included: `GET <url> failed: Request
  exceeded deadline of 500ms`, `… failed: connect ECONNREFUSED …`, `… failed: getaddrinfo
  ENOTFOUND …`, with the original error as the `cause`.
- **Decoding.** A JSON body is decoded by the charset its `Content-Type` declares
  (UTF-8 when it names none) with `TextDecoder` (`decodeBody`), which also drops a
  leading byte order mark; an unknown charset label is an `FdsParseError`, and so is an empty
  body (`empty response body.`), and one too large to decode into a string (512 MB and more,
  possible with `maxResponseBytes: 0`: `GET <url>: the answer is too large to read as text (N
  bytes; the longest string is 536870888 characters).`, which was a plain Error). Every error about an answer names the request, as a network
  error does: `GET <url>: …`, the URL absolute (`describeUrl`, userinfo redacted, cut at 500
  characters): `GET <url>: the answer is not valid JSON (expected JSON, got Content-Type
  "text/html").`, `GET <url>: unsupported response charset "…".`. A body with a
  number JSON.parse cannot carry exactly — one out of a double's range (`1e400`, which
  printed as `null`), one past 2^53 that it rounds, in any form (`12345678901234567890`,
  `12345678901234567890.0`, `9007199254740993e0`, `9007199254740992.5`), or a non-zero one
  too small for a double (`1e-400`, which became `0`), or a subnormal one (below
  `2.2250738585072014e-308`) that doesn't print as written (`3e-324`, which became `5e-324`) — is
  an `FdsParseError` too
  (`GET <url>: the number … cannot be represented exactly.`), never a
  changed value. Past 2^53 the number as written is compared with the number as printed
  (`String(value)`), not with the double's exact binary value: `12345678901234567890` prints
  as `12345678901234567000` and is refused, while `1E23` or `1.7976931348623157E308` (a
  double a server printed in its shortest form) print as the same number and pass, as do
  `5e-324` and `1e-310`. Below 2^53 and above the subnormal range a decimal fraction keeps a
  double's usual precision. No field of
  this API carries a number that large (ids, counts and coordinates are far below it), so the
  client declares no `bigIntegerKeys` (the engine option, from the kit: a declared member's
  number is delivered as its exact literal, as a string). The check is one linear pass that skips
  strings (`scanNumbers`), never a reviver; a library caller's declared members are quoted
  into a `TextBuilder`, so millions of them stay within a small heap (`engine.test.ts` checks
  3 million under 128 MB in a process of its own, 30 s). Text is never changed silently (the kit's
  decision D2): bytes that are not valid in the charset (`decodeText` decodes fatally first,
  then with replacement, and counts) and a lone surrogate written as a JSON escape
  (`\ud800`, `wellFormedEscapes`, which joins its pieces in batches, `TextBuilder`, so millions
  of repairs stay within a small heap) become U+FFFD, so the result is well-formed (`jq` refuses a
  lone surrogate, and the whole output with it), and the engine option `onWarning` gets one
  message naming the request and the count (`replacementWarning`); the CLI logs it as a WARN
  record of `fragdenstaat.api`. It is not an error: one bad character never sinks an answer.
  CSV downloads stay raw bytes in the library and in an `-o` file; on stdout a CSV page is
  decoded by the charset it declares, with the same replacement and WARN, before the
  terminal controls are stripped (`sanitizeTerminalText`: C0 but TAB/LF/CR, DEL and C1
  dropped; the bidi controls written as visible `\uXXXX` escapes, as the JSON output and the
  log write them; built in chunks).
- **`CliDeps`** (`io.ts`) — a client factory + I/O object (`out`/`err`/`writeFile`/
  `outBinary`). `run.ts` returns an exit code instead of calling `process.exit`, so
  tests drive the whole CLI with a mocked client and captured output. The bin shim
  (`cli/index.ts`) installs `handleOutputErrors` before `run()`: an EPIPE on stdout
  (`| head`) exits 0 quietly instead of Node's unhandled-`error` stack trace and exit
  1; an EPIPE on stderr is ignored, so a failed run keeps its exit code; any other
  stdout write error is an ERROR record of `fragdenstaat.output` and exits 1. When stdout is a
  regular file (`> out.json`), every byte is written with `writeSync` in a loop (`stdoutWriter`,
  from the kit, decision D6): Node's stream ignored a short count, so a file-size limit or a full
  disk cut the output short with exit 0; now the failure (EFBIG, ENOSPC) is stdout's `error`, an
  ERROR record and exit 1, and no `Wrote …` note follows. `apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built
  bin through real pipes.

Zero runtime HTTP dependencies (built on `node:http`/`https` — no axios/fetch).
The CLI's only runtime dependency is `commander`. Strict TS, ESM (`NodeNext`).

## Input validation

The library owns every rule about what a request may contain, and checks it before
sending anything. A rule is a pure `Problem` function in `packages/client/src/validate.ts`: it
returns the reason a value is invalid, or `undefined`. Client methods enforce it with
`assertValid(name, value, problem)`, which throws `FdsValidationError` (a subclass of
`FdsError`) with the message `Invalid <name>: <reason>`; methods that return a promise
reject with it, and no request is sent. The CLI's commander parsers call the same
functions and turn the reason into a usage error (exit 1, commander's usage exit code),
and `run.ts` maps an `FdsValidationError` raised inside an action to exit 1 as well,
logged as an `ERROR` record of `fragdenstaat.cli`. So the CLI and the library reject the same inputs, and
`apps/cli/test/helpers.ts`'s `parity()` checks that: it runs one input through `run()` and through
the library on one recording mock transport and returns both outcomes.

What the library rejects with `FdsValidationError`, before any request:

- **Blank values.** A query value (or array element) that is `""`, only whitespace, or only
  invisible characters (controls, format characters such as a zero-width space or a soft
  hyphen, combining marks: `isBlank`), and a blank parameter name, on every request (`assertNonBlankParams`, run by
  `RequestEngine.request`). The API treats an empty parameter as no filter and answers
  with the whole unfiltered dataset, or every autocomplete suggestion for a blank `q`.
  `undefined` and `null` still mean "omitted". The CLI's `parseNonEmpty` uses the same
  `nonBlankProblem`. An invalid `Date` (`new Date("nope")`) is refused the same way
  (`Expected a valid date.`) instead of throwing a raw `RangeError` from `toISOString`.
- **Free text goes out canonical.** A text filter the API matches — every `q` (search,
  list and autocomplete), request `categories`, `classification` and `tags`, category and
  classification `name`, georegion `name` and `kind_detail` — is sent trimmed and in
  composed Unicode (`normalizeText`, NFC: a decomposed "Müller" as pasted from a macOS file
  name, or `" Umwelt "`, matched nothing, with exit 0); the filter tables' `TEXT` kind
  applies it, and `autocompleteQuery` for `q`. A blank one is refused before any request,
  as above, and so is one with half a character (a lone surrogate), a control character
  other than TAB, LF and CR, or a format character other than ZWJ/ZWNJ (`textProblem`, the
  kit's decision D8): pasted along, it made the search find nothing. Slugs (`slug`, document
  `tag`, request search `jurisdiction`/`category`), `reference`, `region_identifier` and date
  strings are tokens (the `TOKEN` kind, `tokenProblem` + `normalizeToken`): sent trimmed and in
  NFC, and refused with any control or format character (ZWJ too) or half a character. Every
  refusal quotes the value visibly (`quoteValue`). The CLI's `parseText` and `parseToken` use
  the same rules. Ids (`get`, the id filters and lists) are digits only, as below; an invisible
  character in one is named the same way. Only a key sent with `allowUnknownFilters` goes out
  as given.
- **An autocomplete without a query.** Every `autocomplete(q)` (and
  `requests.tagsAutocomplete`) needs `q` as a non-blank string (`queryTextProblem`);
  `undefined` or `null` used to send no `q` at all, which the API answers with every
  suggestion.
- **Bad engine options.** A numeric option outside its range (`timeoutMs`,
  `maxRetries`, `retryDelayMs`, `maxResponseBytes`) is an `FdsValidationError`
  (`Invalid option <name>: …`), like a bad `baseUrl` or `userAgent`; `null` options
  count as none. Every failure the library raises is an `FdsError` subclass; server
  text in a message (an error `detail`, a redirect target) is cleaned
  (`sanitizeServerText`: only its first 16 384 characters are read, whole terminal escape
  sequences, the other controls and every format character are dropped, whitespace folded, in
  linear regex passes, so a 16 MB error detail costs neither time nor the heap) and cut at
  500 characters (`MAX_DETAIL_LENGTH`), and so is a URL or path (`cutForMessage`,
  `MAX_MESSAGE_VALUE_LENGTH`; also a value quoted in a validation message (`quoteValue`,
  exported: JSON-quoted with DEL, C1, U+2028/2029 and every format character — a zero-width
  space, a soft hyphen, a bidi control — escaped as `\uXXXX`, so a refused `a\u200bb` shows
  why it was refused; commander's own echo of a rejected value is escaped the same way,
  `escapeTerminalText` in `run.ts`), an unknown
  charset, the Content-Type in the CLI's `Wrote …` note and a name filter in the
  empty-result note), never inside a surrogate pair (`cutText`), so the message stays
  well-formed and bounded for a library caller too, while
  `FdsApiError.body` and `.url` keep the full text.
- **Non-numeric ids.** `get(id)` takes a non-negative safe integer or a digit string
  (`resourceIdProblem`, `normalizeResourceId`); `"search"` or `"autocomplete"` would
  otherwise reach a list sub-endpoint and return its list envelope as a detail object,
  and `""`, `" 10 "`, `1.5`, `-1` or `NaN` would fail late on the server. A digit
  string beyond `Number.MAX_SAFE_INTEGER` (`"99999999999999999999"`) is refused too,
  as for the id filters.
- **Filters the API would ignore or drop (strict filters).** Every `list`, `listCsv`,
  `search` and `searchCsv` call checks its params object against its endpoint's table
  in `filters.ts` (`assertParams`; tables such as `REQUEST_LIST_PARAMS`, from Froide's
  FilterSets and checked live). Refused, with an `FdsValidationError`:
  - an **unknown key** (own keys only, so a JSON `__proto__` or `constructor` too), with
    a "did you mean" (`jurisdicton`, `Status`, `category` on `publicBodies.search`,
    `is_topic` on `classifications.list`): the API ignores it and answers with the
    unfiltered set. `{ allowUnknownFilters: true }` as the call's second argument sends
    a key the table doesn't know (a scalar or a list of scalars);
  - a **list where the API reads one value**: Django keeps only the last of repeated
    keys, so `jurisdiction: [1, 91]` counted Baden-Württemberg alone (11 606) and
    `[91, 1]` the Bund alone (175 330). Arrays are taken only by the multiple-choice
    filters, sent as repeated keys (public-body `category`, public-body search
    `regions`), and by the comma lists below;
  - a **wrong value type or domain**: id filters (`jurisdiction`, `law`, `public_body`,
    `publicbody`, `foirequest`, `parent`, `ancestor`, …) take a non-negative integer or
    its digit string and are sent as numbers (`idFilterProblem`); `depth` and `level` a
    non-negative integer; enum filters the `enums.ts` arrays (`oneOfProblem`); boolean
    filters a real boolean (`booleanProblem`); text filters a non-blank string; dates a
    string (`YYYY-MM-DD`, a token) or a valid `Date` at midnight UTC, sent as its day
    (`2024-01-01`: the API refuses a timestamp with HTTP 400, and a `Date` at another time of
    day is refused, since which day was meant can't be told). Request `campaign` also takes `"-"`, Froide's "no campaign";
  - a **malformed id list** (`document ids`, georegion `id`, public-body `regions`;
    `idListProblem`): Froide converts each element with `int()` and drops the whole
    filter when one fails, so `ids=26,abc` or `ids=26;27` returned all 259 575
    documents, with document 26 first. A valid list is sent canonical
    (`"26, 27"` → `26,27`; `[26, 27]` works too). `regions=abc` made the server answer
    HTTP 500.

  The CLI's parsers use the same rules (`parseIdFilter`, `parseIdList`, `parseIntArg`,
  `choiceOption`, `asBool`), so a bad value is a usage error before any request, and a
  repeated single-value option is a usage error (`once`; for the program's global options,
  some of which have a default, `forbidRepeatedOptions`, with the same message; for the
  optional-value booleans such as `--is-foi [bool]`, which commander passes no parser when
  given bare, `forbidRepeatedSwitches`, which counts every occurrence through commander's
  `option:<name>` events, so `--is-foi false --is-foi` is refused instead of sending `true`);
  only `document list --ids` collects repeats into one list.
- **Out-of-range paging.** Every list, search and autocomplete method checks `limit`
  (an integer in `1..MAX_PAGE_SIZE`, `limitProblem`) and `offset` (a non-negative safe
  integer, `offsetProblem`). The server silently clamps a larger `limit` and `limit=0`
  to 50, so a caller asking for 100 rows would get 50 without an error. `MAX_PAGE_SIZE`
  (`params.ts`) is also the bound the CLI's `--limit` and its CSV page note use.
- **Malformed points.** Georegion `latlng` and publicbody `lnglat` (on `list`, `listCsv`,
  `search` and `searchCsv`) must be two comma-separated decimals, latitude within ±90
  and longitude within ±180 in the parameter's order (`pointProblem`).
- **A bad `userAgent`.** The `RequestEngine` constructor (so `new FragDenStaatClient()`)
  throws for a blank value, a control character other than tab (CR/LF would inject a
  header into a custom transport), DEL or a code point above U+00FF
  (`headerValueProblem`); only an omitted `userAgent` selects the default. The CLI's
  `--user-agent` (`parseHeaderValue`) uses the same rule. As a backstop the default
  transport turns Node's synchronous header-validation `TypeError` into an
  `FdsNetworkError` (`Invalid request: ...`).
- **A malformed `baseUrl`.** The constructor checks the raw value, before stripping
  trailing slashes (`validateBaseUrl`, rule `baseUrlProblem`): no surrounding
  whitespace and no whitespace or control character inside it (`baseUrlSpaceProblem`;
  `new URL()` trims and drops such characters, so the URL check passed while request
  paths were appended to the raw string and `"https://h/ "` requested
  `/%20/api/v1/...`), parseable, an `http:`/`https:` scheme, no query or fragment
  (paths are appended as a string, so `?`/`#` would swallow every path), no backslash (WHATWG
  ends an http(s) host at `\`, so `https://u:pw@a.example\@b.example` read differently to a
  text-based reader of the URL than to the checks; `credentialsIn` ends a special scheme's
  authority there too and skips the slashes and backslashes WHATWG skips after it), `//` and
  the host right after the scheme (`http:host`, `http:/host`, `http:///host`, `HTTPS:host` are
  repaired by WHATWG silently into `http(s)://host`: `Expected an absolute http(s) URL ("https://"
  and the host).`), and no `%` in
  the user name or password that doesn't start an escape (Node decodes the userinfo for
  the Authorization header and failed at request time with "URI malformed"; a literal
  `%` is `%25`), and no path that ends in the API's own `/api/v1` (the client appends
  `/api/v1/…` itself, so such a base doubled it and every record read as missing: `A base URL
  ends before the API's path: drop "/api/v1" (the client adds it).`). Userinfo is
  allowed (Basic auth for a protected mirror) and redacted in every message (see
  "Credential redaction" below), also in a value typed without its scheme: `T0ken:@host` or
  `alice:pw@host` parses as a URL whose scheme is the user name, so the refusal names a scheme
  only when the value spells `<scheme>://` (`Expected an absolute http(s) URL.` otherwise), and
  `Invalid URL "…"` quotes `my_user:pw@host` as `"***@host"`. This is a configuration error, so it is an `FdsValidationError`, not the transport's
  `FdsNetworkError`. The CLI's `parseBaseUrl` calls the same `baseUrlProblem`, with the
  same reasons. Requests go to the base URL as WHATWG parses it (`new URL(baseUrl).href`,
  trailing slashes stripped): the host lower-cased, a default port dropped, the path and the
  userinfo percent-encoded where WHATWG does it, so a custom transport that reads the URL as
  text reaches the host every check names, and messages show that spelling.
- **Non-numeric law id filters and bad cost amounts.** `laws.list`/`listCsv` take
  `jurisdiction`, `mediator` and `id` only as a non-negative integer or a digit string
  (`idFilterProblem`) and send them as numbers (`normalizeIdFilter`, `"007"` becomes
  `7`); the API ignores a non-numeric value there and returns every law. Request
  `costs_min`/`costs_max` must be finite non-negative numbers (`amountProblem`), which
  the server would otherwise answer with HTTP 400. The CLI's `parseIdFilter` and
  `parseNonNegativeNumber` use the same rules.

**Credential redaction.** A credential in the base URL never reaches the output. The
CLI redacts on output: `run.ts` (`redactionFor`, used by `withRedactedOutput`) takes the
exact userinfo of every URL argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`) and replaces it with `***` in
everything it prints — commander's usage errors, which echo rejected values
(`argument '<url>' is invalid`, `unknown command '<url>'`), and the help that follows them
— so a password with spaces, quotes, `#`, `?` or `/` is caught as well as an ordinary one.
A URL counts wherever it starts inside an argument (`urlsWithin`: each `://` found with
indexOf, its scheme by walking back, at most 64 per argument), since a text filter or an id is
sent trimmed and a refusal quotes it whole: a padded `" https://u:pw@host"`, one after a dash or
inside a phrase reached the request URL of an error record and the refusals; its
percent-encoded form with the `@` (`bob%3Apw%40`), as a request URL carries it, is replaced too.
Only a URL with a scheme counts (a bare `a:b@c` is a file name, a search
text or a User-Agent as often as a credential: `-o run:2026-10-09@x.json` and
`--tags 'a:b@c'` stay as they are), except as the `--base-url` value, where a
`user:password@host` typed without its scheme is still a credential. On stderr the log replaces them in each record's message, before the record is cut and
escaped (`createLogger({ redact })`), so a password holding DEL, C1 or bidi characters is
found in its raw form, and the record's frame (time, level, topic) is never touched;
`io.out` (stdout) is redacted as a whole; behind the exact strings, the userinfo of every URL
in a stdout text is cut by pattern (`redactUrlUserinfo`, client `errors.ts`), in one linear pass
that also finds a URL glued onto the one before it (`https://host://u:p@h`): the regex `run.ts`
had tried a scheme at every word start and took seconds on a run of `a.a.…` in an answer. The forms a server echoes a userinfo back in are
replaced too: the `Basic` value and the decoded `user:password` on stdout and stderr, the
password alone (4 characters or more) on stderr only, since it may well occur in the data. A
userinfo without a password (`https://TOKEN@host`, `https://TOKEN:@host`) is a token: the user
name is the secret, and Node sends it as Basic `TOKEN:` (`echoedCredentialForms`).
`redactUrl` falls back to
the same text-based cut (`redactCredentials`) for a value that doesn't parse as a URL.
In the library, the engine keeps the base URL in a real `#private` field, so
`console.log(client)`, `util.inspect` and `JSON.stringify` never show it, and it scrubs
the base URL's userinfo (raw and percent-decoded), and the forms a server echoes it back
in (the `Basic` value, the decoded `user:password`, the password alone from 4 characters:
`echoedCredentialForms`, each also percent-encoded, and the userinfo as WHATWG sends it, e.g.
`p%22%C3%A4` for a typed `p"ä`), from error bodies and details — the decoded `detail` again
after `JSON.parse`, since an escape (`\"`, `\u00e4`) hides an echo from the scrub of the body as
sent; `FdsApiError.body` stays as sent unless such an escape hid one, then it is the decoded JSON
written again with the forms as `***` (`scrubBody`; `""` for one too deeply nested to write
again) —
transport error text (fetch's "Request cannot be constructed from a URL that includes
credentials: …") and the `cause` chain it attaches.

## API-specific details (read this before "aligning" with the blueprint)

FragDenStaat is **not** shaped like the other repos' APIs. The provided OpenAPI
schema (`fragdenstaat.de.yaml`, drf-spectacular) does **not** match what the server
actually serves; everything below was verified empirically against the live API.
When in doubt, trust the live API, not the schema.

- **Wire format is Tastypie, not DRF.** List responses are a `{ meta, objects }`
  envelope — `meta = { limit, offset, total_count, next, previous }`, `objects` is
  the array. Detail responses are the bare object. This is typed as `TastypieList<T>`
  in `types.ts`, **not** the `{ count, next, previous, results }` the schema claims.
  `getJson` checks that envelope on every JSON answer (`responseShapeProblem`): a
  list, search or autocomplete call must get an object with an `objects` array and a
  `meta` object holding a numeric `total_count`, a `get` a non-empty object. Anything
  else — `null`, `{}`, `{"detail": "Wartung"}`, an array — is an `FdsParseError`
  (`GET <url>: unexpected response shape (HTTP 200): …`, exit 1, an ERROR record of
  `fragdenstaat.api`), never printed as data or
  read as "nothing found". The records themselves are not schema-validated.
- **Related resources are hyperlinked** as absolute `resource_uri` URLs, not embedded
  (a request's `public_body` is a nested exception; detail responses inline
  `law`/`public_body`/`messages`). List items are typed for the common scalar fields;
  nested/free-form sub-objects and all detail responses are `JsonValue`/`JsonObject`.
- **`limit` is hard-capped at 50** by the server (anything larger, and `limit=0`, is
  silently clamped). The library rejects a `limit` outside `1..MAX_PAGE_SIZE` (50) and
  an `offset` that is not a non-negative integer (see
  [Input validation](#input-validation)); the CLI's `--limit`/`--offset`
  (`addPagination`) use the same rules, and users page with `--offset`. Search
  endpoints additionally cap `total_count` at 10000.
- **Trailing slashes are mandatory** — a slashless path 301-redirects (Django
  `APPEND_SLASH`). Every client path ends in `/`, and the engine does **not** follow
  redirects (a 3xx surfaces as an `FdsApiError` whose message names the target:
  `redirect to <Location> not followed`, the Location with the base URL's credentials
  scrubbed as sent — in its path or query, raw, percent-encoded or as the Basic value —
  then resolved, redacted and sanitised), so this matters. `http://` likewise 301s to `https://`.
- **A plain-`http:` base URL warns.** To a host other than loopback (`localhost`,
  `127.0.0.0/8`, `::1`) the CLI writes one `WARN` record of `fragdenstaat.http` on stderr per run,
  before the first request (`action()` in `shared.ts`); the sentence comes from the exported
  `cleartextProblem(baseUrl, secrets?)`, names the host and, for a `user:password@`, "the base
  URL's credentials" (never the value). Help, version and usage errors never warn; stdout
  and the exit code are untouched.
- **`--base-url` is validated at parse time** (`parseBaseUrl` in `shared.ts`) with
  the library's `baseUrlProblem`, so a commander usage error names the value the user
  passed: only `http:`/`https:`, no query or fragment, no whitespace or control
  characters, matching the sibling repos' blueprint. Library callers who bypass the CLI
  get the same rules from the `RequestEngine` constructor (`validateBaseUrl`, an
  `FdsValidationError`; see [Input validation](#input-validation)), so a custom
  transport never receives a `file:` or `ftp:` URL. The default transport (`http.ts`)
  still re-checks the scheme of every fully-built request URL as a backstop, and that
  per-hop check is an `FdsNetworkError`.
- **Points are validated** by the library (`pointProblem`, see
  [Input validation](#input-validation)): georegion `latlng` and publicbody `lnglat`
  (`--latlng`/`--lnglat`, whose `parsePoint` uses the same rule) must be two
  comma-separated decimals within ±90/±180 in the parameter's order. The API silently
  ignores an unparseable point (no 400) and returns the whole table.
- **`get <id>` takes digits only** (every wrapped detail endpoint has an integer id in
  the OpenAPI description). The library's `get()` enforces it (`resourceIdProblem`, see
  [Input validation](#input-validation)) and the CLI's `parseId` uses the same rule. As
  a backstop the engine's `buildUrl` still rejects a `.`/`..` path segment, which URL
  parsing would otherwise resolve to the list or the API root.
- **`-o/--output` never silently overwrites, and never loses a file.** Before any
  request `action()` runs `checkOutputTarget` (`shared.ts`): `--force` without `-o` is a
  usage error (`FdsValidationError`), a directory, an existing path (a dangling link
  too, `CliIO.outputState`) without `--force`, and a file whose directory is missing, not a
  directory or not writable, or whose link chain loops (`CliIO.outputParentProblem`: `Cannot
  write to "…": the directory "…" does not exist.`) are `OutputError`s ("Refusing to overwrite
  existing file "…" (use --force)."), all exit 1, so a refused target costs no request. A
  stream — a character device, a FIFO, a socket, or a descriptor path (`/dev/stdout`,
  `/dev/fd/N`, `/proc/self/fd/N`) — is written in place (opened with `O_WRONLY | O_APPEND`, no
  `O_CREAT`, every byte with `writeAll`), with no claim, no temporary file and no `--force`
  needed: nothing in it can be lost, and a rename over it would replace a FIFO with a file or
  fail in `/dev`. The descriptor opened is checked (`fstat`), not the name: when the path is no
  FIFO, character device or socket by then (a link switched to a regular file after
  `outputState`; a descriptor path excepted, the shell opened it), nothing is written in place
  and the write takes the way of a file — without `--force`, "Refusing to overwrite".
  The write itself (`defaultIO.writeFile`) is atomic: without `--force` it claims the name
  with an exclusive create (so a file that appeared during the request is refused too,
  after the request: an `OutputError` of `fragdenstaat.output`, exit 1, not a usage error),
  then writes a temporary file beside the target and renames it over it; on failure the
  temporary file and the claimed name are removed, so a full disk (`Could not write to
  "…": EFBIG`, the reason without Node's `, open '<temporary file>'` tail) leaves the old file
  as it was. SIGINT, SIGTERM and SIGHUP during a file write remove the claim and the temporary
  file, then exit 130, 143 or 129 (the handlers are installed at the first file write, never
  for a stream, so a blocked FIFO `open()` stays interruptible). The temporary name stays
  within 255 bytes (the base name is shortened, the random part kept). `--force` keeps the old
  file's mode and writes through a symlink, or a chain of them, to the file it names, which is
  created when the link dangles (the link stays; the kit's decision D1) — unless, at any hop,
  the link's owner is neither the caller nor its directory's owner and that directory is sticky
  or writable by others (`SHARED_DIRECTORY`, the rule of Linux's fs.protected_symlinks, which
  never sees these links as the CLI resolves them itself): that is EACCES, naming the link,
  refused before the request (`outputParentProblem`) or at the write. The owners come through
  `LinkOwners` (`nodeFilesFor(owners)`; the real file system for the process's user is
  `nodeFiles`, behind `defaultIO`), so a test can be another user without root. `outputState`
  calls a path it can't inspect (EACCES on the way) neither existing nor missing: it throws an
  `OutputError` saying so — it used to be "exists", which `--force` let through. Deliberately not kept: the owner and hard links of a replaced
  file, and a directory that isn't writable refuses `-o` even when the file in it is.
  This holds for both the JSON and `--csv` output paths (`writeOutput` in `shared.ts`;
  the `CliIO.writeFile` seam takes an `exclusive` flag so tests can drive both
  branches). Conformance test P26 checks it with the built bin under `ulimit -f`. `-o -` (and
  `--output=-`) means stdout, exactly like no `-o` (`outputFile` in `shared.ts`); it
  used to write a file literally named `-`.
- **CSV is a first-class server feature.** `?format=csv` (with `Accept: text/csv`)
  returns a flattened CSV (nested objects become dotted columns). Exposed as `--csv`
  on `list`/`search` commands via `client.<resource>.listCsv()` (`getRaw`). Note:
  `?format=csv` combined with an `Accept: application/json` header 406s, so the CSV
  path negotiates `Accept: text/csv` explicitly. A CSV response is **one page**
  (`limit` capped at 50, like JSON) and carries no `total_count`/`next`, so
  `renderCsvPage` (`shared.ts`) counts the data rows (quote-aware) and prints a
  stderr note when the page came back full. `getRaw` refuses a 2xx HTML page (by
  Content-Type, or a body that starts `<!doctype html`/`<html`) or a JSON body
  answered to a CSV request with an `FdsParseError`, so `-o` never saves a maintenance
  page as `requests.csv` (`GET <url>: unexpected response (HTTP 200): expected text/csv, got
  an HTML page …`). `format=xml` 404s everywhere;
  `format=jsonp` works on some resources only — neither is wrapped.
- **Two error-body shapes** (`engine.ts` handles both):
  `{"detail": "<message>"}` for 404/406/format errors, and
  `{"<field>": ["<message>", ...]}` for 400 validation errors (keyed by the offending
  filter). Messages are German. `error_message`/`error` (Tastypie 500s) are a further
  fallback.
- **No API key, no auth.** Every data resource returns public objects anonymously
  (only `/api/v1/user/` is auth-gated, and it is not wrapped). Anonymous responses are
  inherently filtered to public objects; message drafts are excluded and
  `content_hidden` messages come back with blanked content.
- **No published rate limit** and **no `Retry-After`** header seen so far. The engine
  still retries transient `429`/`503` (defensive). Each retry waits
  `retryDelayMs * attempt` (200/400 ms by default; `retryDelayMs` 0..30 000), or the
  response's `Retry-After` (delay-seconds or an IMF-fixdate, `parseRetryAfter`) when
  that is longer: the header can lengthen a wait, never shorten it, so `Retry-After: 0`
  or a past date doesn't turn the retries into a burst. A `Retry-After` above
  `MAX_RETRY_AFTER_MS` (30 s) is not retried at all: the `FdsApiError` surfaces at once,
  with `retryAfterMs` set and a message that names the wait (`…; the server asked to
  retry after 3600 s, longer than the 30 s the client waits; not retried — try again
  after that`). After spent retries the message ends `(after N retries)` and `retries`
  holds the count. A connection reset (`ECONNRESET`, `EPIPE`, `ECONNABORTED`,
  undici's `UND_ERR_SOCKET`, anywhere in the error's `cause` chain, from any transport)
  is retried the same way, with the linear backoff, and after spent retries its
  `FdsNetworkError` ends `(after N retries)` too and carries `retries`; a timeout, a refused connection or
  a DNS failure is not. `maxRetries` is capped at `MAX_RETRIES` (10). Each retry is
  announced: the engine option `onRetry(event: RetryEvent)` (exported type: `{ retry`
  (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
  redacted) `}`) is called once per retry right before the sleep, never when there is none,
  and a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
  `fragdenstaat.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host
  only, whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts`.
  It sends a
  descriptive `User-Agent` (`fragdenstaat-cli`). Be a good citizen when paging.
- **Filter-name quirks** (verified live): `request list` uses **plural**
  `--categories` and `--public-body`; `publicbody list` uses **singular** `--category`
  (the API silently ignores a plural `categories` there, and the CLI rejects
  `--categories` as an unknown option) — but `publicbody search` is the other way
  round: its endpoint only reads plural `categories` and ignores `category`, so the
  CLI maps the same `--category` flag to `categories` there
  (`buildPublicBodySearchParams`; the library's `PublicBodySearchParams` has
  `categories`). The search endpoint has no `classification_id`, `slug` or `lnglat`
  (Froide's `PublicBodyAPIFilterSet`; `lnglat` was checked live: 1817 hits with and
  without it), so `PublicBodySearchParams` no longer has them. Its working classification
  filter is `classification` (an id; `publicbody search --classification`), checked live on
  2026-10-06: `classification=118` (Ministerium) narrowed the 10000 hits to 225, every one
  shown a Ministerium, while `classification_id=118` was ignored (10000 again). The list
  endpoint's exact `classification_id=118` matched 207, so search's filter is at least as
  wide as the exact one — consistent with a subtree match like list's `--classification`. `publicbody list`
  distinguishes `--classification` (subtree) from `--classification-id` (exact).
  `--regions` with one id matches that region and its sub-regions; a comma list matches
  exactly those regions; a single id that doesn't exist filters nothing upstream (every
  public body comes back), and an unknown id in a list silently matches nothing. So
  `publicBodies.list`/`listCsv`/`search`/`searchCsv` look each `regions` id up first
  (`GET /api/v1/georegion/<id>/`, sequentially; the detail includes the geometry, so a
  Land costs a larger download) and reject an id answered with 404 as an
  `FdsValidationError` naming it, before the list request (CLI: exit 1); any other lookup
  failure propagates. The 404 for an unknown georegion was checked live (2026-10-06). `document --tag` takes a tag **slug**
  (`to_field_name="slug"` in django-filingcabinet: `--tag lobbyismus` found 53
  documents, `--tag 1` none), and `request --tags` one tag **name**, exact and
  case-sensitive. Request `--categories` and `--classification` match the exact
  category/classification **name** (`public_body__categories__name`; `Umwelt` found
  4289 requests, `9`/`umwelt` none).

## Scope

Ten resource groups are wrapped — the public, useful read surface: `request` (+
search, tag autocomplete), `publicbody` (+ search, autocomplete), `law` (+
autocomplete), `jurisdiction`, `category` (+ autocomplete), `classification`,
`campaign`, `georegion` (+ autocomplete), `message`, `document`. Deliberately **not**
wrapped: write/OAuth endpoints, the auth-gated `user` resource, and niche/irregular
read resources (`attachment`, `following`, `documentcollection`, `documentportal`,
`page`, `pageannotation`, `problemreport`, `governmentplan`, `articletag`,
`campaigninformationobject` — the last requires `?campaign=<id>` and 500s for some
ids, `venue`, `feature`). They can be added later if a use case appears.

## Testing

Node's built-in test runner (`node:test`), no jest/vitest. The client's tests are in
`packages/client/test/` (`query`, `http`, `engine`, `client`, `types`), everything that drives the
CLI is in `apps/cli/test/`. Every optional field of the exported option interfaces
(`EngineOptions`, `FilterOptions`, the params in `params.ts`) is declared `?: T | undefined`, as
the runtime treats `undefined` as omitted: `types.test.ts` compiles a consumer with
`exactOptionalPropertyTypes` against the built declarations (it starts `tsc`, so it has 30 s),
and checks that every option given as `undefined` means its default. `packages/client/test/helpers.ts` builds canned responses and a
recording mock transport (`apps/cli/test/helpers.ts` re-exports it next to the CLI's own
helpers); `packages/client/test/fixtures.ts` holds Tastypie sample bodies. `http.test.ts` exercises the real transport against a local
`http.createServer`. `cli.test.ts` drives `run()` end-to-end with a mocked client.
`parity.test.ts` sends one input through the CLI and through the library (`parity()` in
`apps/cli/test/helpers.ts`) and asserts the same outcome; `validate.test.ts` covers the rules and
`filters.test.ts` the per-endpoint parameter tables. `log.test.ts` tests the record helpers
of `apps/cli/src/cli/log.ts` on their own (`escapeForRecord`, `formatLogRecord`); the CLI-level
checks are P23's.

The `conformance-p*.test.ts` files are shared across the `*-cli` repos (fix plan
`.reviews/2026-10-05-exploratory/`; only their adapter block at the top is
repo-specific): P1 CLI output redaction, P2 library redaction, P4/P19 configuration
validation (P19 skipped: this CLI reads no environment variable), P5 the transport
contract, P6 the retry policy, P7 pipes and exit codes (runs the built bin), P8/P9/P13
charset, 2xx body shape and error classes, P10 strict filters, P12 `-o -`, and from the
follow-up round 2026-10-06 P20 the stderr warning for a plain-`http:` base URL (environment and
API-key cases skipped: no variable, no key) and P21 README links (a relative link must point at
a file `files` ships, since npmjs.com shows the README; anything else is an absolute GitHub URL),
and P23 the log on stderr (records with timestamp, level and topic; `--log-format text|jsonl`).
From the kit rollout 2026-10-21: P24 the input corpus (every text filter and token goes out
trimmed and in NFC or is refused; a blank, invisible, control or half character is refused on
both sides, shown escaped; every `get` id is refused unless it is digits; the list test has no
input here, as every list is numeric ids, checked in `validate.test.ts`; `kitParity` in
`apps/cli/test/helpers.ts` maps this repo's `parity` to the kit's shape), P25 the response
corpus (a number a double can't carry is a parse error; an empty answer too) and P26 `-o`
integrity (the built bin under `ulimit -f`: a cut write leaves the old file and nothing else; a
missing directory is refused before any request; `/dev/null`, a FIFO and `/dev/stdout` are
written in place; `--force` through a dangling link creates its target; a signal leaves no claim
and no temporary file; stdout redirected to a file and cut short exits 1).
From the fix round 2026-10-21: P27 big and odd answers (a lone surrogate or invalid bytes are
replaced with U+FFFD and reported with a WARN, never silent or fatal; a large flat answer prints
with `--compact` within a small heap; an answer full of DEL characters prints escaped within a
small heap, or, past V8's longest string, is an ERROR record of `output`; an answer in two
million one-byte chunks is read within a small heap, as the default transport joins small chunks
as they arrive).
From the security audit 2026-10-27 (reference `create-cli-template`): P28 hostile error answers
(a number with a long run of zeros and an error of unterminated control-string introducers are
handled in linear time; a 16 MB error message and millions of lone surrogate escapes stay within
a small heap, run with the built bin; the base URL's credentials are scrubbed from decoded server
text and from a redirect's Location; the 2xx-quote case is skipped, `quotedBody` undefined, as
this client quotes no server value), P29 base-URL credentials (a token userinfo is scrubbed, a
backslash or a scheme without `//` and the host is refused, requests go to the parsed host, the
redaction of stdout is linear and finds glued URLs), P30 output links (`--force` follows no other
user's link in a shared directory, an EACCES path isn't "exists", a stream is checked on its
descriptor; the adapter writes a `--csv` page, whose bytes are written as they came, and maps the
body's `files` onto this CliIO) and P31 the release pipeline (`release.yml` and `tools/sbom/` read
as text). P28's bin runs and `engine.test.ts`'s `scanNumbers` memory test start a process (30 s).
Tests must keep passing on Node 22/24/26 (`engines`: `>=22.12`, the floor of the pinned commander 15).

## CI / release

`.github/workflows/`: `ci.yml` (typecheck + build + test on Node 22/24/26, then pack each
published app (the CLI and the MCP server), check the pack left nothing behind, install it
globally with the registry out of reach and run its bins; its `interop` job runs the MCP server
against the official client), `images.yml` (build, smoke-test and scan both container images on
every push and weekly, see [Container image](#container-image)), `release.yml` (on a `v*` tag, made by `npm run bump`, in three jobs:
`pack`, read-only — verify the tag against `apps/cli/package.json`, changelog, test,
`npm pack --workspace apps/cli`, the tarball's and the notes' sha256 as job outputs; `sbom`,
read-only — the two CycloneDX SBOMs scoped to the `apps/cli` workspace, from the tool locked in
`tools/sbom/` (`npm ci --ignore-scripts --prefix tools/sbom`, never `npx`); `release`, the only
job with `contents: write` — checks the downloaded files against those digests and runs only
`gh release create`. To update the SBOM tool, change its version in `tools/sbom/package.json`
and run `npm install --package-lock-only --ignore-scripts` there; don't chain that install into
an npm script, as for `tools/docs`; the release also carries both apps' tarballs and SBOMs, both
image archives, their SBOMs, `SHA256SUMS` and signed provenance), `publish.yml` (manual
dispatch from the release tag: `gh workflow run publish.yml --ref vX.Y.Z`; publishes the
release's own files, both tarballs to npm via OIDC trusted publishing and both images to
ghcr.io, each checked first against the immutable release and the provenance `release.yml`
signed), `docs.yml` (website + TypeDoc
→ GitHub Pages, via the isolated `tools/docs/` toolchain). The npm tarball ships only `dist/src`, the bundled client and
commander + `LICENSING.md` + `CONTRIBUTING.md` (see `apps/cli/package.json` `files`; `prepack`
copies the documents in from the root); `skills/`, `.claude-plugin/`, tests and the spec are
excluded.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/fragdenstaat-mcp` (bin
`fragdenstaat-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. Names are resolved to what each endpoint takes: a jurisdiction (the list of 18) to its id, or its slug for the full-text request search; a category or classification (their `q` search) to its id for public bodies and to its exact name for requests; a tag (the autocomplete) to its exact spelling; a body to its id: by the autocomplete (names only, as parts), and when no name is the value exactly by the full-text search's other names (UBA, BMVg), before a single part-of-name hit is taken; a campaign (the list) to its id. A jurisdiction or campaign matches its exact name or slug, else a word of it from that word's start (Anhalt, "baden w"), never a part inside a word (Essen is not Hessen, Berg not Baden-Württemberg). A name that fits several is `ambiguous` (exact matches first), none is `empty` with what was searched. `findRequests` refuses the facets the full-text search ignores (status, tag, …) before any request; days that don't exist (2025-02-30) and ranges whose start is after their end (createdAfter after createdBefore, costsMin over costsMax), which the API answers with a 400 or with nothing, are refused before any request too; `getRequestOutcomes` counts with `limit=1` lists (total, resolved, each resolution), and counts that can't be true together (more resolved than in all, the resolutions adding up to more than the resolved: an upstream that dropped a filter) are an `FdsParseError`, never a rate over 100 % or a negative open count; `findDocuments` sends a tag as the site's slug (`slugOf`, Django's slugify: Videoüberwachung is videouberwachung) and answers the list's HTTP 400 for a slug the site lacks as `empty`, and reaches a campaign through its first 10 requests (all 10 counted on every call, so `total` is their documents on every page; a page past a request's first 50 documents reads on in it, up to `maxPages` pages); `findLaws` names the jurisdictions and a meta law's bundled laws (from its jurisdiction's laws, read whole, then the rest by id, at most `maxPages` lookups; a note names the ids left unnamed). Links from upstream are checked: a record's page or file (`url`, `siteUrl`, `fileUrl`) only as an https link on the platform's hosts (fragdenstaat.de, frag-den-staat.de and their subdomains; a path resolved against fragdenstaat.de), a body's own website only as http or https; anything else is null. Each takes `options.maxPages` (1–100, default 10): a list it reads whole (the jurisdictions and campaigns, also for searchReference) is read a page of 50 at a time until its total, at most that many pages, and a list cut there is said so (in the reason or a note). Every page read is checked (`checkedPage`): a row that isn't an object, or no rows where the total counts some past the offset, is an `FdsParseError`, never "nothing matched"; so is a record read by id that holds another id or lacks the fields of its kind (a request's title and status, a document's title, a body's, law's or category's name), never a blank record. Only the API's own 404 (its JSON `{"detail": …}`) makes a looked-up record `empty`; any other 404 (an HTML page, a wrong path) is thrown on as the error it is. Every answer keeps the requests it made, exactly as sent (`requestsOf(answer)`), for the result's `source`. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the eight tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence note (no single licence: CC0 request texts, authority answers presumed public domain, third-party rights in attachments, personal data), the hints (the deadline's and the size cap's advice name each option with the tools whose input schema has it, built from the schemas and checked by a test). `source` is `requestsOf` of the call's answer: one path, or several in braces. Every operation gets `{ maxPages }` from `--max-pages`. `getDocument` (a page's text) and `getRequest` (the request's text and summary, each message) pass texts whole up to `LONG_TEXT_LENGTH` (20000, their `maxFieldLength`). |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`FragDenStaatClient` as `Client`, `FdsError` as `ClientError`, `FdsNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL: the client's paths start with /api/v1. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) and the caller's cancellation, carried to every request through the limiter (the client's calls take no signal of their own), cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. FragDenStaat publishes no limit; the outcome tool's nine counting requests are the most a call makes. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../fragdenstaat-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the eight tools, the traps). The mock API is the client's `test/fds.ts` (`fdsApi`,
`fdsAnswer`): it answers every list, search, autocomplete and detail path, filtering the
recorded rows by the query as the API does (ids, exact names, exact tags, words in the name),
over live answers of 2026-11-19 cut to the fields the tools read: the 18 jurisdictions, the
Ministerium classification and the Umwelt category, the 18 campaigns, the Umweltbundesamt (875)
and five ministries of Mecklenburg-Vorpommern, the laws of Bayern, Hessen's HUIG, Munich's
Satzungen and the federal meta law with the laws it bundles, the resolved requests tagged
Videoüberwachung, a full-text search for Überwachungskameras, three requests to the UBA, request
373204 with its 8 messages, three UBA documents and document 890 with its pages. The stdio tests
start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job; it
has its own lockfile and is never installed by the workspace, release or publish runs; the calls
it makes and the mock's answers (one per path) are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24
(Debian 13, `nonroot`, uid 65532), so the image holds exactly the files npm users get. The base,
BuildKit, the test registry, skopeo (local runs only), syft and grype are pinned in
`pins.json`; bump them in the deps round. A Node or Debian security fix reaches the image only
through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `law list --jurisdiction 92` against the recorded laws of Bayern), `docker stop` within 5 s; for the MCP image stdio, HTTP, /healthz, a foreign Origin and the drain. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/fragdenstaat-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/fragdenstaat-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/fragdenstaat-cli` and `…/fragdenstaat-mcp` (with the run's
`GITHUB_TOKEN`), each checked first against the immutable release (`gh release verify-asset`)
and the provenance `release.yml` signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

## Website

The project website — <https://maschinenlesbar.org/fragdenstaat-cli/> in English and
<https://maschinenlesbar.org/fragdenstaat-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/fragdenstaat-cli/
```

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `fragdenstaat.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path (a server's text,
a value the user typed, an `-o` path), can split it, forge another one or steer the
terminal. Before that a lone surrogate (half a character, which jq rejects, stopping the
whole stream) becomes U+FFFD (`toWellFormed`), and a message longer than
`MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a code point and ends in
`… (N more characters)`. The areas are `cli` (usage errors, commander's messages and the help it shows
after one, unexpected errors), `api` (the API's answers: an error status, and a malformed
answer, an `FdsParseError`: bad JSON, the wrong shape, a number it can't carry exactly, an HTML
page answered with 200, an unknown charset; a WARN about text replaced with U+FFFD; and the notes on an empty name-filtered `request list` and on a full CSV
page), `http` (the connection, the cleartext warning) and
`output` (an answer nested too deeply or too large to print: `The answer is nested too deeply
to pretty-print[; try --compact].`, `The answer is too large (more than 536870888 characters of
JSON) to pretty-print[; try --compact].`, the hint only when `--compact` prints this very answer
on this runtime, probed; an answer whose escaped controls would pass V8's longest string,
`The answer is too large to print (N characters once its control characters are escaped).`,
measured before anything is built, and the escaping itself works in 64 Ki chunks;
`Wrote N bytes to …` — for stdout only once the write has succeeded:
`CliIO.outBinary` may return a promise that settles then, `false` after a failed write,
which leaves the note and the CSV page note out — and any failure to write the output: an `OutputError` for
the `-o` file, refusing to overwrite included, a stdout write error). Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, used only for the records of a parse error: the last
`--log-format` counts, so the usage error a repeated one is comes in that format, and the value of one of the program's own value options is
skipped, as commander reads it; a `preAction` hook then sets the format commander parsed,
so `--user-agent --log-format=jsonl` logs text), so commander's own usage errors are
records too: its `error: …` an ERROR of
`cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an INFO record
per line, and a command group run without its subcommand (or `help` with an unknown topic)
an ERROR "missing command: `fragdenstaat request <subcommand>`" before that help, so every
failed run has an ERROR record (`writeCommanderErr`). The log is built with the run's redaction,
which replaces a secret in the message before the record is formatted, so a secret is kept
out of the log in either format and the frame is never touched. Node's own process
warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of `fragdenstaat.cli` too: the
bin shim installs `installWarningLog`, which removes Node's default `warning` listener and
logs `(node) <name>: <message>` through `processLogger(argv)`. In `defaultIO` a record
waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and written,
in order, once it is gone, so with `2>&1 |` and a slow reader it never lands inside the
data. `CliDeps.now` makes the
timestamps testable. stdout carries data only. A stdout write error other than a closed
pipe (EBADF, EIO) is an ERROR record of `fragdenstaat.output` too, `Could not write to
stdout: …` (`handleOutputErrors`, which the bin shim installs outside any run with
`processLogger(argv)`: the format argv asks for, the run's redaction), and exits 1; a
reader that stops early (EPIPE, ENOTCONN) exits 0 quietly. Conformance test P23 checks all of this, and its
header and body are shared across the *-cli repos; its adapter carries `USAGE_EXIT = 1`,
this CLI's usage-error code, `OUTPUT_OPTION = "-o"`, and as `secretArgv` the password of a
base URL (this CLI takes no key).
