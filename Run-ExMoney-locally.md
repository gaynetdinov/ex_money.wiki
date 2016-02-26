How to setup ExMoney to run it locally

* Install [elixir](http://elixir-lang.org/install.html)
* Install `postgres` database
* Clone `ExMoney`: `git clone https://github.com/gaynetdinov/ex_money.git`
* Go to `ex_money` folder and run `mix deps.get` to install all dependencies.
* Copy `config/dev.secret.exs.example` as `config/dev.secret.exs` and change Saltedge and database credentials.  
Grab you CLIENT_ID and SERVICE_SECRET on [Profile page](https://www.saltedge.com/clients/profile/secrets).
* Run `mix ecto.migrate`
* Generate RSA keys according to [instruction](https://docs.saltedge.com/guides/signature/) and put private key to `lib/saltedge_private.pem`
* Install `nodejs` version `5.0.0`
* Create a user
```
iex -S mix

iex(1)> ExMoney.User.create_changeset(%ExMoney.User{}, %{name: "your name", email: "your email", password: "your password"}) |> ExMoney.Repo.insert!
```
* Run `mix phoenix.server`
* Open `localhost:4000` for desktop version or `localhost:4000/m` for mobile version.
* Go to `http://localhost:4000/settings/user` and fill in `Customer ID` from [Saltedge Customer page](https://www.saltedge.com/clients/customers)