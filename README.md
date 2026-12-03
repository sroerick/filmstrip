# filmstrip

Filmstrip is a shared, adapter-parameterized launcher strip: a small OCaml
library that renders a horizontal list of tiles as server-rendered plain
HTML links. The package knows nothing about any consumer — tiles come from
the consumer's own adapter (e.g. an app registry or a list of public
surfaces); this library only renders them.

Markup notes: works with JavaScript disabled (plain `<a>` hrefs, no
`<script>`) and is htmx-compatible — consumers may add `hx-*` attributes on
their own wrapper. Every live number carries a bake/live stamp; when a feed
errors the consumer degrades to a baked stamp — a bare number is never
rendered.

## Modules

- `filmstrip` — the component.
  - `tile` — record: glyph, name, summary, href, optional count, optional stamp.
    Built with `tile ?count ?stamp ~glyph ~name ~summary ~href ()`.
  - `stamp` — `{ label; live }`. `bake` is the baked stamp; `live ?(label = "live") ()`
    is the live stamp.
  - `opts` — `{ id; label; extra_class }`; `default_opts` (`id = "filmstrip"`,
    `label = Some "Apps"`, no extra class) is the default.
  - `render_strip ?(opts = default_opts) tiles` — renders a `<nav>` wrapping a
    `<ul class="filmstrip-track">` of tiles. All values are HTML-escaped.
- `filmstrip_css` — the stylesheet (`stylesheet`), inlined by consumers into
  their page head or served as a static file. No JS. Guarantees horizontal
  scroll at phone width, ≥44px tap targets, and no page-level horizontal
  overflow.

## Usage

Depend on the `filmstrip` library from your dune project, then:

```ocaml
open Filmstrip

let tiles = [
  tile ~glyph:"📊" ~name:"dash" ~summary:"the board" ~href:"/dash" ();
  tile ~glyph:"🧾" ~name:"ledger" ~summary:"money in, money out"
    ~href:"/ledger" ~count:7 ~stamp:(live ~label:"live 2m" ()) ();
]

let html = render_strip tiles
let css = Filmstrip_css.stylesheet
```

Pass `~opts:{ default_opts with id = "tuna"; label = Some "Public" }` (or
other `opts`) to customize the `<nav>` id, aria-label, and extra class.

## Build

```sh
dune build --root=libs/filmstrip
```

## Tests

```sh
dune runtest --root=libs/filmstrip --force
```

`consumer_test.ml` drives two unrelated tile providers through the one
component and asserts structural markup: one link per tile, no `<script>`,
glyphs/names/summaries present, stamped counts only, escaping, and the CSS
guarantees.
