# Deploy
This section describes how one can deploy all the necessary components for the
Fenix Rooms web service locally or in the cloud
using [Heroku](https://www.heroku.com/).

## Local
This subsection describes steps to build and run the server and database locally.

### Server<a name="server-local"/>
To build and use the server locally Rust needs to installed. To install Rust run
```
$ curl https://sh.rustup.rs -sSf | sh
```

The following tools will be installed:

* `rustup` => manager of Rust versions (stable, beta and nightly),
* `rustc` => Rust compiler,
* `cargo` => Rust build tool.

Currently the server can only be built using Rust beta. This is due to the
usage of macros from the Serde library to ease the processing of JSON objects.
This is the only feature used from the beta compiler. This feature is
stabilized and it will be release in the next stable update on the 2nd of
February.

To install the beta compiler run `$ rustup install beta` and to always use beta
in the project folder run `$ rustup override set beta`. From now on every Rust
tool will use its beta version when called from the project's directory. To
build the server run `$ cargo build` and to execute it run `$ cargo run`. The
server will start on address `127.0.0.1` on port `8080`. To generate the
documentation locally run `$ cargo docs --no-deps`.

### Database<a name="database-local"/>
To build and use the database locally ruby has to be installed, this can be done
by following the installation process at
the [ruby](https://www.ruby-lang.org/en/downloads/) official page.

Afterwards, clone the repository and install the required gems.
```
$ git clone https://github.com/FranciscoMLeal/asint-ruby.git && \
cd asint-ruby && bundle install
```

To run the server just use the server option for the rails command. This will
create a local running server using Puma on the port 3000 (by default).

```
$ rails server
```

## Cloud
This subsection describes steps to deploy the server and database in the cloud
using Heroku.

### Server<a name="server-cloud"/>
The server is implemented in Rust and deployed in Heroku. To deploy the server
follow these steps:

1. [Install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) the
Heroku CLI and login

    ```
    $ heroku login
    ```

2. Clone the repository and cd into it

    ```
    $ git clone https://github.com/lfiolhais/fenix_rooms.git && cd fenix_rooms
    ```

3. Create the app. Rust isn't officially supported by heroku so a
custom [buildpack](https://github.com/emk/heroku-buildpack-rust) is required.
The buildpack will install all necessary tools to build a Rust application.

    ```
    $ heroku create --buildpack https://github.com/emk/heroku-buildpack-rust.git
    ```

4. Deploying the server can be done running

    ```
    $ git push heroku master
    ```

### Database<a name="database-cloud"/>
Assuming the database repository has already been cloned and the heroku CLI
installed, following commands suffice.

```
$ heroku create
```

and

```
$ git push heroku master
```
