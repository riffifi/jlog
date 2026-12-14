# jlog 0.2.0

A source-only structured logging library for Ject 1.0. It writes one JSON
record per line, supports contextual loggers and configurable sinks, and
redacts fields before encoding. It needs no Cargo or native plugins.

```sh
ject add jlog --git https://github.com/riffifi/jlog --branch main
ject install --locked
```

```ject
import "jlog" as log

let app = log.create(min_level="info", fields={service: "example"})
let request = log.child(app, {request_id: "r1", route: "/example"})
log.info(request, "request received", {headers: {Authorization: "dummy"}})
```

An event has `timestamp` (non-negative integer Unix seconds), `level`,
`message`, and `fields`. Context and per-event fields are nested under
`fields` so they cannot overwrite event metadata. Event fields override
parent and child fields with the same exact top-level key. Callbacks and
context are synchronous. Use `write_lazy` to skip expensive field construction
for filtered events.

## API

| Function | What it does |
| --- | --- |
| `create(min_level="info", fields={}, redact_keys=[...], sink=nil, clock=nil)` | Creates a logger. Pass a function accepting one JSON string for a custom sink, or use the default stdout sink. An optional zero-argument clock returns integer Unix seconds. |
| `child(logger, fields)` | Produces a logger with extra context, the same filter, sink, clock, and redaction rules. |
| `enabled(logger, level)` | Checks whether the logger accepts a level. |
| `write(logger, level, message, fields={})` | Emits an event if enabled and returns true; a filtered event returns false and does not call the clock or sink. |
| `write_lazy(logger, level, message, make_fields)` | Like `write`, but calls a zero-argument function to build the event fields only when the level is enabled. |
| `trace/debug/info/warn/error/fatal(logger, message, fields={})` | Convenience functions around `write`. A fatal log does not exit the application. |
| `file_sink(path)` | Returns a function that appends each event and a newline to a local file. |

The levels, in ascending order, are `trace`, `debug`, `info`, `warn`,
`error`, and `fatal`. Set `min_level="off"` to emit nothing. Use lowercase
level strings. A custom sink receives the JSON string **without** its
trailing newline: append one when writing to a file or stream. Sink errors
propagate. There is no buffering, rotation, or coordination across processes.

Field names match the redaction list case-insensitively at every nested
object, including objects inside arrays. By default the list is
`password`, `token`, `secret`, `authorization`, `cookie`, and `api_key`.
Passing `redact_keys` **replaces** the default list. Matched values become
`"[REDACTED]"` without traversal. Other fields must contain JSON values
and cannot contain non-finite floats or nesting deeper than 32 levels.

Redaction matches **field names**, not substrings or message text. Do not
put credentials in the event message, object keys, or unmarked fields.
Use a limit at the log destination to manage disk use.

## Lazy fields

```ject
log.write_lazy(request, "debug", "response received", fn() -> {bytes: len(response_body)})
```

A filtered event returns `false` without calling the factory, clock, or sink.
For an enabled event the factory runs once, before the clock and sink, and
must return an object. Its fields get the same validation, context merging,
and redaction as ordinary events. If it throws or returns invalid fields,
the error propagates without emitting an event.

## Run

```sh
ject check
ject test
ject examples/request.ject
```
