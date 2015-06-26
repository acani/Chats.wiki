### Database Servers

#### Setup

During the REST server's first deployment, Heroku automatically creates a PostgreSQL database.

#### Deployment

To upload your `chats` database to Heroku, make sure its running locally, then run

    heroku pg:push chats DATABASE_URL

### REST Servers

#### Setup

    cd Servers/REST

Create a Heroku app

    heroku apps:create your-app-name

Or, if you already have one, just add it as a remote

    heroku git:remote -a your-app-name

#### Deployment

    git push heroku master

#### See Also

* https://devcenter.heroku.com/articles/git#creating-a-heroku-remote
* https://devcenter.heroku.com/articles/heroku-postgresql