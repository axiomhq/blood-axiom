# blood-axiom

Send events and logs from [Blood](https://github.com/anomalyco/blood) programs to [Axiom](https://axiom.co). This is a port of the ingest part and the `slog` adapter of [axiomhq/axiom-go](https://github.com/axiomhq/axiom-go), Axiom's Go library.

**Blood's TLS and crypto code has not been audited.** Don't send secrets through it in production yet.

## Try it

You need Blood 0.0.22, an Axiom dataset, and an API token that may ingest into it.

1. Make a project: `blood new app && cd app`
2. Replace `package.blood` with this:

   ```blood
   Package {
       name: "app"
       deps: [
           Dep { name: "axiom", source: .Git { url: "https://github.com/axiomhq/blood-axiom.git", tag: "v0.1.2" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] },
           Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] },
       ]
       grants: [
           Grant { via: ["http", "schedule"], caps: [.Clock] },
           Grant { via: ["http", "tls"], caps: [.Fs] },
           Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] },
       ]
   }
   ```

3. Replace `main.blood` with this, with your dataset's name:

   ```blood
   namespace app

   @derive(std.Json)
   struct Visit { path: str, status: u64 }

   pub fn main() fails { std.sys.IoError, axiom.Error } {
       provide { http.Client.Host } {
           let client = axiom.Client.from_env()?
           let status = client.ingest_events("my-dataset", [
               Visit { path: "/", status: 200 },
               Visit { path: "/nope", status: 404 },
           ])?
           std.sys.Stdio.write_out("stored ${status.ingested}, refused ${status.failed}\n")?
       }
   }
   ```

4. Set `AXIOM_TOKEN` to your token.
5. Run it: `blood pkg lock && blood run app.main`

You should see:

```text
stored 2, refused 0
```

## Pick a call

| You have | Call |
|---|---|
| A list of events | `client.ingest_events(dataset, events)` |
| Logs from `std.Log` | `client.with_logs(dataset) { logs => ... }` |
| Events that keep coming | `client.ingest_channel(dataset, channel)` |
| JSON, NDJSON or CSV as bytes | `client.ingest(dataset, bytes, .Ndjson)` |

An event is any type with `@derive(std.Json)`, or a `std.json.Value` if its shape varies.

## Send your logs

Wrap your program in `with_logs`, and everything it logs through `std.Log` goes to Axiom:

```blood
namespace app

fn serve() needs { std.Log } {
    std.Log.info("listening", [.Uint("port", 8080)])
}

pub fn main() fails { axiom.Error } {
    provide { http.Client.Host } {
        let client = axiom.Client.from_env()?
        client.with_logs(axiom.dataset_from_env()?) { logs =>
            provide { std.Log.Null, axiom.Log(logs, .Info) } { serve() }
        }
    }
}
```

Set `AXIOM_DATASET` to your dataset's name. The event looks like this:

```json
{"port":8080,"_time":"2026-12-24T20:10:42.955424Z","level":"INFO","msg":"listening"}
```

- `.Info` is the lowest level that is sent.
- To log to stderr too, add `log.Stderr(log.Stderr.Config {})` from Blood's `log` package after `axiom.Log`.
- Logs leave once a second, or as soon as there are 10,000. The rest leaves when `with_logs` ends, also when your code fails. A crash loses what is still waiting.
- If 10,000 logs are waiting, logging waits too.
- Problems with sending show up on stderr, starting with `[AXIOM|LOG]`. After a failure, sending starts again a second later.
- If Axiom is down when your program ends, the last try can take 30 seconds.
- Spans aren't sent. With `log.Stderr` after `axiom.Log`, logs inside a span have its `trace_id` and `span_id`.

## Send events while your program works

`ingest_channel` sends a batch once it has 10,000 events or a second has passed. It returns after you close the channel, so run it in a task of its own:

```blood
let events: std.sync.Channel<Visit> = std.sync.Channel.new(10_000)
defer std.sync.Channel.release(move events)
scope {
    let sender = fork { client.ingest_channel("my-dataset", events)? }
    for path in ["/", "/about"] { let _ = events.try_send(Visit { path: path.clone(), status: 200 }) }
    events.close()
    match sender.join() {
        .Ok(status) => std.sys.Stdio.write_out("stored ${status.ingested}\n")?,
        .Err(e) => std.sys.Stdio.write_out("$e, lost ${e.lost}\n")?,
    }
}
```

`try_send` drops an event when the channel is full. `send` waits instead, which hangs if the sender has given up.

For smaller batches, pass a size as the third argument.

## Set the time and add labels

Put the time in a field called `_time`, or name another field. Axiom uses its own clock for events without one.

```blood
let labels: Map<str, std.json.Value> = Map.new()
labels.insert("region", .Str { value: "eu-west-1" })
let options = axiom.Options { timestamp_field: "at", event_labels: labels }
let status = client.ingest_events("my-dataset", events, options)?
```

## Configure it

| Variable | What it does |
|---|---|
| `AXIOM_TOKEN` | An API token (`xaat-`) or a personal token (`xapt-`) |
| `AXIOM_DATASET` | The dataset, if you call `axiom.dataset_from_env` |
| `AXIOM_ORG_ID` | Your organization, only for a personal token |
| `AXIOM_EDGE` | A regional domain, such as `eu-central-1.aws.edge.axiom.co`. Needs an API token |
| `AXIOM_EDGE_URL` | Like `AXIOM_EDGE`, but a whole URL |
| `AXIOM_URL` | Another API address |

To set them in code, pass an `axiom.Config` to `axiom.Client.new`.

## Handle errors

- Check `status.failed` even when a call succeeds. Axiom can store some events and refuse others, and `status.failures` says why.
- `error.kind` says what went wrong. For `.Limited`, `error.limit` says when you may send again.
- Without an answer, or after a 5xx, requests are retried for up to 10 seconds. If only the answer was lost, Axiom stores the events twice. Set `retry: false` in `axiom.Config` to avoid that.
- `ingest_channel` gives up after three failed sends in a row. Its error has the `status` so far and `lost`, the number of events it was holding.

## Speed

Time to encode, compress and hand over events, without a network:

| Events in a request | Blood | Go |
|---|---|---|
| 1 | 3.4 µs | 7.8 µs |
| 100 | 22 µs | 83 µs |
| 10,000 | 2.4 ms | 6.3 ms |

Sending 1,000,000 logs with two fields each to a local server takes 0.8 s, and 1.9 s with Go's `slog` adapter.

Measured on an Apple M4 with Blood 0.0.19 and Go 1.26.5. Blood's events were a struct here and Go's were maps, the only type that axiom-go takes.

## Coming from Go

Requests match axiom-go's, and so do its own error messages. These differ:

- Only ingest and logging are here. Queries, datasets, monitors and the rest of the API aren't.
- `ingest` takes bytes instead of a reader, and you compress them yourself.
- `ingest_channel` takes the batch size as an argument, because Blood's channels don't tell their capacity. After a failed send it never grows a batch past that size.
- A 429 without limit headers shows the server's message. Go prints `limitType(0) limit exceeded`.
- Certificate errors aren't retried.
- `with_logs` replaces the handler's `New` and `Close`. `std.Log` has no groups and doesn't know the source line, so neither is sent. A log's target is sent as `target`.
- Log times are in UTC.
- Messages on stderr say how many logs were lost. If a program ends within a second of a failed send, the waiting logs are still sent, which Go's adapter doesn't do.

## Run the tests

`blood test` needs no network and no token. `blood bench` runs the benchmarks.

## Credit and license

The design, the error messages and most of the tests come from axiomhq/axiom-go, at commit `fbb150b`. This is an experimental library, so report problems with it here.

It is MIT licensed. The license is in [LICENSE-axiom-go](LICENSE-axiom-go).
