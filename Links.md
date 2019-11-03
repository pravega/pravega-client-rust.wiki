## Rust language concepts

## Guides
* [A C# calling Rust guide](https://blog.datalust.co/rust-at-datalust-how-we-integrate-rust-with-csharp/) - [Code  example based on post](https://github.com/KodrAus/rust-csharp-ffi)
* [Another C# calling Rust guide](https://dev.to/living_syn/calling-rust-from-c-6hk)
* [Rust calling C# code](https://medium.com/@chyyran/calling-c-natively-from-rust-1f92c506289d)
* [FFI examples](https://github.com/alexcrichton/rust-ffi-examples)
* [Passing data into a Go channel from native code](https://github.com/matiasinsaurralde/cgo-channels)

## FFI tools
* C/C++ - [cbindgen](https://github.com/eqrion/cbindgen)
* C/C++ - [rust-bindgen](https://github.com/rust-lang/rust-bindgen)
* Node.js - [neon](https://github.com/neon-bindings/neon)
* Python - [PyO3](https://github.com/PyO3/PyO3)
* Wasm - [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen)
* C# code gen utilities - [translator](https://crates.io/crates/translator) or [oaidl](https://docs.rs/oaidl/0.2.1/oaidl/). -- might not need either of these, as we will be writing a non-trivial amount of C# code to create the interface.

## Useful libraries
* Netty equivalent - [tokio](https://github.com/tokio-rs/tokio)
* Bytes manipulation - [bytes](https://crates.io/crates/bytes)
* Serialization tools - [serde](https://crates.io/crates/serde)
* Lombok like - [derive_more](https://crates.io/crates/derive_more), [derivative](https://mcarton.github.io/rust-derivative/), [derive_builder](https://crates.io/crates/derive_builder). -- might not need as Derive already covers most common things.
* gRPC client - [tonic](https://github.com/hyperium/tonic)
* Command line args parser - [structopt](https://docs.rs/structopt)
* [List of commonly used libraries](https://tkaitchuck.github.io/Rust4JavaDevelopers/cargo.html#dependencies)
* Oauth client - [oidc](https://docs.rs/oidc)

## Build tools
* Linter - https://crates.io/crates/clippy
* Code formatter - https://github.com/rust-lang/rustfmt
* Licence audit - https://crates.io/crates/cargo-license
* Security audit - https://rustsec.org/
* Randomized testing - https://crates.io/crates/quickcheck and https://crates.io/crates/proptest
* Failure injection - https://crates.io/crates/fail
* Model testing - https://docs.rs/model/
* Code coverage - https://crates.io/crates/cargo-tarpaulin
* Profiler - https://github.com/svenstaro/cargo-profiler
* Flame graphs - https://crates.io/crates/flamegraph
* Comparison of mocking libraries - https://asomers.github.io/mock_shootout/
* Travis integration - https://crates.io/crates/cargo-travis

## Other (mostly possible future integrations)
* Cargo wasi command - https://alexcrichton.github.io/cargo-wasi/index.html
* FastSpark - https://github.com/rajasekarv/native_spark
* Gstreamer - https://github.com/sdroege/gstreamer-rs
