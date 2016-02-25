How to setup ExMoney to run it locally

* Clone `ExMoney`
* Install [elixir](http://elixir-lang.org/install.html)
* Go to `ex_money` folder and run `mix deps.get` to install all dependencies.
* Run `mix ecto.migrate`
* Run `mix phoenix.server`
* Open `localhost:4000` for desktop version or `localhost:4000/m` for mobile version.