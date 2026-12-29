nmea_codec
==========

A codec for sentences such as those defined by `NMEA 0183` or `IEC 61162-1`,
with support for tag blocks and encapsulated messages such as sentences used for `AIS`.

The crate defines native message for well-known formats.
Others are mapped to generic types enabling support for unrecognized messages.
Messages are modeled in a Rust-native form, using the `uom` crate to improve type safety.
Conversion to text is performed during encoding and decoding.
The implementation also supports `Proprietary` and `Query` sentences.

Encodes and decodes sentences to `BytesMut` buffers using the Tokio codec framework.
The implementation does not require an async runtime but does require an allocator.

The `ais` feature enables binding to type-safe messages; if this feature is not enabled then
AIS messages are mapped to generic sentences.

# Building
The `ais` feature's crates come from [ais_rs](https://github.com/aeolionics-rs/ais_rs) on GitHub.
To build against changes to it not yet pushed, point it at a checkout in an untracked
`.cargo/local.toml`, as `.cargo/config.toml` shows.

# License and Contributions
Released under Apache License V2.0.
