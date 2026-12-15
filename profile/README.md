<h1 align="center">getwtp</h1>

<p align="center">
  <b>Wayfarer Transport Protocol.</b><br />
  A web proxy built from scratch, protocol first.
</p>

<p align="center">
  <a href="https://github.com/getwtp/wayfarer/actions/workflows/ci.yml"><img src="https://github.com/getwtp/wayfarer/actions/workflows/ci.yml/badge.svg?branch=main" alt="wayfarer CI" /></a>
  <a href="https://github.com/getwtp/translator/actions/workflows/ci.yml"><img src="https://github.com/getwtp/translator/actions/workflows/ci.yml/badge.svg?branch=main" alt="translator CI" /></a>
  <a href="https://github.com/getwtp/http/actions/workflows/ci.yml"><img src="https://github.com/getwtp/http/actions/workflows/ci.yml/badge.svg?branch=main" alt="http CI" /></a>
  <a href="https://github.com/getwtp/wtls/actions/workflows/ci.yml"><img src="https://github.com/getwtp/wtls/actions/workflows/ci.yml/badge.svg?branch=main" alt="wtls CI" /></a>
  <a href="https://github.com/getwtp/rewriter/actions/workflows/ci.yml"><img src="https://github.com/getwtp/rewriter/actions/workflows/ci.yml/badge.svg?branch=main" alt="rewriter CI" /></a>
  <a href="https://github.com/getwtp/wayfarer-webssh/actions/workflows/ci.yml"><img src="https://github.com/getwtp/wayfarer-webssh/actions/workflows/ci.yml/badge.svg?branch=main" alt="wayfarer-webssh CI" /></a>
</p>

---

A browser page cannot open a TCP socket. That one restriction is why web proxies exist: without
a socket, a page cannot talk to a server that sends no CORS headers, and it cannot do its own TLS.
Wayfarer gives a program a working socket anyway, by moving the socket to a server and carrying
the stream over the one thing a page *can* open — a WebSocket.

Most proxies are a proxy glued to a transport somebody else wrote. Here the transport is the
product. **WTP** carries TCP streams over a single WebSocket, with its own handshake, credit
based flow control, error codes and `GOAWAY`. HTTP/1.1 and TLS live above it, in the client.
The relay opens a TCP connection, forwards bytes, and parses nothing.

The wire is normative prose plus golden vectors. Neither implementation is the spec: the Rust core
and the Node relay both pass [`spec/vectors.json`](https://github.com/getwtp/wayfarer/blob/main/spec/vectors.json),
and CI fails on every push if a crate's vendored copy drifts from it.

```mermaid
flowchart LR
  app["proxy app<br/>HTTP and TLS live here, in the client"] -->|"waf_* C ABI<br/>or the JS face over it"| t["translator<br/>Rust → WASM"]
  t -->|"WTP frames, one WebSocket"| relay["relay<br/>Node or Cloudflare Worker"]
  relay -->|"TCP, any port"| net["the real server"]
```

## The pieces

| Repository | What it is | Language |
|---|---|---|
| [**wayfarer**](https://github.com/getwtp/wayfarer) | The contract repository: protocol draft, golden vectors, the reference relay, the service worker, the hand-written C client `wayfetch`, the compatibility corpus and the benchmark. | JS, C |
| [**translator**](https://github.com/getwtp/translator) | `wtp`, the core: frames, flow control, streams, session state, and the `waf_*` C ABI. Ships `wtp.wasm` on every `v*` tag. | Rust → WASM |
| [**http**](https://github.com/getwtp/http) | `wayfarer_http` and the `wayfarer fetch` command: request and response heads, chunked and range bodies, `rustls` on the native path. | Rust |
| [**wtls**](https://github.com/getwtp/wtls) | TLS 1.3 for `wasm32-unknown-unknown`, written here on RustCrypto primitives because `ring` does not build for wasm. Chain validation against `webpki-roots`. | Rust → WASM |
| [**rewriter**](https://github.com/getwtp/rewriter) | `rwa_*`: root-absolute URLs in HTML attributes and CSS `url()` mapped into the `/sw/` prefix, so a page's assets come back through the worker. | Rust → WASM |
| [**wayfarer-webssh**](https://github.com/getwtp/wayfarer-webssh) | SSH-2 in a browser tab — key exchange, auth, one session channel — over a WTP stream, relayed by a Cloudflare Worker. The relay never sees plaintext. | Rust → WASM, JS |

The `waf_*` ABI is a flat C socket interface — integers and pointers into linear memory, no Rust
types crossing it — so the translator is not only a proxy ingredient: any program compiled to WASM
can link against it and get a network.

## Reading order

- [**How it works**](https://github.com/getwtp/wayfarer/blob/main/docs/guide/how-it-works.md) — the
  whole picture in one page, no jargon.
- [**Protocol draft 01**](https://github.com/getwtp/wayfarer/blob/main/docs/protocol/draft-01.md) —
  frames, varints, flow control, errors, and the POSIX socket mapping.
- [**The golden vectors**](https://github.com/getwtp/wayfarer/blob/main/spec/vectors.json) — the
  bytes both implementations must agree on. If one side changes, this file changes first.
- [**Writing a relay**](https://github.com/getwtp/wayfarer/blob/main/docs/guide/writing-a-relay.md) —
  implementing the other end, in any language.
- [**Using the crate**](https://github.com/getwtp/wayfarer/blob/main/docs/guide/using-the-crate.md) —
  building something on top of `wtp`.
- [**The C ABI**](https://github.com/getwtp/wayfarer/blob/main/docs/guide/c-client.md) — programs
  compiled to WASM, on the wire.

## Contributing

Every change starts from the contract: the wire is defined once, and each implementation is checked
against the same golden vectors. Issues and pull requests are welcome in any repository — see
[`CONTRIBUTING.md`](https://github.com/getwtp/wayfarer/blob/main/CONTRIBUTING.md), and for anything
security-relevant, [`SECURITY.md`](https://github.com/getwtp/wayfarer/blob/main/SECURITY.md).

## License

Code is [AGPL-3.0-only](https://github.com/getwtp/wayfarer/blob/main/LICENSE). The specification
text and golden vectors are [CC BY 4.0](https://github.com/getwtp/wayfarer/blob/main/LICENSE-spec).
