### Database Servers

#### Setup

First, set up and deploy the REST server (below). During the first deployment of the REST server, Heroku will automatically add on an accompanying PostgreSQL database.

#### Deployment

Initialize and run the `chats` database locally, then push it to Heroku

    heroku pg:push chats DATABASE_URL

### REST Servers

#### Setup

    cd Servers/REST

Create a Heroku app

    heroku apps:create your-app-name

Or, if you already have one, just add it as a remote

    heroku git:remote -a your-app-name

Set config vars for AWS

    heroku config:set AWS_REGION=your_aws_region \
                      AWS_ACCESS_KEY_ID=your_aws_access_key_id \
                      AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key

#### Deployment

    git push heroku master

### See Also

#### Heroku Dev Center

* https://devcenter.heroku.com/articles/git#creating-a-heroku-remote
* https://devcenter.heroku.com/articles/config-vars
* https://devcenter.heroku.com/articles/heroku-postgresql

### Heroku Help Commands

* `heroku help`
* `heroku help apps`
* `heroku help config`
* `heroku help pg`