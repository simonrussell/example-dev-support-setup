# Example dev setup

This shows how I use Docker and Mise to manage my local dev setup.  The basic idea is that
you run the app the normal way, but all the support stuff is in Docker containers.  In this example
that's limited to just Postgres.  It's an extract from one of the codebases I work on.  I'm sure some
stuff could be improved, but this is what I use every day for development.  Suggestions welcome!

(There's mention of Elixir in a couple of places but this could work for anything.)

## Mise

This is pretty basic, and obviously is customised for the app.  All secret env vars go in `.mise.local.toml` which
isn't checked into source control.  Anything less sensitive should go in the main `.mise.toml` file.

To set things up, run `mise install`.  (It's assumed Docker and Docker Compose are already installed.)

The main app is run using `mise server`, and all the support containers are started using Docker Compose by
running `mise support`.

## Docker (Compose)

All the containers are run with a bridge network, this makes it easy to communicate between them (and to the
host machine), and also means you can run things on normal ports.  Sometimes I run a Caddy container so I
can use HTTPS in local development.

### `myappname`

Obviously this one gets renamed :)  It's not usually running, but it's there to allow running the app in a
production-like environment.  (For Elixir this uses the same Dockerfile from production.)

You can probably remove the static IP on this; I have DNS entries set up which is why it's got a fixed IP.

### `postgres`

What you think...

### `postgres-tools`

This is the same image as `postgres` but without the IP address set, so you can spin up commands like `psql` without
a clash.

## `support` scripts

### `build`

Runs `docker-compose build`.  You don't generally need to run this.

### `dbconsole`

Quick script to start `psql` in a `postgres-tools` container and connect to the right database.

### `destroy`

Destroys all containers and volumes.

### `docker-compose`

Utility that is used in the other scripts.

### `myappname`

Start a new container based on the `myappname` definition.

### `postgres`

Start a new container based on the `postgres` definition.

### `start`

Start all the support containers (this is what `mise support` runs).  If you supply `--server` option
it'll also run a `myappname` container.  (Note that if you add another support container you'll need to add
it in here in the list to run.)

