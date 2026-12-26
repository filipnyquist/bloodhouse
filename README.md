<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="bloodhouse" width="560">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/filipnyquist/bloodhouse/actions/workflows/ci.yml"><img src="https://github.com/filipnyquist/bloodhouse/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/filipnyquist/bloodhouse?style=flat-square" alt="MIT license"></a>
  <a href="https://github.com/filipnyquist/bloodhouse/releases"><img src="https://img.shields.io/github/v/tag/filipnyquist/bloodhouse?sort=semver&style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Blood-0.0.22-d81b4a?style=flat-square" alt="Blood 0.0.22">
  <img src="https://img.shields.io/badge/ClickHouse-native%20TCP-0ea5e9?style=flat-square" alt="ClickHouse native protocol">
</p>

ClickHouse native protocol client for [Blood](https://github.com/anomalyco/blood) (`namespace clickhouse`).

> [!WARNING]
> **Blood's cryptography and TLS are early pre-alpha and unaudited. Do not use them in
> production.** TLS 1.3 (`clickhouses://`, `Config.secure = true`) uses `pkg/tls` and `pkg/tls.io`
> and always verifies the server certificate chain and host name against a `tls.TrustStore`.
> APIs will change.

ClickHouse native TCP protocol client (`namespace clickhouse`). Depends on `std`, `lz4`, `pool`,
`tls`, and `tls.io`. Host I/O flows through `std.sys.{Net, Dns, Poll, Clock, Random, TlsRoots}`.

## Features

- Native protocol handshake, authentication (plain password over TCP or TLS), `Ping`, `Cancel`,
  queries, and `INSERT` data blocks.
- Plain TCP (`clickhouse://`, default port `9000`) or TLS 1.3 from the first byte
  (`clickhouses://`, default port `9440`), using system trust roots or an explicit
  `tls.TrustStore`.
- Server-side query parameters for `{name:Type}` placeholders (`Conn.query_params`), quoted and
  escaped as ClickHouse expects, including arrays, dates, UUIDs, and `Nullable` values.
- Columnar block decoding into [[Value]] values with column metadata, accumulated `Progress`,
  and `ProfileInfo`. `INSERT` sends chunked blocks sized by `Config.insert_block_rows`, with
  prepared `Data` packets and sample-block type validation.
- Streaming queries (`query_each_block*`) deliver one decoded `Block` at a time with bounded
  memory and early-stop cancellation; streaming inserts (`insert_from*`) pull rows from a
  callback and send blocks incrementally.
- Typed value extraction (`FromValue`, `QueryResult.column_typed`, `Block.column_typed`,
  `Column.into_values`, `Value.into_type`, `Value.into_bytes`) for converting decoded columns
  into `u8`–`u64`, `i8`–`i64`, `f32`/`f64`, `bool`, `str`, `Option<T>`, `Vec<T>`, `std.json.Value`,
  and `Value`.
- `@derive(clickhouse.Row)` generates column-mapped, zero-clone row decoders for `Block`,
  `QueryResult`, `Conn.query_rows*`, and `Pool.query_rows*`, with `@clickhouse.Row(column: "...")`
  renames and `@clickhouse.Row(json: true)` typed JSON decoding for `std.Json` structs.
- ClickHouse `JSON`, `JSON(...)`, `Nullable(JSON)`, `Array(JSON)`, `Map(..., JSON)` and tuple
  fields decode to `Value.Json(str)` without re-parsing on read; inserts accept `Value.Json(...)`,
  JSON text in `Value.Str(...)`, or `Value.Null`; `Value.from_json`/`into_json` convert to and
  from `std.Json` types. Bare `JSON` inserts parse each row once on the client into typed
  per-path dynamic columns and send native V2 blocks (falling back to JSON-text blocks for
  mixed or unsupported shapes), and `SELECT` decodes native JSON blocks client-side instead of
  asking ClickHouse to render every value to text.
- A bounded, thread-safe connection pool (`Pool`, `PoolConfig`, `Lease`) over `pkg/pool` with
  LIFO reuse, warmup, acquire timeouts, checkout ping probing, idle/lifetime expiry, and TLS
  trust-store support.
- Server exceptions decoded into [[ServerError]] with ClickHouse error code, name, message,
  stack trace, and nested exceptions.
- Native protocol compression with LZ4 (`0x82`) and ZSTD (`0x90`): CityHash 1.0.2 128-bit
  checksums on framed blocks, up to 1 MiB uncompressed per outgoing frame; incoming frames of
  either method are decompressed transparently (including frames spanning block boundaries).
  `Conn.query`/`insert_rows` honor `Config.compression` (`None`, `Lz4`, or `Zstd`).

## Quick start

Add the package to a Blood project:

```sh
blood pkg add github:filipnyquist/bloodhouse@v0.8.11 --name clickhouse --caps Clock,Fs,Net,Random
```

The repository is `bloodhouse` while the package/namespace is `clickhouse`, so pass
`--name clickhouse`. The first run prints the `Dep` plus the `Grant` lines below; paste them
into `package.blood` (or write the manifest by hand) and run `blood pkg lock`:

```blood
Package {
    name: "demo"
    deps: [
        Dep {
            name: "clickhouse"
            source: .Git { url: "https://github.com/filipnyquist/bloodhouse.git", tag: "v0.8.11" }
            caps: [.Clock, .Fs, .Net, .Random]
        }
    ]
    grants: [
        Grant { via: ["clickhouse", "tls"], caps: [.Fs] }
        Grant { via: ["clickhouse", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Then run `blood pkg lock`.

```blood
namespace demo

pub fn latest(conn: clickhouse.Conn) -> Vec<Vec<clickhouse.Value>> fails { clickhouse.Error } {
    let res: clickhouse.QueryResult = conn.query(
        "SELECT id, name, score FROM users ORDER BY id LIMIT 10",
    )?
    res.rows()
}

pub fn main() fails { clickhouse.Error, std.sys.IoError } {
    provide { std.sys.Host } {
        let cfg: clickhouse.Config = clickhouse.Config.from_url(
            "clickhouse://blood:blood@127.0.0.1:9000/default",
        )?
        let conn: clickhouse.Conn = clickhouse.connect(cfg)?
        defer conn.close()
        conn.ping()?
        let rows: Vec<Vec<clickhouse.Value>> = latest(conn)?
        std.sys.Stdio.eprintln("rows: ${rows.len()}")
    }
}
```

## Configuration

```blood
let cfg = clickhouse.Config {
    host: "localhost"
    port: 0u16                  // 0 = 9000 plain / 9440 secure
    user: "default"
    password: ""
    database: "default"
    secure: false
    connect_timeout_ms: 10_000u64
    send_receive_timeout_ms: 0u64   // 0 = unlimited; set max_execution_time server-side
    insert_block_rows: 8192u64
    compression: clickhouse.Compression.None  // .None, .Lz4, or .Zstd
    settings: [clickhouse.Setting { name: "max_threads", value: "4" }]
}
```

`Config.from_url` accepts:

- `clickhouse://[user[:password]@]host[:port][/database][?query]`
- `clickhouses://...` (TLS; default port `9440`)
- Query parameters: `connect_timeout` (ms), `send_receive_timeout` (ms), `secure=true|false`,
  `compression=none|lz4|zstd`.

`Config.show` redacts `password` as `"<REDACTED>"`.

### TLS

`clickhouse.connect(cfg)` loads system roots via `tls.TrustStore.system()` when
`cfg.secure == true`. For a private CA or test certificate, pass roots explicitly:

```blood
let pem: Vec<u8> = std.sys.Fs.read("/etc/ssl/cert.pem")?
let roots: tls.TrustStore = tls.TrustStore.from_pem(pem.view_of())?
let conn = clickhouse.connect_with_roots(cfg, move roots)?
```

The host name in `Config.host` is verified against the certificate (DNS or IP SAN). An empty
trust store is rejected fail-closed. Configure ClickHouse with `<tcp_port_secure>9440` and an
`openSSL/server` certificate/key in `config.d`.

## Queries

### Buffered query

`Conn.query(sql)` returns a [[QueryResult]]:

- `columns: Vec<ColumnInfo>` — names and ClickHouse type strings from the header block.
- `blocks: Vec<Block>` — decoded data blocks; `Block.columns` holds `Column { name, type_name,
  data: Vec<Value> }` per column.
- `progress: Progress` — accumulated `rows`, `bytes`, `total_rows`, `written_rows`,
  `written_bytes`.
- `profile: ProfileInfo` — `rows`, `blocks`, `bytes`, limit fields.

Helpers: `QueryResult.rows_len()`, `QueryResult.rows()` (row-major `Vec<Vec<Value>>`),
`QueryResult.column_index(name)`, `Block.rows_len()`, `Block.row(i)`,
`Block.column_index(name)`.

`Conn.query_with_settings(sql, settings)` adds per-query settings (they override `Config.settings`
entries with the same name).

### Streaming query

`Conn.query_each_block(sql, on_block)` decodes and hands each data block to `on_block` as it
arrives instead of buffering the whole result. The callback receives a borrowed [[Block]] and
returns `true` to continue or `false` to cancel:

```blood
let seen: u64 = 0u64
let summary: clickhouse.QuerySummary = conn.query_each_block(
    "SELECT id, name FROM events LIMIT 100000",
    |b: clickhouse.Block| -> bool {
        for row in b.rows() {
            seen += 1u64
        }
        seen < 50_000u64
    },
)?
// summary: columns, blocks, rows (delivered), progress, profile, stopped_early
```

Returning `false` sends a protocol `Cancel`, drains the remaining packets to
`EndOfStream`, and leaves the connection usable for the next query; `stopped_early` is `true`
and `blocks`/`rows` count only blocks delivered to the callback. Variants:
`query_each_block_with_settings`, `query_each_block_params`, and
`query_each_block_params_with_settings`. Block memory is bounded by one server block.

### Server-side parameters

Write `{name:Type}` in the SQL and bind [[QueryParam]] values; they are sent in the parameters
section of the `Query` packet and never pasted into the SQL text:

```blood
let res = conn.query_params(
    "SELECT * FROM users WHERE id = {id:UInt64} AND name = {name:String} AND tags = {tags:Array(String)}",
    [
        clickhouse.QueryParam { name: "id", value: clickhouse.Value.UInt(42) },
        clickhouse.QueryParam { name: "name", value: clickhouse.Value.Str("ada") },
        clickhouse.QueryParam { name: "tags", value: clickhouse.Value.Array([clickhouse.Value.Str("a"), clickhouse.Value.Str("b")]) },
    ],
)?
```

`Conn.query_params_with_settings(sql, settings, params)` combines both. Supported parameter
values: `Null`, `UInt`, `Int`, `Float`, `Bool`, `Str`, `Bytes`, `Json`, `Date`, `DateTime`,
`DateTime64` (raw ticks), `Uuid`, `Json`, `Array`, `Tuple`. `DateTime` parameters format as UTC
`YYYY-MM-DD HH:MM:SS`. `Json` and `Array(JSON)` parameters are supported; ClickHouse 26.12
rejects a `NULL` value for a `Nullable(JSON)` parameter itself (`\N`/`NULL` fail in its JSON
parameter parser).

### Statements

`Conn.execute(sql)` runs a statement through the same result loop and returns its
`QueryResult` (useful for `CREATE`, `DROP`, `TRUNCATE`, `ALTER`, or `INSERT ... SELECT`).
`Conn.ping()` checks liveness; `Conn.cancel()` sends a protocol `Cancel` packet for an in-flight
query. A server `Exception` packet is terminal for the query (ClickHouse does not send
`EndOfStream` after it); the client fails fast with `Error.Server` and marks the connection
closed rather than guessing whether the server kept it in sync. 

## Inserts

`Conn.insert_rows(sql, rows)` sends rows using the native block protocol. The server's sample
block supplies column names and types; each row is a `Vec<Value>` in the `INSERT` column order.
Rows are encoded into blocks of `Config.insert_block_rows` and sent as `Data` packets, followed
by the terminating empty block. Returns the number of inserted rows.

```blood
let rows: Vec<Vec<clickhouse.Value>> = [
    [Value.UInt(1), Value.Str("alpha"), Value.Float(1.5), Value.DateTime(1_700_000_000)],
    [Value.UInt(2), Value.Str("beta"), Value.Float(2.25), Value.DateTime(1_700_000_060)],
]
let n: u64 = conn.insert_rows(
    "INSERT INTO events (id, name, score, ts) VALUES",
    rows,
)?
```

`Conn.insert_rows_params(sql, params, rows)` supports `{name:Type}` parameters in the `INSERT`
query text (for example a target table name or expression). With protocol revision `>= 54456`,
the client drains the server's `ProfileEvents` packet after each block.

### Streaming insert

`Conn.insert_from(sql, next_row)` pulls rows lazily from a zero-argument closure returning
`Option<Vec<Value>>` until it returns `None`, batching `Config.insert_block_rows` rows per
`Data` block so memory stays constant:

```blood
let next_id: u64 = 0u64
let total: u64 = 1_000_000u64
let inserted: u64 = conn.insert_from(
    "INSERT INTO events (id, name) VALUES",
    || -> Option<Vec<Value>> {
        if next_id >= total { return Option.None }
        let row: Vec<clickhouse.Value> = Vec.with_capacity<clickhouse.Value>(2u64)
        row.push(clickhouse.Value.UInt(next_id))
        row.push(clickhouse.Value.Str("event"))
        next_id += 1u64
        Option.Some(move row)
    },
)?
```

`insert_from_params` supports `{name:Type}` parameters in the `INSERT` query text.

For columnar producers, `Conn.insert_columns_from(sql, next_chunk)` takes a callback returning
`Option<Vec<Vec<Value>>>`: one `Vec<Value>` per column (in the `INSERT` column order) with equal
row counts. Values are moved straight into the outgoing `Block` with no row transposition or
per-row allocation; `insert_columns_from_params` supports `{name:Type}` parameters.

Any error after an `INSERT` query has started (row-length/encoding mismatch, server exception,
protocol or I/O error) marks the connection closed so it is never reused mid-stream; the pool
discards closed connections automatically on release.

### Typed column extraction

Instead of matching `Value` variants by hand, convert a column directly into a typed `Vec`:

```blood
let ids: Vec<u64> = conn.query("SELECT id FROM items ORDER BY id")?.column_typed<u64>("id")?
let labels: Vec<str> = block.column_typed<str>("name")?
let maybe: Vec<Option<u64>> = ...
```

- `QueryResult.column_typed<T>(name)` consumes the result and concatenates column `name` from
  every block; `Block.column_typed<T>(name)` does one block; `Column.into_values<T>()` consumes
  one column.
- `FromValue` is implemented for `u8`–`u64`, `i8`–`i64`, `f32`/`f64`, `bool`, `str`,
  `Option<T>`, `Vec<T>` (ClickHouse `Array`), and `Value` itself, with range checks (`u8`,
  `i32`, …) and clear `Error.TypeMismatch` errors.
- `Value.into_type<T>()` converts one value; `Value.into_bytes()` returns raw bytes for
  String/Bytes columns. `Vec<u8>` as a `FromValue` target means `Array(UInt8)`; use
  `Value.into_bytes()` for a ClickHouse `String`.

### Row derive

`@derive(clickhouse.Row)` decodes typed structs straight from columns, moving string, array, and
JSON values without cloning:

```blood
@derive(std.Json)
pub struct Profile {
    pub name: str
    pub age: u64
}

@derive(clickhouse.Row)
pub struct User {
    pub id: u64
    @clickhouse.Row(column: "user_name") pub name: str
    pub score: Option<f64>
    pub tags: Vec<str>
    @clickhouse.Row(json: true) pub profile: Profile
    pub raw_json: str
}

let users: Vec<User> = conn.query_rows<User>(
    "SELECT id, user_name, score, tags, profile, raw_json FROM users ORDER BY id",
)?
```

Fields decode through `FromValue` (`u8`–`u64`, `i8`–`i64`, `f32`/`f64`, `bool`, `str`,
`Option<T>`, `Vec<T>`, `std.json.Value`, `Value`, and your own `FromValue` impls). Extra result
columns are ignored; missing or duplicate requested columns and length mismatches fail with
`Error.TypeMismatch`. `@clickhouse.Row(column: "...")` maps a field to a different column name,
and `@clickhouse.Row(json: true)` decodes JSON text through `std.json.decode` into any type that
implements `std.Json`. A `@clickhouse.Row(json: true)` field of type `Option<T>` maps a `Nullable(JSON)`
`NULL` to `Option.None` and a JSON object to `Option.Some`. `Block.rows_typed<T>()` and
`QueryResult.rows_typed<T>()` are the underlying helpers; `Conn.query_rows_params` and pooled
`Pool.query_rows*` are also available. For bounded-memory streaming use
`Conn.query_each_row<T>(sql, on_row)` / `Pool.query_each_row<T>(...)` (with `*_params` and `*_with_settings`), which
decode each block’s rows and hand each row to `on_row` without retaining the whole result.
`ToValue` and `insert_rows_typed<T: Row>` / `Pool.insert_rows_typed<T>(...)` (plus `*_params`)
encode derived-row records back into insert blocks (JSON-attributed fields use `std.Json` encoding).
`Conn.stats()` returns `ConnStats` counters for native/text JSON reads and writes.

### JSON columns

`JSON` and `JSON(...)` columns decode to `Value.Json(str)` holding the server's compact UTF-8
JSON text, with no DOM parse or extra allocation on the hot path. The connector automatically
sends `output_format_native_write_json_as_string=1` on ClickHouse 24.8+, which makes native
`JSON` columns use the string representation on the wire in both directions (including
`Nullable(JSON)`, `Array(JSON)`, `Map(..., JSON)` and tuple fields).

```blood
let rows = conn.insert_rows(
    "INSERT INTO events (id, payload) VALUES",
    [[Value.UInt(1), Value.from_json(Profile { name: "ada", age: 36 })]],
)?
let payloads: Vec<std.json.Value> = conn.query("SELECT payload FROM events")?
    .column_typed<std.json.Value>("payload")?
let raw: Vec<Value> = conn.query("SELECT payload FROM events")?.column_typed<Value>("payload")?
let profile: Profile = raw[0u64].clone().into_json<Profile>()?
```

- Decode a `Value.Json` as `std.json.Value` via `FromValue`/`column_typed`/a `Row` field, or as
  any `std.Json` type with `value.into_json<T>()`.
- Build insert values from any `std.Json` type with `Value.from_json(x)`. `Value.Str` JSON text
  and `Value.Null` (`{}`) are also accepted for `JSON` columns.
- `@clickhouse.Row(json: true)` fields decode a JSON column directly into a `std.Json` struct
  (or `Option<T>` for `Nullable(JSON)`); plain `str` fields receive the raw JSON text.
- `SELECT` reads native JSON blocks (Object V1/V2, typed and dynamic paths, shared data and
  nested containers) and rebuilds compact JSON text client-side; `output_format_native_write_json_as_string=1`
  is still understood if a caller sets it explicitly.
- The client JSON parser caps nesting at 128 levels and rejects malformed JSON text with
  `Error.TypeMismatch` before sending; mixed/nested insert shapes transparently use JSON-text
  blocks.

## Values and supported types

| ClickHouse type(s) | Decoded `Value` | Encoding accepts |
|---|---|---|
| `UInt8`/`16`/`32`/`64` | `UInt(u64)` | `UInt`, `Int` (non-negative), `Bool` |
| `Int8`/`16`/`32`/`64` | `Int(i64)` | `Int`, `UInt` (in range), `Bool` |
| `Float32`/`Float64`/`BFloat16` | `Float(f64)` | `Float`, `UInt`, `Int` |
| `Bool` | `Bool(bool)` | `Bool`, `UInt`, `Int` |
| `String` | `Str(str)` if valid UTF-8, else `Bytes(Vec<u8>)` | `Str`, `Bytes` |
| `FixedString(N)` | `Bytes(Vec<u8>)` (raw N bytes, padding kept) | `Str`, `Bytes` (zero-padded) |
| `Date`, `Date32` | `Date(i32)` days since 1970-01-01 | `Date`, `UInt`, `Int` |
| `DateTime` | `DateTime(i64)` unix seconds | `DateTime`, `Int`, `UInt` |
| `DateTime64(S)` | `DateTime64(i64)` raw ticks | `DateTime64`, `DateTime` (scaled), `Int` |
| `UUID` | `Uuid([u8; 16])` big-endian bytes | `Uuid`, `Str` |
| `Enum8`, `Enum16` | `Str(name)` | `Str(name)`, `Int`, `UInt` |
| `IPv4` | `Str("a.b.c.d")` | `Str`, `UInt`, `Int` |
| `IPv6` | `Bytes(Vec<u8>)` (16 bytes) | `Str`, `Bytes` |
| `Nullable(T)` | `Null` or inner value | `Null` or inner value |
| `Array(T)` | `Array(Vec<Value>)` | `Array` |
| `Tuple(T1, T2, ...)` | `Tuple(Vec<Value>)` | `Tuple` |
| `Map(K, V)` | `Map(Vec<(Value, Value)>)` | `Map` |
| `LowCardinality(T)` | inner value type | inner value type (dictionary-encoded) |
| `LowCardinality(Nullable(T))` | `Null` or inner value | `Null` or inner value |
| `SimpleAggregateFunction(f, T)` | inner `T` | inner `T` |
| `Decimal(P, S)`, `Decimal32/64/128/256/512(S)` | `Decimal(str)` with exactly `S` fractional digits | `Decimal`, `Str`, `Int`, `UInt` |
| `Int128`/`UInt128`, `Int256`/`UInt256`, `Int512`/`UInt512` | `BigInt(str)` decimal | `BigInt`, `Str`, `Int`, `UInt` |
| `JSON`, `JSON(...)` | `Json(str)` compact UTF-8 JSON text | `Json`, `Str` (JSON text), `Null` (`{}`) |
| `Nothing`, `Null` | `Null` (one zero byte per value on the wire) | any value (writes zero) |
| `IntervalYear`…`IntervalNanosecond` | `Int(i64)` | `Int`, `UInt` |

`Value` implements `std.Show` and `std.Eq` (bitwise float equality, deep structural equality).
Type strings are parsed by `parse_type_name` into [[TypeSpec]]; unsupported types fail with
`Error.UnsupportedType(type_name)` rather than silently mis-decoding.

`Decimal(P, S)` maps to 4 bytes for `P <= 9`, 8 bytes for `P <= 18`, 16 bytes for `P <= 38`,
32 bytes for `P <= 76`, and 64 bytes for `P <= 153` (also `Decimal512(S)`). Decimal strings are
parsed and formatted with exact fixed-width big-integer arithmetic; decimal columns are signed.

Not yet supported: legacy `Object('json')`, `LowCardinality(JSON)`, `Dynamic`, `Variant`,
`AggregateFunction`, `Nested` (ClickHouse flattens it into separate array columns), and
custom/sparse serialization.

## Errors

`Error` variants: `Config`, `Io`, `Tls`, `Protocol`, `Server(ServerError)`, `Closed`, `Busy`,
`Timeout`, `UnsupportedType`, `TypeMismatch`, `Unsupported`, `Compression`. A server exception is
terminal for that query: the client fails fast with `Error.Server` and marks the connection
closed (ClickHouse sends no `EndOfStream` after an exception).

`ServerError` carries `code: i32`, `name`, `message`, `stack_trace`, and `nested`.
`ServerError.is_auth()` and `ServerError.is_timeout()` are convenience checks. A server
`Exception` packet is drained to `EndOfStream` before returning `Error.Server`, keeping the
connection usable when the server does not close it.

## Connection pool

`Conn` is linear and owns one socket. `Pool` wraps a bounded `pkg/pool` pool of connections and
is shareable across tasks:

```blood
let pc: clickhouse.PoolConfig = clickhouse.PoolConfig.from_url(
    "clickhouse://blood:blood@127.0.0.1:9000/default?compression=lz4",
)?
pc.max_size = 16u64
pc.min_idle = 4u64
pc.acquire_timeout_ms = 2_000u64
pc.test_on_checkout = true

let pool: clickhouse.Pool = clickhouse.Pool.open(pc)?
defer pool.close()

let warmed: u64 = pool.warmup()?           // pre-open min_idle connections
let lease: clickhouse.Lease = pool.acquire()?
defer pool.release(move lease)             // or pool.discard(move lease)
let rows = lease.conn.query("SELECT 1")?
```

- **Pooled convenience methods** (acquire, run, return in one call):
  `Pool.query`, `Pool.query_with_settings`, `Pool.query_params`,
  `Pool.query_params_with_settings`, `Pool.execute`, `Pool.ping`, `Pool.query_each_block*`,
  `Pool.insert_rows*`, `Pool.insert_from*`, and `Pool.insert_columns_from*`. A closed/errored
  connection is closed and its slot discarded automatically by the pool release path.
- `PoolConfig { config, max_size, min_idle, idle_ttl_ns, max_lifetime_ns, acquire_timeout_ms,
  test_on_checkout }`; `PoolConfig.from_url`, `Pool.open`, `Pool.open_url`,
  `Pool.open_with_roots`, `Pool.open_url_with_roots` (explicit TLS `tls.TrustStore`).
- `Pool.acquire` waits up to `acquire_timeout_ms` for a permit and returns a linear `Lease {
  conn }`. `acquire_timeout_ms == 0` fails immediately with `Error.Busy`; a timed-out wait
  fails with `Error.Timeout`.
- `Pool.release` returns a healthy connection to the idle stack (LIFO) or closes it if it is
  closed or past `max_lifetime_ns`; `Pool.discard` always closes it. `test_on_checkout` pings
  reused connections and replaces failures automatically.
- `Pool.warmup` pre-opens up to `min_idle`; `Pool.stats` returns `pool.Stats`
  (`idle`, `in_use`, `max_size`, `hits`, `misses`, `evicted_idle`, `evicted_lifetime`,
  `invalidated`, `rejected_full`).
- `Pool.close` consumes the handle and closes idle/retired connections; outstanding leases must
  be released/discarded first (closing traps if another pool handle still shares the state).
  `Conn.close` consumes a standalone connection.

## Tests

```sh
blood check
blood lint
blood test
```

Unit tests (URL parsing, varints, type parsing, UUID, parameter formatting) need no server.
Live tests run when `CLICKHOUSE_TEST_URL` is set; the TLS test additionally needs
`CLICKHOUSE_TEST_TLS_URL` and `CLICKHOUSE_TEST_CA`:

```sh
# Plain server on 127.0.0.1:19000 (user/password blood/blood)
CLICKHOUSE_TEST_URL='clickhouse://blood:blood@127.0.0.1:19000/default' \
blood test

# TLS server on localhost:19440 with a self-signed CA
CLICKHOUSE_TEST_URL='clickhouse://blood:blood@127.0.0.1:19000/default' \
CLICKHOUSE_TEST_TLS_URL='clickhouses://blood:blood@localhost:19440/default' \
CLICKHOUSE_TEST_CA=/path/to/ca.crt \
blood test
```

The live tests create `blood_ch_types`, `blood_ch_bigtypes`, `blood_ch_json`, `blood_ch_json_native`, `blood_comp_test`,
`blood_stream_test`, `blood_stream_ins` and `blood_skip_types`; exercise every supported type
(including Decimals, 128/256-bit integers, Nothing, Interval and nested JSON) through `INSERT`
and `SELECT`; check query parameters (including JSON) and `@derive(clickhouse.Row)` queries;
test LZ4/ZSTD compression round-trips (including multi-frame blocks); test streaming queries
with early cancel (including compressed skip-drain across all column types), row and columnar
callback-driven inserts, insert error isolation, server exception handling, typed value
extraction, ZSTD server-to-client frame decoding, and pooling (warmup, reuse, capacity timeout,
discard, concurrent forked users, TLS pools, and pooled convenience methods).

## Performance

Measured against ClickHouse 26.12 in Docker on a shared 28-core Linux host, `ENGINE = Memory`
table `(id UInt64, name String, score Float64, ts DateTime)`, 200,000 rows, 4 columns, one
connection:

| Operation | `Compression.None` | `Compression.Lz4` | `Compression.Zstd` |
|---|---|---|---|
| `INSERT` 200,000 rows (25 blocks of 8,192) | 47 ms (~4.20M rows/s) | 52 ms (~3.80M rows/s) | 163 ms (~1.22M rows/s) |
| `SELECT` 200,000 rows × 4 cols (`ORDER BY id`) | 17 ms (~11.7M rows/s) | 32 ms (~6.15M rows/s) | 33 ms (~5.95M rows/s) |
| `SELECT 1, 'hello'` (single connection) | ~399 µs/query | — | — |

Over loopback after the read-prefetch optimization, uncompressed transfers are faster because
wire bytes are cheap and compression adds CPU; over real networks LZ4/ZSTD reduce bandwidth. The
default stays `Compression.None`; enable `.Lz4`/`.Zstd` or `compression=lz4` for bandwidth-bound
links.

### JSON

Measured against the same ClickHouse 26.12 instance with a release build (`blood test --release`),
a `(id UInt64, payload JSON)` Memory table, 200,000 rows of a 113-byte nested payload (`uid`,
`event`, `price`, `tags`, `meta`; 22.7 MB payload total), best of 3 runs, uncompressed:

| Operation (200,000 rows) | `JSON` column | `String` column (same bytes) |
|---|---|---|
| `INSERT` | **82 ms** (~2.4M rows/s, ~264 MiB/s payload) | 21 ms (~9.5M rows/s) |
| `SELECT` buffered (`ORDER BY id`) | **56 ms** (~3.6M rows/s, ~404 MiB/s payload) | 11 ms (~18M rows/s) |

`INSERT` uses the native typed-path encoder: the client parses each row once, groups values into
per-path typed dynamic columns (`String`, `Int64`, `UInt64`, `Float64`, `Bool`,
`Array(Nullable(T))`) and writes an `ObjectSerializationVersion::V2` block, eliminating
ClickHouse's per-row JSON text deserializer. That cuts JSON insert time from ~182 ms with the
JSON-text wire fallback to ~82 ms (~2.2x); blocks containing mixed types, nested arrays/objects, or
other unsupported shapes transparently fall back to JSON-text blocks. Debug builds (`blood test`
without `--release`) spend substantially more CPU in the client parser; set
`Config.json_native = false` (or `cfg.json_native = false`) to use JSON-text blocks instead
when client parser CPU matters more than server parsing.

`SELECT` reads native binary JSON blocks and rebuilds JSON text on the client (a block-level
path tree and zero-copy value emitter), avoiding ClickHouse's single-threaded JSON-to-text
serialization: ~56 ms versus ~107 ms with the earlier text-read path (~48% faster) and ~120 ms
for the server's own `toString(payload)` path. Typed JSON paths render Date/DateTime/UUID/Decimal
values and shared-variant blobs properly instead of dropping typed date/time values.

### Pool and streaming

Pool acquire/release overhead (no query) and pooled `SELECT 1` throughput:

| Workload | Throughput | Wall time/op |
|---|---|---|
| `Pool.acquire` + `release` (no probe, 16 tasks) | ~484k ops/s | ~2.1 µs |
| `Pool.acquire` + `release` (`test_on_checkout = true`) | ~259k ops/s | ~3.9 µs |
| Pooled `SELECT 1` (pool 16, 16 tasks) | ~25.6k queries/s | ~39 µs |

Streaming query/insert, 300,000 rows × 3 columns (`UInt64`, `String`, `Float64`) or
`SELECT number FROM numbers(1000000)`:

| Operation | Result | Allocations |
|---|---|---|
| Buffered `query` (300k rows × 3) | 26 ms (~11.3M rows/s) | 138 allocs, 28.8 MB |
| `query_each_block` columnar callback (300k × 3) | 22 ms (~13.1M rows/s) | 136 allocs, 28.8 MB |
| Streaming 1M `UInt64` rows columnar | 14 ms (~68.3M rows/s) | — |
| Early cancel of 1M-row query after first 1,000-row block | drains 999 blocks in ~5 ms | 1 block delivered |
| `insert_rows` 300k rows × 3 | ~43–52 ms (~5.7–6.9M rows/s) | 1,490 allocs, 29.0 MB |
| `insert_from` callback 300k rows × 3 | ~66–94 ms (~3.2–4.5M rows/s) | ~301.5k allocs, 61.0 MB (callback row Vecs) |

Optimizations from the benchmark rounds:

- **Buffered read prefetch:** `conn_need`/`raw_need` now request at least 64 KiB per `recv`
  instead of the exact next field size, eliminating one tiny read syscall per scalar value. This
  was the dominant bottleneck: 1M-row streaming scans went from ~407 ms to **~14 ms**, 300k × 3
  buffered queries from ~529 ms to **~26 ms**, single-connection small queries from ~615 µs to
  **~399 µs**, early-cancel drain from ~15 ms to **~5 ms**, and `insert_from` from ~94 ms to
  **~66 ms**.
- **Single-allocation String decoding:** `read_string_value` turns the receive-buffer view
  directly into an owned `str` (or `Bytes` on invalid UTF-8) instead of copying through a
  temporary `Vec<u8>`. For 300k short strings, decoding allocations dropped from ~300,256 to
  ~136 and allocated bytes from ~38.4 MB to ~28.8 MB.
- **Zero-intermediate String encoding:** `encode_column` writes `.Str` values straight into the
  packet buffer via `put_str` instead of building a temporary `Vec<u8>`; Decimal/BigInt/Enum
  encoding matches borrowed values instead of cloning. `insert_rows` 300k rows dropped from
  ~301k allocations / ~73 ms to ~1.5k allocations / ~46 ms.
- **Move-transposed streaming inserts:** `insert_from` moves each callback row's values
  directly into per-column buffers (no row chunk storage or per-cell clone); columnar
  `insert_columns_from` skips row transposition entirely.
- **Cancel skip-drain:** after a streaming callback returns `false`, `Conn` sends `Cancel` and
  skips remaining `Data` blocks by walking their wire layout (`skip_block`/`skip_column`)
  without decoding values; compressed blocks are skipped through the decompression path. A
  1M-row query cancelled after one 1,000-row block drains in ~5 ms and the connection remains
  reusable, including across compressed frames and all supported column types.

The client decodes every cell into an owned `Value`; for large scans prefer
`query_each_block` with column access (`b.columns[i].data`) to avoid per-row allocation, and
bound buffered `QueryResult` scans with `LIMIT`/filters.

### Compression internals

Each compressed frame on the wire is:

```
CityHash128(frame)[low64 LE, high64 LE]  (16 bytes)
method byte                              (0x82 LZ4, 0x90 ZSTD)
size_with_header                         (u32 LE, = 9 + payload.len)
uncompressed_size                        (u32 LE)
payload
```

`cityhash.blood` implements CityHash 1.0.2 (validated against the upstream C++ implementation),
`compression.blood` frames payloads with `pkg/lz4` raw blocks or `std.compress.zstd` frames, and
`bigint.blood` provides the fixed-width decimal/int serialization used by Decimals and
128/256-bit integers.

## License

MIT © 2026 Filip Nyquist. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
(CityHash 1.0.2 and Blood).
