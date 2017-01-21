This section describes and justifies the libraries and programming languages
used in this project.

# Server/Client
The server and client are written in [Rust](http://rust-lang.org/). Rust is a
systems programming language with a focus on safety and speed. Using Rust to
write the server allows us to guarantee its correct behaviour in a high
concurrency environment. As a result, there are no race conditions or
segmentation faults.

The server is implemented
using
[Pencil](https://github.com/fengsp/pencil),
[Hyper](https://github.com/hyperium/hyper) and [Serde](https://serde.rs/). Hyper
is an HTTP library which offers an HTTP client and server. Serde is a
serialization framework used to process JSON objects. Pencil is a micro web
framework inspired by [Flask](http://flask.pocoo.org/) and allows us to easily
define REST endpoints and handlers on a server. Pencil uses Hyper to define the
server but doesn't have a client module so Hyper is used to provide that
functionality.

The server accepts connections into a worker pool with a customizable number of
threads and passes the request to the handler. In Pencil the number of worker
threads is set by the amount of available cores.

<!-- TODO: The client is implemented using Hyper to perform REST calls. -->

# Browser
The browser code is written in JavaScript.

# Database
The database is written in [Ruby](https://www.ruby-lang.org/en/).
