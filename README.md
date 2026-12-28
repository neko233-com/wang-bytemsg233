# wang-bytemsg233

English | [简体中文](README-CN.md)

Wire codec subset for the bytemsg233 format: varint, zigzag sint, field tags, length-delimited strings/bytes, fixed32/fixed64 (little-endian). No schema compiler.

## Checked full-width scalar API

Use `WriteUnsignedVarint` / `ReadUnsignedVarint`,
`WriteUnsigned64Field`, and `WriteUnsignedFixed64` /
`ReadUnsignedFixed64` / `WriteUnsignedFixed64Field` for complete uint64 values.
`WriteSint64` / `ReadSint64` represent both int64 extrema using unsigned ZigZag.
The old signed `WriteVarint` and `WriteUint64Field` now reject negative
inputs rather than silently encode zero. `ReadVarint` retains the signed
two's-complement view; use the unsigned reader for unsigned fields.

Check `WriterOk` and `ReaderOk` before using output. Error fields are sticky:
invalid field tags, unsupported wires, malformed hex, overflow and truncated
fields fail; malformed reader values retain their original cursor. `Eof` stops
after error so callers must also inspect `ReaderOk`. `SkipField` supports all
four supported scalar wire types. Tag numbers are restricted to 1–536870911.
Text decoding does not claim strict UTF-8 and this library does not implement
schema generation, packed/block layouts, or the complete ByteMsg233 protocol.

## Validation

Wang 1.0.9 macOS arm64: VM and native each passed 9/9:
`wang test tests --strict -j 1`, `wang test tests --native --strict -j 1`.

The scalar golden fixture in `tests/BoundedWire.test.wang` is independently
encoded and decoded by the exact [Go reference revision](https://github.com/neko233-com/bytemsg233/tree/db7f9cf221cc10c3cad22632b0abbb1ba3451d0e)
using its public encoder.go and decoder.go. Fields contain uint64 maximum,
signed int64 minimum, uint64 fixed64 maximum and signed int64 maximum.
Both Go tests passed, and Wang tests produce/decode the same bytes.
This is a scalar golden parity check, not full cross-language generated-code
or runtime conformance.
