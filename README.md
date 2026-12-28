# @oberon/template

Compile a template once and render it many times. Values are escaped for the
place where they land in the page. A template that puts a value where escaping
cannot make it safe does not compile.

```oberon
MODULE Main;
IMPORT T := Template, IO.Console;

CONST Source = """
  <h1>{{title}}</h1>
  <ul>
  {{#each guests}}
    <li><a href="{{link}}">{{name}}</a>{{#if vip?}} (VIP){{/if}}</li>
  {{else}}
    <li>Nobody yet</li>
  {{/each}}
  </ul>
  """;

(* Called when an address comes in. A real program would ask the guest for another one. *)
PROCEDURE SetLink(VAR guest: T.Values; address: STRING);
BEGIN
  IF ~T.HasSafeScheme(address) THEN address := "/people" END;
  T.Set(guest, "link", address)
END SetLink;

PROCEDURE main(): INTEGER;
VAR page: T.Template; values, guest: T.Values;
    text: STRING; status, at: INTEGER;
BEGIN
  status := T.Compile(Source, page, at);
  IF status = T.Ok THEN
    T.Set(values, "title", "Fish & Chips");
    T.SetList(values, "guests");

    T.Set(guest, "name", "Ada <ada@example.org>");
    SetLink(guest, "https://example.org/?a=1&b=2");
    T.SetFlag(guest, "vip", TRUE);
    T.Add(values, "guests", guest);

    T.Reset(guest);
    T.Set(guest, "name", "Bob");
    SetLink(guest, "/people/bob");
    T.Add(values, "guests", guest);

    status := T.Render(page, values, text, at)
  END;
  IF status # T.Ok THEN text := T.Explain(Source, status, at) END;
  IF Console.PrintLine(text) # 0 THEN status := 1 END;
  RETURN status
END main;
END Main.
```

This prints:

```html
<h1>Fish &amp; Chips</h1>
<ul>
  <li><a href="https://example.org/?a=1&amp;b=2">Ada &lt;ada@example.org&gt;</a> (VIP)</li>
  <li><a href="/people/bob">Bob</a></li>
</ul>
```

`SetLink` asks `HasSafeScheme` when an address comes in, which is the time to tell the guest. Without that question the page is
still made and safe: `javascript:alert(1)` would become `javascript%3Aalert(1)`, a link that leads nowhere, and `Render` still gives
`Ok`. See [Links that a value makes unsafe](#links-that-a-value-makes-unsafe).

Templates are trusted: they come from your program. Values are not trusted:
they may come from anyone. Templates, values and streams are plain values.
Assign them freely. There is nothing to close.

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept
it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/template 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## The template language

| Tag | Meaning |
|---|---|
| `{{name}}` | The text set for `name`. |
| `{{#each name}}` ... `{{/each}}` | Once for each item of a list. Names inside are looked up in the item. |
| `{{#if name}}` ... `{{/if}}` | When a flag is true, a number from `SetInt` is not 0, a text is not empty, or a list has items. The text `"0"` from `Set` is not empty. |
| `{{else}}` | The other branch of `if`, or what an empty list shows in `each`. |
| `{{../name}}` | A name one loop further out. Repeat `../` to go further. |
| `{{! note }}` | A comment. It may span lines and ends at the first `}}`. |
| `{{'{{'}}` | A literal `{{`. |

- A name that was never set is an error, not an empty space. Write `?` after a
  name that may be absent: `{{name?}}`, `{{#if name?}}`, `{{#each name?}}`.
- A name is looked up in one set of values only. A field missing from a row
  never takes a value of the same name from the page.
- Names start with an ASCII letter or `_`, followed by letters, digits, `_`
  or `-`. `else` is reserved.
- A block tag or comment that is alone on its line removes the whole line.
- There are no expressions, includes, partials or code. There is no tag for
  raw HTML: `{{{name}}}` is a syntax error.

## Interface

```oberon
IMPORT T := Template;

PROCEDURE Compile*(source: STRING; VAR template: Template; VAR at: INTEGER): INTEGER;
PROCEDURE CompilePlainText*(source: STRING; VAR template: Template; VAR at: INTEGER): INTEGER;

PROCEDURE Set*(VAR values: Values; name, text: STRING);
PROCEDURE SetInt*(VAR values: Values; name: STRING; number: INTEGER);
PROCEDURE SetFlag*(VAR values: Values; name: STRING; flag: BOOLEAN);
PROCEDURE SetList*(VAR values: Values; name: STRING);
PROCEDURE Add*(VAR values: Values; name: STRING; item: Values);
PROCEDURE Reset*(VAR values: Values);
PROCEDURE Check*(values: Values; VAR name: STRING): INTEGER;

PROCEDURE Render*(template: Template; values: Values; VAR text: STRING; VAR at: INTEGER): INTEGER;

PROCEDURE HasSafeScheme*(address: STRING): BOOLEAN;
PROCEDURE Describe*(status: INTEGER): STRING;
PROCEDURE Explain*(source: STRING; status, at: INTEGER): STRING;
```

**Compile** is for HTML: a whole page, or a fragment for use where a browser
expects ordinary page text. **CompilePlainText** is for mail bodies and the
like. It escapes nothing, so never send its result to a browser as HTML.

**Set** and its relatives replace an earlier value of the same name. Call
`SetList` once, then `Add` for each item. `Add` copies the item, so one
variable can be reset and used for every row. `Add` without `SetList` is an
error, because otherwise a program would first fail on the day the list is empty.

These calls return nothing, so that filling in a page stays readable. A
failure is not lost: the values keep the first one, and `Render` refuses to
run and returns it. `Check` returns it earlier, with the name concerned.

**Render** changes `text` only when it returns `Ok`.

**Positions.** `at` is an offset in the template source, counted in characters
from 0, or -1 when there is no place to name. `Explain` turns a source, a
status and a position into one sentence, for example
`line 3, column 7: {{nmae}}: no value was set for this name`.
`Describe` gives only the reason.

### Limits and streaming

```oberon
TYPE Limits* = RECORD output*, steps*: INTEGER END;
     Links* = RECORD changed*, at*: INTEGER; value*: STRING END;

PROCEDURE Defaults*(VAR limits: Limits);
PROCEDURE RenderWithin*(template: Template; values: Values; limits: Limits;
                        VAR text: STRING; VAR links: Links; VAR at: INTEGER): INTEGER;

PROCEDURE Open*(template: Template; values: Values; limits: Limits; VAR stream: Stream): INTEGER;
PROCEDURE Next*(VAR stream: Stream; VAR dst: ARRAY OF BYTE; part: Bytes.Range;
                VAR written, at: INTEGER): INTEGER;
PROCEDURE LinksOf*(stream: Stream; VAR links: Links);
```

`Next` writes the next bytes of UTF-8 into the given part of `dst`, which may
be as short as one byte. `Ok` means that `written` bytes were stored and there
may be more. `Done` means that the page was already complete. Any other status
is final, and the bytes before it are an unfinished page. `Render` runs the
same engine. A piece may end inside a character.

| Limit | Value |
|---|---|
| Template source, `MaxSource` | 1,048,576 characters |
| Open blocks, `MaxDepth` | 32 |
| Names in one set of values, `MaxNames` | 128 |
| Length of a name, `MaxNameLength` | 64 |
| Names and data in one set of values, lists included, `MaxData` | 16 MiB |
| Output, `limits.output` | 16 MiB of UTF-8 by default |
| Tags run, counting each pass of a loop, and one more for every 8 names looked through, `limits.steps` | 2,000,000 by default |

In HTML a tag or attribute name may have 128 characters, and the attribute
names of one tag about 8,000 in all. [LIMITS.md](LIMITS.md) gives the reason for each number.

## Where a value may stand

| Place | Result |
|---|---|
| Text, `<title>`, `<textarea>` | Escaped |
| A quoted attribute known to be safe | Escaped |
| A quoted URL attribute such as `href`, `src`, `action` | Escaped, percent-encoded after `?` or `#`, and `Render` makes a bad scheme harmless |
| Inside `<script>`, `<style>`, `<iframe>`, `<noscript>` and the like | `UnsafeElement` |
| An unquoted attribute | `UnsafeUnquoted` |
| A tag name, an attribute name, or loose inside a tag | `UnsafeName` |
| A comment or declaration | `UnsafeComment` |
| `on...`, `style`, `srcset`, `srcdoc` and every attribute not listed as safe | `UnsafeAttribute` |
| Right after an unfinished `&name` or `&#` | `UnsafeReference` |

Escaping replaces `&`, `<`, `>`, `"` and `'` with `&amp;`, `&lt;`, `&gt;`,
`&quot;` and `&#x27;`. Python's `html.escape` does the same.

**Attributes** are safe only when this library lists them. The list in
`src/Template/Attributes.ob` has the common HTML and SVG ones, `aria-*` and
`data-*`. Names that scripts give a meaning, such as `data-on...`, `data-hx-...`
and `data-style`, are refused, and `data-href` and `data-src` are checked as URLs.
Elements that load or run things take fewer: `<script src>`, `<base href>`,
`<object data>`, `<embed src>`, `<iframe src>` and SVG's `<use href>` accept no value. `<link href>` needs a
literal harmless `rel` such as `canonical` or `icon`. `<meta content>` accepts
none beside `http-equiv`.

**URLs** may be relative or start with `http:`, `https:` or `mailto:`. The
check reads the whole attribute, page text and values together, as a browser
does. A scheme split over two values or hidden behind a tab is found. A URL
that the template spells out in full, without values, is not checked.
The template itself may also spell out `tel:`, as in `href="tel:{{phone}}"`.
A value can never supply any part of that scheme. If the template writes any other scheme before a value, as in
`href="sms:{{phone}}"`, `Compile` gives `UnsafeURL`.

### Links that a value makes unsafe

One bad link of one stranger does not cost the others their page. `Render` writes a character that does the harm as `%` and two
digits, and the status is `Ok`:

| Template | Value | Page |
|---|---|---|
| `href="{{link}}"` | `javascript:alert(1)` | `javascript%3Aalert(1)`, an address on your own site that does not exist |
| `href="{{link}}"` | `www.example.org:8080/me` | `www.example.org%3A8080/me`, since a browser takes the part before the colon for a scheme |
| `href="{{link}}"` | `page:2` | `page%3A2`, for the same reason. Write `./{{link}}` if the value is always a page of your own |
| `href="/{{page}}"` | `/evil.example` | `/%2Fevil.example`, on your own site and not on another |
| `href="/{{user}}/{{repo}}"` | nothing, then `evil.example` | `/%2Fevil.example`, since `//evil.example` would be another site |
| `href="https://{{host}}/{{page}}"` | nothing, then `evil.example` | `https://%2Fevil.example`, which is no address. A browser skips all slashes before a host |
| `href="https://good.example{{path}}"` | `@evil.example` | `https://good.example%40evil.example`, which is no address |

Two slashes name a host only where one piece of text has both: the template or one value. Anything between them ends the piece, even an
empty value or a block, so write your own `//` without one. An address that begins with a value may lead anywhere, since that value may be
a whole address. The values behind it cannot change its host with a slash or an `@`.

If a part of the path may be empty, put its slash into the block with it: `/{{lang}}/about` is changed when `lang` is empty,
`{{#if lang}}/{{lang}}{{/if}}/about` is not.

`Render` does not say that it did so. `RenderWithin` tells how many links it changed, and the value and the place of the first. That
value can be empty, as in the table. For a stream `LinksOf` does.

```oberon
T.Defaults(limits);
status := T.RenderWithin(page, values, limits, text, links, at);
IF (status = T.Ok) & (links.changed > 0) THEN
  log := T.Explain(Source, T.UnsafeURL, links.at) + ": " + links.value
END
```

`HasSafeScheme` looks at a whole address before it is set. It says nothing about where the address leads.

### A value in the middle of a URL

Before a `?` or `#` of the template, a value is only escaped for HTML. The library keeps the scheme and, in the cases above, the
host. The rest is up to the value:

| Template | Value | What the browser asks for |
|---|---|---|
| `href="/people/{{name}}"` | `../logout?now=1` | `/logout?now=1` |
| `href="https://good.example{{path}}"` | `.evil.example` | the host `good.example.evil.example` |
| `href="https://{{city}}.good.example/"` | `evil.example/` | the host `evil.example` |
| `href="mailto:{{address}}"` | `ada@example.org?bcc=eve@evil.example` | a mail that also goes to Eve |

So write the whole host yourself, not only `https:`, and a `/` behind it, and encode a value that is one part of the path. `EncodeSegment` of
`@oberon/uri` does that, and refuses `.` and `..`. For an address in `mailto:` use its `EncodeValue`. The library does not do either by
itself, because `href="/{{path}}"` with `people/ada` is as common, and `%2F` would break it.

**Queries and fragments.** When the template's own text has a `?` or `#`
earlier in the same URL, a value is percent-encoded. Everything but ASCII
letters, digits and `-._~` is encoded, as UTF-8. So with `q` set to `a&b=c`,

```html
<a href="/search?q={{q}}">
```

gives `/search?q=a%26b%3Dc`, one parameter. Do not encode such a value
yourself, or it is encoded twice. A value before that point is only
HTML-escaped, see above. To insert a ready-made query, set the whole URL as one value and
write `href="{{url}}"`.

An optional parameter is written the obvious way:

```html
<a href="/list{{#if page?}}?page={{page}}{{/if}}">
```

Only the template's text decides this, never a value. After that `{{/if}}` it
is open whether there was a `?`. A further value in the same URL would be
refused with `UnsafeBlock`, unless the template first writes a `?` or `#`.
Likewise each value in a loop must be encoded the same way on every pass, so
`{{#each parts}}{{name}}?{{/each}}` is refused in a URL.

**Blocks.** Every path through a block must leave the page in the same place.
A block may hold whole elements, part of a quoted value, or, for `if`, whole
attributes: `<option {{#if chosen}}selected{{/if}}>`.

**Refused markup.** `Compile` returns `Markup` for HTML that parsers can read
in two ways, even without a value nearby. Examples are a repeated attribute, a no-break space between attributes,
a stray quote in a tag, a quote or `=` in an unquoted value, an end tag with attributes, `<!-->`, `<![CDATA[`, `<` inside `<title>` or
`<textarea>`, an unclosed element inside `<svg>` or `<math>`, `/>` inside `<math>`, and `<script`
after `<!--` inside a script. A page must also end with no tag, comment,
script or `<svg>` left open.

## Statuses

| Status | Meaning |
|---|---|
| `Ok` | Success |
| `Done` | From `Next`: the page is complete |
| `Syntax` | A tag is malformed or matches no open block |
| `Truncated` | The source ends inside something; `at` is where that began |
| `Markup`, `UnsafeElement`, `UnsafeComment`, `UnsafeName`, `UnsafeUnquoted`, `UnsafeAttribute`, `UnsafeReference` | See above |
| `UnsafeBlock` | A block stands where it cannot, or its paths end in different places. At a value: a block decides whether it follows a `?` |
| `UnsafeURL` | The template itself gives a URL with a value another scheme, such as `sms:`. From `Compile`, or from `Render` if several blocks make the scheme together |
| `MissingValue` | No value for a name without `?` |
| `WrongKind` | A list or flag used as text, or something else used as a list |
| `InvalidName`, `TooManyNames`, `NoList` | From `Check`, `Render` and `Open`: a value could not be set |
| `TooLarge` | The template, or from `Check`, `Render` and `Open` the values, are too large |
| `TooDeep` | Too many open blocks or SVG elements |
| `OutputLimit`, `StepLimit` | Rendering reached a limit |
| `InvalidRange` | A negative limit, or a part that is empty or outside `dst` |
| `NotCompiled` | The template variable never had a successful `Compile` |

No call traps on bad input. Running out of memory traps, as it does for any
`STRING` in Oberon.

## Not supported

- Values inside JavaScript or CSS. Put them in a `data-` attribute instead.
- Cleaning HTML written by others. It can only be shown as text.
- Checking that a page is valid HTML, or that it is sent as UTF-8. Send it so.
- Number, date and language formatting. Format the text before setting it.
- Heap-free use. Templates and values are `BYTES` underneath.

Browsers drop a line break directly after `<textarea>` or `<pre>`. If a value
there may start with one, put a line break of your own before the tag.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-template.git
cd oberon-template
gritpack sync
oberon run --member tests
oberon run --member tests/limits
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## How it was checked

The tests of this version ran on macOS on arm64 with Oberon 1.2.0 and 1.3.1, with and without `-O`.
Mistakes were planted in the library to see that these tests find them.

`tests/oracle` compares the library with stored results and with programs written in Oberon from this README and the HTML standard. Those
share no code with it:

- `Cases.ob` holds 80 templates with the results of a renderer in Python that used `html.escape`, and 120 pages with hostile
  values, encoded by `html.escape` and `urllib.parse.quote`. Those pages were also read with `html.parser` and html5lib.
- `Model.ob` renders templates in a second way. It gives the stored results, and the same results, errors and positions as
  the library for 1000 templates made from a seed.
- `Markup.ob` reads HTML as the standard says. 2000 pages of awkward HTML are made from a seed, with values in any place.
  The library accepts about 900 of them. Each of those is rendered with harmless and with hostile values, and read in four
  ways, with and without scripting and SVG. A hostile value must never change an element, an attribute name or a
  comment, or reach a script, an event handler or an address with another scheme. Which links are changed, and how, is worked out a
  second time.
- `Links.ob` puts 5000 links together from a few pieces: slashes, backslashes, dots, blanks, hosts, blocks, and values that are often empty.
  It reads each result as a browser does, and no two pieces may have made a host together.

The program takes another seed and count, `oberon run --member tests/oracle -- 7 8000`. Seeds 11 to 18 were run like this. All
templates were the same, no value left its place in the 29,708 pages that were accepted, and no two pieces made a host in 38,317 links.

`Markup.ob` itself was compared once with WebKit, the engine of Safari, on 10,000 of these pages, without scripting.
WebKit made the same tree of all but two. There it left out an `ONLOAD` that had no value.
WebKit also read 29,898 other links of a few pieces, in pages with `https:` and with `http:`. None led to a host that two pieces had made.
An earlier version of these tests, with `html.parser` and html5lib, read 295,000 accepted pages. None failed.
