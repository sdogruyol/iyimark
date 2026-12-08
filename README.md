# iyimark

A CommonMark and GitHub Flavored Markdown renderer for [iyi](https://iyi.dev),
written in pure iyi with no dependencies outside the standard library.

- Passes every example of the CommonMark 0.29 spec and of the GFM spec.
- GFM tables, strikethrough, task lists, extended autolinks and tag filter.
- GitHub alerts (`> [!NOTE]`) and `:shortcode:` emoji.
- A document tree you can walk and rewrite before rendering.
- Safe mode for untrusted input.
- Linear time: a 2 MB document renders in about a quarter of a second.

## Installation

```sh
iyi get github.com/sdogruyol/iyimark --as iyimark
```

## Usage

```iyi
import iyimark::{Iyimark}
import iyimark/config::{Options}

puts Iyimark.to_html("# Hello *world*")
# <h1>Hello <em>world</em></h1>

puts Iyimark.to_html("| a | b |\n|---|---|\n| 1 | 2 |", Options.new(gfm: true))
```

### Options

Every option is off by default, which renders plain CommonMark.

| Option | Effect |
|---|---|
| `gfm` | Tables, strikethrough, task list items and alerts |
| `autolink` | GFM extended autolinks: `www.` links, bare URLs and e-mail addresses |
| `tagfilter` | Escapes `<script>`, `<style>`, `<iframe>` and the other tags GFM filters |
| `emoji` | Replaces `:shortcode:` with the emoji GitHub uses |
| `smart` | Curly quotes, en and em dashes, and ellipses |
| `safe` | Replaces raw HTML with a comment and drops `javascript:`, `vbscript:`, `file:` and non-image `data:` links |
| `toc` | Puts an anchor before each heading |
| `source_pos` | Adds a `data-source-pos` attribute to each block element |
| `prettyprint` | Adds a `prettyprint` class to `<pre>` |
| `base_url` | Resolves relative link and image destinations against this URL |

Raw HTML is passed through as written unless `safe` is set. Render input you
do not control with `safe: true`.

### The document tree

`Iyimark.parse` returns the tree that `to_html` renders. Each `Node` has a
`type`, links to its parent and siblings, and the fields its kind needs, such
as `level` for headings or `destination` for links. A `Walker` visits every
container twice, entering and leaving, and every leaf once.

```iyi
import iyimark::{Iyimark}
import iyimark/tree::{NodeType}
import iyimark/html::{HTMLRenderer}
import iyimark/config::{Options}

doc = Iyimark.parse("See [the docs](/docs).")
walker = doc.walker
while event = walker.step
  node = event[0]
  entering = event[1]
  if entering && node.type == NodeType::Link
    node.destination = "https://iyi.dev" + node.destination
  end
end
puts HTMLRenderer.new(Options.new).render(doc)
```

## Command line

```sh
iyi build --release cli.iyi -o iyimark
iyimark --gfm --autolink README.md > README.html
cat notes.md | iyimark --smart
```

`iyimark --help` lists the flags, which match the options above.

## Testing

```sh
iyi test spec
```

`spec/fixtures` holds the CommonMark and GFM specs and further regression
examples. To see why an example fails, run the fixture runner on its file:

```sh
iyi run spec/runner.iyi -- -v spec/fixtures/spec.txt
iyi run spec/runner.iyi -- --gfm -v --only 42 spec/fixtures/gfm-spec.txt
```

Examples tagged `pending` are known gaps. They are all GFM footnotes, which
iyimark does not implement yet.

## Layout

| File | Contents |
|---|---|
| `iyimark.iyi` | `Iyimark.parse` and `Iyimark.to_html` |
| `iyimark/config.iyi` | `Options` |
| `iyimark/tree.iyi` | `NodeType`, `Node` and `Walker` |
| `iyimark/blocks.iyi` | `BlockParser`: the block structure of a document |
| `iyimark/inlines.iyi` | `InlineParser`: emphasis, links, code spans, autolinks, entities |
| `iyimark/html.iyi` | `HTMLRenderer` |
| `iyimark/textutil.iyi` | Entity decoding, escaping, URI normalization, UTF-8 helpers |
| `iyimark/entity_table.iyi` | HTML named character references |
| `iyimark/emoji_table.iyi` | Emoji shortcodes |

## License

Apache License 2.0 with the Runtime Library Exception, the same terms as
iyi. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
