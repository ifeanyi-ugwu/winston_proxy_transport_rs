# winston_proxy_transport

**This crate is no longer developed**, and this repository is archived.

Copying entries from one transport to another is now the
[`winston_transport::proxy`](https://docs.rs/winston_transport/latest/winston_transport/proxy/) module,
from `winston_transport` 0.8, developed in
[winston_logger_rs](https://github.com/ifeanyi-ugwu/winston_logger_rs).

The module does not replace `ProxyTransport` one for one. It has no wrapper transport that moves
entries on a timer. Call `pipe_to_ingest` or `fan_out_to_ingests` when entries are to be moved.

The code here is version 0.4.0. The later releases, 0.4.1 and 0.4.2, are on
[crates.io](https://crates.io/crates/winston_proxy_transport).
