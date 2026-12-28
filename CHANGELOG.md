# Changelog

## 1.0.0 (not released yet)

The first release.

- Compile HTML and plain-text templates with values, loops, conditions and comments.
- Escape values for their place, check URL schemes, and refuse unsafe places when compiling.
- Percent-encode values in the query or fragment of a URL.
- Make a link harmless that a value would give another scheme or host, and tell which, instead of giving no page.
- Ask `HasSafeScheme` whether an address may stand in a link.
- Take the number 0 from `SetInt` for false in `{{#if}}`.
- Render whole texts, or stream bytes into caller ranges of any size.
