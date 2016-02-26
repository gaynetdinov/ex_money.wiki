How to setup ExMoney to run it locally

* Clone `ExMoney`
* Install [elixir](http://elixir-lang.org/install.html)
* Go to `ex_money` folder and run `mix deps.get` to install all dependencies.
* Run `mix ecto.migrate`
* Create `config/dev.secret.exs` with the following content:
```
use Mix.Config

config :ex_money,
  saltedge_client_id: "your client id",
  saltedge_service_secret: "your service secret"
```
Grab you CLIENT_ID and SERVICE_SECRET on [Profile page](https://www.saltedge.com/clients/profile/secrets).
* Generate RSA keys according to [instruction](https://docs.saltedge.com/guides/signature/) and put private key to `lib/saltedge_private.pem`
* Install `nodejs` version `5.0.0`
* Run `mix phoenix.server`
* Open `localhost:4000` for desktop version or `localhost:4000/m` for mobile version.