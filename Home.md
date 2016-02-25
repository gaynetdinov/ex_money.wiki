## How to start using `ExMoney`

To start using `ExMoney` you will need to create a Saltedge account and to deploy `ExMoney` to your server(VPS or Heroku).

1. Go to [saltedge.com](https://www.saltedge.com/clients/sign_up) and register a new account.
2. Generate a pair of RSA keys according to [instructions](https://docs.saltedge.com/guides/signature/), public key should be pasted on [Profile page](https://www.saltedge.com/clients/security/edit) and private key should be located in `lib/saltedge_private.pem`. 
3. [Run ExMoney locally](Run-ExMoney-locally)
4. To make sure that you've set all credentials and RSA keys correctly, run the following command in console(`iex -S mix`):  
`iex(5)> ExMoney.Saltedge.Client.request(:get, "countries")`  
You should get a list of country codes.
5. 

Deployment instructions

* [Heroku](Heroku)
* VPS