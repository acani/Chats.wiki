### Servers

1. Install [Homebrew][1]

2. Install [Ruby][5]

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

    In a separate Terminal window, run:

        postgres -D /usr/local/var/postgres

    *Note: Pressing Command-. stops PostgreSQL.*

    Minimize the window.

3. (Re)initialize the local `acani_chats_development` & `acani_chats_test` databases

    *Note: This causes changes made to any of the `.sql` files to take effect.*

    *Warning: This deletes all data stored in both local databases.*

    Start PostgreSQL. Or, if PostgreSQL is already running, close all client connections to both databases, or just stop and restart PostgreSQL.

    To (re)creates the local databases and their extensions, tables, and functions, run:

        cd Servers/Database
        make                 # resets both databases
        make development     # resets just the development database
        make test            # resets just the test database

    *Note: running `psql acani_chats_development` connects you to the local development database.*

#### REST Server

1. Set up the server

        cd Servers/REST
        cp .env.example .env
        bundle install

2. Run the tests

        make test

3. Start the server

        foreman start

#### Chat Server

1. Install [Node.js][4]

        brew install node

2. Set up the chat server

        cd Servers/Chats
        npm install

3. Run the chat server

        foreman start

- - -

### Clients

To configure clients to talk to the local REST server, uncomment any lines in the client code containing the word `localhost` and restart.

#### iPhone

Drag & drop the self-signed SSL certificate file located at `Servers/REST/config/ssl/server.crt` onto the running iPhone Simulator window.


  [1]: http://brew.sh
  [2]: https://github.com/ddollar/foreman
  [3]: http://www.postgresql.org
  [4]: https://nodejs.org/en/
  [5]: https://www.ruby-lang.org/en/
