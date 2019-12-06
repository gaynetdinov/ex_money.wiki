How to setup ExMoney to run it locally

* Install [elixir](http://elixir-lang.org/install.html)
* Install `postgres` database
* Clone `ExMoney`: `git clone https://github.com/gaynetdinov/ex_money.git`
* Go to `ex_money` folder and Copy `config/dev.secret.exs.example` as `config/dev.secret.exs` and change Saltedge and database credentials. 
* run `mix deps.get` to install all dependencies. 
Grab you CLIENT_ID and SERVICE_SECRET on [Profile page](https://www.saltedge.com/clients/profile/secrets).
* Run `mix ecto.create` and `mix ecto.migrate`
* Generate RSA keys according to [instruction](https://docs.saltedge.com/guides/signature/) and put private key to `lib/saltedge_private.pem`
* Install `nodejs` version `5.0.0`
* Install nodejs dependencies and brunch
```
npm install
npm install -g brunch
```
* Run `mix phoenix.server`
* During the first run ExMoney will ask you to create a first user
* Open `localhost:4000` for desktop version or `localhost:4000/m` for mobile version