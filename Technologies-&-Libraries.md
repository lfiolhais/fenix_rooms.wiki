# Technologies & Libraries
This section describes and justifies the libraries and programming languages
used in this project.

## Server
The server is written in [Rust](http://rust-lang.org/). Rust is a systems
programming language with a focus on safety and speed. Using Rust to write the
server allows us to guarantee its correct behaviour in a high concurrency
environment. As a result, there are no race conditions or segmentation faults.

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
The browser code is written in JavaScript. The only special point worth mentioning is that we'll make special use
of [Ajax](https://developer.mozilla.org/en-US/docs/AJAX) in order to make
requests to the server and the JSON library to process it.

## Database
The database is written using [Ruby](https://www.ruby-lang.org/en/)
and [PostgreSQL](https://www.postgresql.org/). Ruby is a dynamic, reflective,
object-oriented, general-purpose programming language, it is also open-sourced.
Its main objective is to balance functional programming with imperative
programming.

The database uses [Ruby on Rails](http://rubyonrails.org/), which is a
server-side web application framework. Rails is a model-view-controller (MVC)
framework, providing several tools to make the process of creating web apps more
agile. Since this is simply an endpoint to be used for the database and we will
not be serving html pages, we will not make use of the View part of Rails.

Ruby libraries are called Gems. We’ll be using the rails (as described
before), [puma](https://github.com/puma/puma)
and [pg](https://deveiate.org/code/pg/) Gems. Rails as we said is a server-side
web application framework, puma is the server that will be running the
application and pg is the PostgreSQL gem that enables some abstraction when
interacting with the actual database.
