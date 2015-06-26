### Database & REST Servers

    cd Servers/REST

#### Setup

Create a Heroku app

    heroku apps:create your-app-name

Or, if you already have one, just add it as a remote

    heroku git:remote -a your-app-name

#### Deployment

* Database Server

    Make sure its running locally, then run

        heroku pg:push chats DATABASE_URL

* REST Server

        git push heroku master

#### See Also

* https://devcenter.heroku.com/articles/git#creating-a-heroku-remote
* https://devcenter.heroku.com/articles/heroku-postgresql