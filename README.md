# K-chain

K-chain is a proof-of-stake blockchain project written in Rust. The
[core crate](crates/core/) defines chain rules independently of networking.
The [network crate](crates/network/) is intended to support libp2p for full
nodes and Iroh for lite nodes, with a [bridge](examples/bridge/) between them.

Licensed under the [MIT License](LICENSE).