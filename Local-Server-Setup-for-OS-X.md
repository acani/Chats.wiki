### Servers

*Note: Start the servers in the order listed below so that the port numbers they're assigned match up with those hardcoded in the clients.*

1. Install [Homebrew][1]
2. Install Ruby

        brew install ruby
        gem update --system
        gem update
        gem clean

3. Install [Foreman][2]

        gem install foreman

#### Database Server

In a new tab, `cd Servers/Database`

1. Install [PostgreSQL][3]

        brew install postgresql

2. Start PostgreSQL

        foreman start

    Press Command-. to stop.

3. (Re)initialize the `chats` Database

    *Note: Do this for your changes to any of the `.sql` files to take effect.*

    *Warning: this will delete all data stored in the `chats` database.*

    1. Start PostgreSQL.

    2. If PostgreSQL is already running, ensure all client connections to the `chats` database are closed. You can force this by stopping and then starting PostgreSQL.

    3. In a new tab, run `rake psql` to (re)create the `chats` database and its extensions, tables, and functions. Then, you can connect by running `psql chats`.

#### REST Server

In a new tab, `cd Servers/REST`

1. `bundle install`
2. `cp .env.example .env`
3. `foreman start`

To test it, run `rake test` in a separate Terminal tab.

#### Chat Server

In a new tab, `cd Servers/Chats`

1. `brew install node`
2. `npm install`
3. `foreman start`

*Note: To configure the clients to talk to your local servers, uncomment any lines containing the word `localhost` and restart.*


  [1]: http://brew.sh
  [2]: https://github.com/ddollar/foreman
  [3]: http://www.postgresql.org