### Database Servers

#### Setup

First, deploy the REST server (below). During the first deployment of the REST server, Heroku will automatically add on an accompanying PostgreSQL database.

#### Deployment

To upload your `chats` database to Heroku, make sure its initialized and running locally, then run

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