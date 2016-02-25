How to deploy ExMoney to Heroku.

1. Go to [heroku.com](https://heroku.com) and create a new app.
2. Follow Heroku's instructions and install a [toolbelt](https://toolbelt.heroku.com/).
3. On your machine clone `ExMoney` repository, go to the cloned `ex_money` directory and switch to `heroku` branch: `git checkout heroku`. Currently `master` branch is not Heroku compatible. 
4. Login to Heroku using `heroku login` command.
5. Setup remote: `heroku git:remote -a [your-app-name-on-heroku]`
6. Set Elixir toolbelt for Heroku `heroku config:set BUILDPACK_URL="https://github.com/HashNuke/heroku-buildpack-elixir.git"`
7. Add Phoenix Static buildback: `heroku buildpacks:add https://github.com/gjaldon/heroku-buildpack-phoenix-static.git`
8. Add Database addon: `heroku addons:create heroku-postgresql:hobby-dev`
9. Run `mix phoenix.gen.secret` and then set the value of this command as an ENV variable: `heroku config:set SECRET_KEY_BASE="[result from phoenix.gen.secret]"`
10. Grab `CLIENT ID` value from [Saltedge Profile page](https://www.saltedge.com/clients/profile/secrets) and set it as ENV variable: `heroku config:set CLIENT_ID=[your client id value]`
11. Grab `SERVICE SECRET` value from [Saltedge Profile page](https://www.saltedge.com/clients/profile/secrets) and set it as ENV variable: `heroku config:set SERVICE_SECRET=[your service secret value]`
12. Set Saltedge private key ENV: 
```
key=$(cat saltedge_private.pem)
heroku config:set SALTEDGE_KEY="$key"
```
13. Deploy! `git push heroku heroku:master`
14. Run migrations: `heroku run mix ecto.migrate`
15. Create a user: 
```
heroku run iex -S mix

iex(1)> ExMoney.User.create_changeset(%ExMoney.User{}, %{name: "your name", email: "your email", password: "your password"}) |> ExMoney.Repo.insert!
```
16. Restart an app: `heroku restart -a [your app name]`


