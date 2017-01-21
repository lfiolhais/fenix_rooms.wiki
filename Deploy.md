This section describes how you can deploy all the necessary components for the
Fenix Rooms web service locally or in the cloud
using [Heroku](https://www.heroku.com/).

# Local

## Server<a name="server-local"/>

## Database<a name="database-local"/>

# Cloud

## Server<a name="server-cloud"/>
The server is implemented in Rust and deployed in Heroku. To deploy the server
follow these steps:

1. [Install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) the
Heroku CLI and login

```
$ heroku login
```

2. Clone the repository to your computer and cd into it

```
$ git clone https://github.com/lfiolhais/fenix_rooms.git && cd fenix_rooms
```

3. Create the app. Rust isn't officially supported by heroku so a
custom [buildpack](https://github.com/emk/heroku-buildpack-rust) is required.
The buildpack will install all necessary tools to build a Rust application.

```
$ heroku create --buildpack https://github.com/emk/heroku-buildpack-rust.git
```

4. Deploying the server can be done using

```
$ git push heroku master
```

## Database<a name="database-cloud"/>
