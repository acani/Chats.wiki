### Servers

*Note: After setting up all three servers, you can start them by running `foreman start` from the `Servers` directory.*

1. Install [Homebrew][1]
2. Install Ruby

        brew install ruby
        gem update --system
        gem update
        gem clean

3. Install [Foreman][2]

        gem install foreman

#### Database Server

1. Install [PostgreSQL][3]

        brew install postgresql

2. Start PostgreSQL

        cd Servers
        foreman start database

    Press Command-. to stop.

3. (Re)initialize the local `acanichats` Database

    *Note: This causes changes made to any of the `.sql` files to take effect.*

    *Warning: This deletes all data stored in the local `acanichats` database.*

    1. Start PostgreSQL.

    2. If PostgreSQL is already running, ensure all client connections to the `acanichats` database are closed. You can force this by stopping and then starting PostgreSQL.

    3. In a new tab, `cd` to `Servers/Database` and run `make reset` to (re)create the local `acanichats` database and its extensions, tables, and functions. Then, you can connect to it by running `psql acanichats`.

#### REST Server

* In `Servers`, run `cp .env.example .env`
* In `Servers/REST`, run:

        bundle install
        foreman start rest

To test it, run `make test` in a separate Terminal tab.

#### Chat Server

In a new tab, `cd Servers/Chats`

* `brew install node`
* In `Servers/Chat`, run `npm install`
* In `Servers`, run `foreman start chat`

- - -

### Clients

To configure clients to talk to the local REST server, uncomment any lines containing the word `localhost` and restart.

#### iPhone

Drag & drop the self-signed SSL certificate file located at `Servers/REST/config/ssl/server.crt` onto the running iPhone Simulator window.


  [1]: http://brew.sh
  [2]: https://github.com/ddollar/foreman
  [3]: http://www.postgresql.org
