# tajuk

tajuk is an encoder and decoder for embedded `data:` addresses, inlining little assets and recovering them from markup.

## When inlining helps

Embedding a small graphic avoids a round trip, but a big payload delays the first paint. Encoding overhead and lost independent caching move the break-even point down. Both figures are shown to inform the decision.

## Usage

```sh
tajuk encode dot.png
tajuk inline theme.css -o theme.built.css --under 4kb
tajuk extract legacy.html --to recovered/
```

Inlining rewrites stylesheet references for assets under your threshold.

## SVG specifics

For vector images, escaping a few symbols beats base64 both raw and after gzip. It measures both and keeps the lighter. Attribute quoting is adjusted to nest safely in CSS.

## Media types

The type is decided from the file's leading bytes and the extension is used only as a fallback. A wrong type makes some browsers ignore the resource with no console message. Textual payloads declare their encoding.

## Extraction

Recovery saves every blob under a content derived name and points the source at it. Identical payloads are written once, which often reveals the same image pasted into a stylesheet a dozen times. Malformed values are reported with their position and left in place.

## Report

Every asset is listed with raw, encoded and net compressed impact. A negative saving is flagged. Preview without changes is available.

## CSP impact

A content security policy without `data:` in the image or font source list will block inlined assets. A note is printed, and widening script sources that way is advised against.

## Process result

Zero for complete runs, one for partial, two for absent files.

## Source maps

Line numbers in the stylesheet are preserved because each replacement stays on its line, so existing source maps remain roughly correct.

## Installing

It is a single script with no dependencies. Image dimensions are not altered and no recompression takes place; run your image optimiser first.

## Fonts

Web fonts are rarely worth inlining, since even a subset is large and delays every visitor's first paint, including those who already have it cached. The tool excludes them unless `--fonts` is passed.

## Batch encoding

Given a directory, `encode` emits a JSON map from filename to URI, convenient for a build step that generates a module of embedded icons. The keys are sorted so the output does not churn between builds.

## Limits in practice

Some older tools truncate very long attribute values, and email clients vary widely in whether they show inlined images at all. For messages, attached images referenced by content id are the more reliable route.

## Verifying

Test the result with source assets renamed, to prove no leftover references remain.

## Encoding check

A round trip confirms every payload matches its file prior to saving.
