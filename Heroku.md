How to deploy ExMoney to Heroku.

* Go to [heroku.com](https://heroku.com) and create a new app.
* Follow Heroku's instructions and install a [toolbelt](https://toolbelt.heroku.com/).
* On your machine clone `ExMoney` repository, go to the cloned `ex_money` directory and switch to `heroku` branch: `git checkout heroku`. Currently `master` branch is not Heroku compatible. 
* Login to Heroku using `heroku login` command.
* Setup remote: `heroku git:remote -a [your-app-name-on-heroku]`
* Set Elixir toolbelt for Heroku `heroku config:set BUILDPACK_URL="https://github.com/HashNuke/heroku-buildpack-elixir.git"`
* Add Phoenix Static buildback: `heroku buildpacks:add https://github.com/gjaldon/heroku-buildpack-phoenix-static.git`
* Add Database addon: `heroku addons:create heroku-postgresql:hobby-dev`
* Run `mix phoenix.gen.secret` and then set the value of this command as an ENV variable: `heroku config:set SECRET_KEY_BASE="[result from phoenix.gen.secret]"`
* Grab `CLIENT ID` value from [Saltedge Profile page](https://www.saltedge.com/clients/profile/secrets) and set it as ENV variable: `heroku config:set CLIENT_ID=[your client id value]`
* Grab `SERVICE SECRET` value from [Saltedge Profile page](https://www.saltedge.com/clients/profile/secrets) and set it as ENV variable: `heroku config:set SERVICE_SECRET=[your service secret value]`
* Set Saltedge private key ENV 
```
key=$(cat saltedge_private.pem)
heroku config:set SALTEDGE_KEY="$key"
```
* Set HOME_URL: `heroku config:set HOME_URL="your-heroku-url"`. Please note that URL should not contain http(s) prefix. For example: `heroku config:set HOME_URL="my-ex-money-app.herokuapp.com"`
* Set timezone for your heroku server, for example `heroku config:add TZ="Europe/Berlin"`
* Deploy! `git push heroku heroku:master`
* Run migrations: `heroku run mix ecto.migrate`
* Restart an app: `heroku restart -a [your app name]`
* Go to [your-app-name].herokuapp.com/settings/user and fill in `Customer ID` field with value from [customers page](https://www.saltedge.com/clients/customers)
