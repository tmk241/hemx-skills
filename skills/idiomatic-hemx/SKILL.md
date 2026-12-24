---
name: idiomatic-hemx
description: >-
  Use when a user asks to design, implement, review, debug, productionize, or
  scale an application built with Hemx and Hemplate. Keep templates semantic,
  use generated resource types, return server-owned effects, preserve the
  portable Hemplate runtime boundary, and choose proof at the behavior owner.
  Do not use for generic Rust or Axum work, Hemplate-only questions, visual
  design alone, or development of the Hemx framework itself.
---

# Idiomatic Hemx

## One job

Keep a Hemx application on its intended path:

```text
semantic .heml template
  -> hemx-build generated resources
  -> ordinary Rust handler and application state
  -> typed Hemx effects
  -> hemx-axum response or canonical push transport
  -> root-scoped browser runtime application
```

Improve and scale this path instead of creating a parallel client application,
copying generated identifiers, or assembling HTML in Rust.

## Read the selected contract first

Before naming an API or changing architecture, inspect:

1. the application's `Cargo.toml`, `build.rs`, and selected crate versions;
2. the nearest `.heml` template and its generated module usage;
3. the handler, router, state boundary, and focused tests;
4. public README, crate Rustdoc, and tests for those exact versions.

All Hemx packages share one version and pin each other exactly, and so do all
Hemplate packages; update each set as a whole and never mix releases. Do not
rely on a private example, an unpublished API, or copied generated output.
This guidance targets Hemx 0.11 with Hemplate 0.7.

If auth, persistence, transport, replay, conflict, or deployment behavior is
not chosen, state the missing decision. Do not hide it behind a speculative
trait, provider, queue, or service. If required behavior fails on the selected
release, report the boundary and require a verified fix; do not hand-encode
around it or present an unreleased repair as available.

## Choose the smallest Hemx path

Classify the requested behavior before writing code.

| User-visible behavior | Default path |
| --- | --- |
| Full page or navigation | real link or GET form under `data-hemx-boost` -> application query -> `PageResponse::full(heml::render(&page))` |
| Form or control interaction | native form/control semantics -> generated form/handle -> `#[hemx::handler]` -> command -> generated target effect, routed with `hemx_axum::action` |
| Reusable presentation | typed Hemplate view, composed from nested views |
| Group of checked handlers | `#[hemx::component]` against the generated component contract |
| Server push | canonical effect batches over SSE; application-owned sockets only when needed |
| Isolated high-frequency browser behavior | explicit JavaScript island |
| Server-side Wasm isolate | normal Hemx core plus the platform adapter owned by the application |
| Durable/offline synchronization | only after event, replay, deletion, ordering, and conflict semantics exist |

Start with one server process and ordinary Axum application state unless a
measured availability, scaling, ownership, or isolation pressure requires more.
A larger codebase needs module boundaries before it needs network boundaries.

## Author at the semantic level

Use `.heml` templates to declare roots, slots, forms, handles, keyed targets,
classes, collections, and events. Let `hemx-build` generate their Rust vocabulary:
`build.rs` calls `hemx_build::app().run()`, and the application includes the
result only through `#[hemx::surface] pub mod heml {}`. Refer to generated items
as `heml::<template>::<name>` and `heml::BUILD_FINGERPRINT`; they never enter the
crate root. Do not recreate or copy generated files.

Templates are lowered when they compile: the derive already writes the final
runtime markers and every handled form's hidden `__h`/`__b` fields. There is no
separate lowering call and no runtime rewriting of rendered HTML.

Write templates so the build accepts them on the first try:

- Keep the canonical layout: run `hemplate-fmt templates`; the build fails for a
  template that is not formatted and names the files.
- Write well-formed HTML. Misnested or broken markup fails with its template
  position; it never renders partially.
- `<div/>` is not an empty element in HTML (the browser keeps it open); write
  `<div></div>`. Void elements (`<br/>`, `<input/>`) and SVG/MathML may self-close.
- HTML comments are template comments and are not rendered.
- `{+ ... +}` holds ordinary Rust (multi-line calls, trailing commas, struct
  literals, closures). `?`, `return`, `.await`, `unsafe`, and `break`/`continue`
  out of a template loop are rejected: prepare such values before rendering.
- Resource names (`data-hemx-slot`, `-collection`, `-handle`, `-form`) and
  `data-hemx-root` are literal attributes, never `+data-hemx-...` bindings.
  Names must be Rust identifiers that are not keywords.
- Never write `data-hemx-build`, `__h` or `__b` yourself: the build generates
  them and rejects authored ones.
- `h-key` belongs on the element that carries `h-for`. A slot inside a keyed
  loop is a row and must render its key on itself or an ancestor in the same
  iteration: `+data-hemx-key="row.id"`.
- A form declared more than once (`data-hemx-form="name"`) must declare the
  same controls each time.
- Nothing dynamic goes inside an SVG `<script>` or `<style>`; it is a compile
  error because their text runs as code.
- Partial navigation is opt-in: `data-hemx-boost` on a link, a GET form or an
  element around them. `data-hemx-history="replace"` only replaces the history
  entry instead of pushing one. POST forms are enhanced only with
  `data-hemx-handle`.

In application code:

- use generated target, form, handle, class, component, and event types;
- keep handler inputs typed and return `IntoEffect` or the selected adapter's
  documented response type;
- derive a dedicated view model from authoritative application state;
- use `Slot`, keyed slots, and generated helpers instead of numeric resource IDs;
  move focus with the generated target's `.focus()` (keyed rows: `.focus(key)`),
  navigate with `hemx::push(url)` or `hemx::replace(url)`;
- preserve the browser-native contract: links keep `href`; forms keep their real
  `method` and `action`; controls keep names, labels, and relevant ARIA state;
- add documented `data-hemx-*` source attributes for enhancement instead of
  replacing those native semantics or hand-authoring runtime markers;
- use plain CSS and stable semantic attributes for appearance. Fold with `<details>` and ask with
  `<dialog>`: what a person opened stays open through updates, closes with another
  page and with the answer to a press inside, and `open` in the markup keeps it, as
  beside a problem (Hemx 0.11.4 or later). Give repeated items a key or `id`.
  Never select by a
  resource name (`[data-hemx-slot="…"]`, `-collection`, `-form`, `-handle`):
  lowering replaces the names with IDs, so the selector silently matches nothing.
  Use a class; scripts may also use an own attribute or a custom element;
- let the server normalise a field on `change` or `submit`, not while it is typed:
  its value replaces what was typed since the request, caret included.

For collections, use the generated target's `set(&rows)` to declare
complete content, or `transition(before, after, changed)` with both key orders
and every new or changed row. Rows implement Hemplate and `hemx::KeyedPartial`.
These produce `Rows`/`RowsDelta` declarations, not insertion/movement commands.
A transition applies at its before order, is skipped at its distinct after
order, and rejects other orders; recover a lost baseline with a complete `set` or page
navigation. A generated keyed row target replaces one existing row; it does not
own collection membership. Do not copy the underlying order hashes or opcodes.

Only controls and explicit `data-hemx-param-*` attributes become request fields;
ordinary `data-*` stays DOM metadata. Drag keys use the reserved `__drag` field.
HTML Boolean attributes use presence, not string truth: `disabled="false"` is
still disabled. Use a Boolean binding such as `+disabled="self.disabled"` to
omit false. A whole dynamic attribute may hold an `Option`: `None` omits the
attribute, `Some(value)` renders the value with its usual context checks (an
`Option<String>` in `href` is still rejected). Verify rendered/browser state.
In a form model, an optional field is `None` both when its control is absent
and when it was submitted empty.

A mutation form should still describe a real URL-encoded `POST`; the compiled
template already carries the generated handle and the hidden `__h`/`__b` fields.
A handled form needs `<form ...></form>`, never `<form .../>`. Use
multipart only when the selected release and the actual form fields require it.
Do not assemble template HTML in handler strings; render a Hemplate view.
Text helpers escape; only explicit trusted HTML introduces markup.

For component composition, distinguish element content from attributes:

- In element content, `{+ value +}` HTML-escapes `Display` text, but directly
  calls `render_into` for a Hemplate component; its markup is not escaped.
- `{+= value =+}` emits trusted markup without escaping and accepts only
  `HtmlValue` types: Hemx `SafeHtml`, a rendered `Html`, Hemplate `TrustedHtml`,
  or an application type such as a sanitizer's output that implements
  `hemplate::HtmlValue`. A `String`/`&str` does not compile, and components are
  rejected even if they implement `Display`.
- Compose an ordinary child as `{+ Child::new(...) +}`. Do not pre-render
  children into strings or raw output.

Render any view with `heml::render(&view) -> Html`; no template name is needed,
because every nested template already carries its final markers. `heml` names
the generated Rust module, not a template operator. A fragment you store and
compose before rendering is `SafeHtml` (`heml::render(&view).into()`,
`SafeHtml::join(..)`); a finished page is the typed `Html`.
Component rendering in element content does not authorize component markup or
raw HTML in attributes; raw interpolation is rejected in attribute values.

Hemplate checks attribute contexts, not merely HTML escaping. Parse a whole
untrusted navigation URL with `hemplate::Url::parse` and handle rejection before
rendering; a typed URL occupies the entire attribute. A fixed safe prefix such
as `/users/` also permits escaped text interpolation. A checked `Url` does not
approve a destination or authorize code loading. Move dynamic data out of
`on*`, `style`, and `srcdoc` into data attributes/classes. Use
`hemx_js::RuntimeScript` (re-exported as `hemx_axum::RuntimeScript`) for
interpolated `<script src>`; plain strings and
navigation URLs do not meet that resource context. Do not silence context errors
with unchecked trust constructors. Raw HTML remains an explicit typed trust
boundary with a known producer. Keep application URL policy and CSP as
additional boundaries, not replacements for correct rendering.

Keep routing, authorization, sessions, persistence, migrations, feature flags,
and domain policy in the application or their real integration crates.

`#[hemx::component]` checks a handler group against a generated template
contract. It is not a second renderer and is unnecessary for a purely
presentational view.

Keep a JavaScript island visibly local: the server may dispatch an explicit
Hemx event into the current root, while the island owns only the browser-only
behavior that consumes it (for example a native dialog, canvas, or
high-frequency gesture). An island may retain its own nodes and browser-only
state; do not cache server-owned nodes outside it across updates or mirror
business state. Verify identity and cleanup across morphs, replacements, and
navigation rather than assuming those paths are interchangeable.
The dispatched event's `detail` is a `Uint8Array` of the payload bytes; decode
it with a fatal UTF-8 `TextDecoder` and validate it before touching the island.

Do not add a `MutationObserver` to follow what Hemx does. Pick by the question:

| Question | Answer |
| --- | --- |
| This element came, changed or went | custom element: `connectedCallback`, `attributeChangedCallback`, `disconnectedCallback` |
| The page may show something else now | `hemx:applied` on the root; look at the document there |
| My form was answered | `hemx:applied` or `hemx:error` whose `detail.source` is that form; never watch `aria-busy` |
| Another page is shown | `hemx:navigated`; drop fetches and subscriptions of the page before |

Mark an element `data-hemx-island` only when browser code owns its attributes
and children. A navigation morphs the root, so a surviving element does not say
which page it belongs to, and what a script added to the root outside an island
is gone.

Prefer what the runtime already does over an island: a form that saves on a
choice declares `data-hemx-on="change submit"`; a search that follows typing is
a boosted GET form with `data-hemx-on="input submit"` and
`data-hemx-debounce` (a response that renders what the request submitted keeps
what was typed since); a link to a place on the same page is a plain
`href="#id"`; an endless list is a boosted GET form with `data-hemx-revealed`
and `data-hemx-history="replace"` around a real link to its next page, whose
answer renders the longer list and a form with a new `id` (Hemx 0.11.3 or later); a component shared by several crates is a marker-free Hemplate
view in a crate of its own. A partial navigation already shows the next page
from its top, returns to the kept place through history, and focuses the
page's `autofocus` element: do not script those, and put `autofocus` on the
field a page should start in instead of a `focus()` effect beside a `Visit`.

## Navigate with Hemx, do not rebuild it

Put `data-hemx-boost` on the root (or a wrapper in it), not on single forms:
every same-origin link and GET form inside then navigates partially, and each
still works without JavaScript. An application that boosts nothing ends up
scripting what a boosted one gets: return to the kept place through Back, a new
page from its top, focus on `autofocus`, late answers dropped.

- Put everything that differs between pages **inside** the root: the current
  item of a navigation bar, counters, error outlets. A page answer updates the
  whole root and nothing outside it but the title.
- Pages with a different frame around the root give it another name
  (`data-hemx-root="reader"`); links between them then load natively.
- No slot around the whole page is needed. Slots, rows and forms are for effects
  that change a part; slot names need to be unique only in their template.
- A trigger that belongs to one page (refresh this room) sits in a slot, row or
  generated form, so its late answer ends with the page. Outside of them it counts
  as shell and goes on.
- An action whose result is another view returns only a `Visit`
  (`hemx::push`/`replace`); do not also put that view, which fetches it twice.
  An action that changes a part returns effects for that part, not a `Visit` to
  the page it is on.
- Real 404 and 403 pages keep their status; the runtime shows them.

## Say no in the person's words

A handler refuses with `HandlerFailure::refused(status, text)`; both the
document and the error outlet show `text`, so take it from the message catalog.
Use `refused_on_page(text, effects, context)` to show it beside a field, and
`internal(diagnostic)` for what broke, which no page quotes. Translate the other
outlet texts in one `hemx:error` listener by `detail.code`, and leave
`HEMX_REFUSED` alone: it already speaks the application's words. Match on
`Problem` in the native feedback instead of printing it.

## Wire the Axum application

For an Axum application, keep the reachable integration chain together: return
`PageResponse::full(heml::render(&page))`; rendered roots already carry their build (`data-hemx-build`) and the response
names it in a header without rewriting HTML. Serve the runtime with
`.merge(hemx_axum::runtime_route())`. Route each action with
`hemx_axum::action(registry, Native::new("/", feedback))`: it answers enhanced
requests with effects and native submissions with a 303 to the last `Visit` the
handler returns (`hemx::push(format!("/items/{id}"))`), else to the declared
same-origin path. Rejected input and handler failures get the feedback page
(422, a refusal's status, or 500), never a success redirect. A
`Visit` URL must be a same-origin path or an absolute HTTP(S) URL. Do not inspect
`Accept` or `Referer` yourself. The registry comes from `#[hemx::app]`
or `interactions(heml::BUILD_FINGERPRINT)`.
The typed dispatch wrapper is `hemx_axum::Form<T>` (or imported `Form<T>`),
implementing `FromInteractionForm`, not Axum's `FromRequest`. `hemx::Form<T>` is
a form resource token, not that wrapper. `InteractionRequest` and
`InteractionForm` own HTTP extraction; do not parse the body twice or manually
register numeric handles.

One handler serves both representations through the adapter; keep validation
and the single mutation operation inside it. An enhanced validation error that belongs to a field is
a `refused_on_page`; one that needs only words is a `refused`. Preserve values and test focus/announcements on failure.
Native constraint validation and `submit` cancellation remain valid.

A failed enhanced POST is never replayed as a native POST, because the command
may already have committed. Use `hemx_axum::action_with_ledger(registry, native,
MemoryLedger::new(limits))` where a lost response must be safe to resend: the
runtime then resends once with the same submission token, and the ledger returns
the first response instead of running the handler again (425 while it still
runs, reported as `HEMX_SUBMISSION_PENDING`). `MemoryLedger` serves one process;
several processes need a `Ledger` on shared storage, and `age` must exceed the
action's deadline (`data-hemx-timeout`, default ten seconds).

Generated action forms include `__h` and the build field `__b`. Registry
dispatch rejects missing/different builds with 409 before handlers run. Manual
`InteractionForm` dispatch must first call
`form.require_build(heml::BUILD_FINGERPRINT)?`. Extraction rejects cross-site
requests (and same-site by default) with 403; without `Sec-Fetch-Site`, a request
whose `Origin` does not name the requested host is rejected too, so a reverse
proxy must forward `Host`.
These are not authentication, authorization, or complete CSRF protection. Keep
application security/body limits and explicit stale-page recovery; do not retry
an ambiguous mutation.

## Preserve ownership through an interaction

Keep responsibility in this order:

```text
HTTP/browser input
  -> extraction, size/origin checks, authentication, authorization
  -> typed validation
  -> application command or query
  -> authoritative state transition
  -> view-model derivation
  -> generated target and typed effect
  -> current-root runtime application
```

The application owns state, security decisions, and recovery. Hemplate owns
rendering. Hemx owns the checked effect protocol and browser application.
Neither the DOM, rendered HTML fragments, nor stored effect batches are business
truth.

Represent expected failures with variants that preserve their recovery path:
field feedback, form feedback, local retry, navigation, or terminal failure.
Keep infrastructure error sources for diagnostics, but never render raw internal
error text or turn failure into an empty success effect.

## Localize through the owned state

Read the application's message catalog and locale selection contract. Render
complete localized messages and plural, number and date formats from their
owner; keep generated handles, domain codes and protocol fields
locale-independent. Do not concatenate translated fragments or add a client
translation state graph.

## Respect the runtime and wire boundaries

Hemplate separates host compilation from target rendering:

- template parsing and proc-macro generation stay on the host;
- generated templates render through the parser-free `hemplate-runtime`;
- a constrained target must not acquire Tree-sitter or parser crates through a
  convenience dependency;
- use the documented no-default-feature facade setup or direct runtime crate for
  the selected Hemplate version instead of copying runtime traits.

For Hemx transport:

- use `BuildFingerprint` from the generated build contract; do not substitute an
  application version string;
- return `EffectResponse` through `hemx-axum` or generated dispatch rather than
  inventing an effect media type;
- for a transport without Axum (a Worker, a service worker), wrap
  `hemx::interaction` (`admits`, `Submission`, `require_build`,
  `accepts_effects`, `native_location`, the header and field names) instead of
  re-implementing the protocol from documentation; judge the sender with
  `RequestSite::Http` on a server and `RequestSite::ServiceWorker` in a
  service worker, which sees neither `Sec-Fetch-Site` nor `Origin` and must
  refuse a generated form that arrives as a navigation;
- use canonical `EffectBatch` ABI-3 bytes for SSE or application-owned
  sockets; rebuild templates, server, and runtime together, as ABI 2 is rejected;
- use fallible `batch.to_wire()?` and respect producer/browser byte and item
  limits; do not turn an encoding failure into invalid bytes or empty success;
- `data-hemx-ws` is rejected; a custom socket feeds canonical bytes to
  `window.hemx.applyBatch(bytes, root)` with the connected root element and
  owns connection lifecycle and recovery;
- reject malformed or incompatible payloads instead of guessing a fallback;
- keep effects scoped to the current generated root; rendering supplies each
  root's build marker, so never author that marker in a template;
- use `InteractionRequest`/generated form dispatch for supported form and file
  inputs rather than bypassing media-type and body-limit handling;
- preserve the canonical `data-hemx-*` runtime vocabulary emitted by the build
  and adapter layers; do not add short aliases or a second marker scheme.

For replayable SSE, use `hemx_axum::Live` with `Resume`. Publish under the
lock guarding the described state; read `Live::cursor` with that same state for
the page and snapshots. `Live::sse` resumes using `Last-Event-ID` or the page's
`after` query cursor, replays its bounded in-memory window, and invokes the
application's snapshot when continuity is unavailable (including restart or
lag). `Live::new` retains 1,024 batches; `Live::with_replay` selects the window.
Snapshots declare every shown collection with `set`; use a `Visit` if the state
cannot fit the wire budget. This is not durable/offline synchronization.
For work that finishes (one job's progress), stream with
`hemx_axum::sse_until_done`: after the last batch the browser closes the
connection instead of reconnecting; end with an error to keep reconnection.

SSE coalescing is lossless: it preserves every operation in order, saving
envelopes/framing, not HTML payload or DOM operations. Side effects or differing
builds are barriers; a batch that would exceed the wire budget starts the next
frame.
A coalesced frame is one batch: application failure stops its remaining effects.
Supply valid transitions and replay/snapshot recovery; do not claim slow clients
skip intermediate updates or that a failed batch rolls back earlier effects.

A custom transport may move canonical bytes. It must not become a second effect
schema or a place for domain policy.

## Keep the core deterministic

Prefer pure functions for validation, authorization decisions, command
application, state transitions, and view-model derivation. Keep database I/O,
HTTP extraction, clocks, random IDs, queues, sockets, and host capabilities in a
thin explicit shell.

Do not introduce a trait merely to mock one function. Add an adapter when a real
side-effect or ownership boundary exists. In a server-side Wasm isolate, expose
only the platform capabilities the application needs; do not assume ambient
filesystem, network, clock, randomness, storage, or process state.

## Prove behavior at its owner

Choose the cheapest boundary that can expose the real failure.

| Behavior | Proof |
| --- | --- |
| Domain rule or state transition | ordinary Rust unit/integration test |
| Handler's typed effects | `hemx_test::run`, `run_async`, `run_result`, or `run_async_result` plus `EffectInspector` |
| Generated target update | generated target with `EffectInspector`; do not copy IDs |
| Template layout | `hemplate-fmt --check templates` (the build enforces it) |
| Static page or fragment structure | `HtmlInspector`, `target_html_document`, or `target_html_fragment` |
| Generated target/handle markers | `HtmlInspector::assert_target` / `assert_handle` |
| Axum route, middleware, headers, status, body, runtime asset | enable `hemx-test`'s `axum` feature and use `hemx_test::axum` against a real `Router` |
| One action for both representations | `post(url).form(handle, heml::BUILD_FINGERPRINT, fields)` as a document sends it, the same with `.enhanced()` as the runtime does; `effects()` or `refusal()` reads the answer |
| Process startup, readiness, socket, logs, cleanup | `TestProcess::builder` |
| JavaScript application, enhanced form submission, batch ordering and failure boundaries, generated history navigation, island event handoff, focus, layout, SSE/WebSocket reconciliation | focused real-browser test in Firefox, Chromium and WebKit (Safari has no `moveBefore` yet: a row holding focus is not moved there) |
| Portable target boundary | compile the actual consumer for its target and inspect the normal dependency graph |

Let `cargo check` and the real build step reject invalid templates and generated
contracts. A static render does not prove browser focus or history. A mocked
handler does not prove Axum extraction or middleware. A native test does not
prove a constrained target stayed parser-free.

## Refuse attractive detours

Do not add:

- copied runtime IDs, selectors, wire opcodes, generated files, or fingerprints;
- HTML strings assembled in Rust;
- a client state graph mirroring server-owned application state;
- framework-owned database, auth, routing, or deployment policy;
- stored HTML/effect output as authoritative state;
- a bespoke WebSocket/SSE payload when canonical effect bytes exist;
- offline, broker, queue, worker, or service layers without chosen semantics;
- microservices solely because the workspace or team became large;
- compatibility shims for APIs absent from the application's selected release.

## Finish with a concrete path

A useful Hemx answer or patch should identify:

- the `.heml` template and generated resource involved;
- the Rust handler/application-state path;
- the effect and integration response boundary;
- the test boundary that proves it;
- any missing external decision that prevents honest completion.

Prefer one complete interaction over framework scaffolding. If the existing
application already follows the canonical path, change only the part that owns
the requested behavior.
