fintech-to-ynab is a web app, which needs to be hosted somewhere with internet access (so that Monzo or Starling can send requests to it). Below are some instructions on how to get started with it.

# Deploy the App

### Heroku

The easiest way to install Fintech to YNAB is by using Heroku.

1) Click this link to launch the app on [Heroku](https://heroku.com/deploy?template=https://github.com/scottrobertson/fintech-to-ynab/tree/v1)
2) Give the app a name. For example: "scott-fintech-to-ynab"
3) Setup the Environment Variables when prompted, including your YNAB account details
4) Once it's finished booting, go to Settings, and then Domains and certificates
5) Copy the domain for the next stage

# Connect your Bank

### Monzo

To get Monzo working with this app, you need to set up webhooks. To do that, follow the instructions below

1) Login to https://developers.monzo.com with your Monzo account.
2) Click "Register webhook" on the left
3) Paste the Heroku URL from above into the "URL" value of the Request Body, followed by /monzo. For example: "https://scott-monzo-to-ynab.herokuapps.com/monzo

### Starling

We are waiting for Starling to support Personal Webhooks. Once that is done, things should be ready to roll! You can follow the progress [here](https://github.com/scottrobertson/fintech-to-ynab/issues/23).

# Environment Variables

- SKIP_AUTO_CLEAR: By default, we mark transactions in your account's currency as cleared, this allows you to skip that (Monzo only)
- SKIP_EMOJI: By default, we include the emoji from Monzo in the YNAB description. This skips that. (Monzo only)
- SKIP_TAGS: By default, we include the hashtags from Monzo in the YNAB description. This skips that. (Monzo only)
- URL_SECRET: This is a secret used for the webhooks endpoint. See [here](#url-secret) for details.
- STARLING_YNAB_ACCOUNT: Your YNAB account name used by Starling
- MONZO_YNAB_ACCOUNT: Your YNAB account name used by Monzo
- YNAB_BUDGET: Your YNAB budget name
- YNAB_USERNAME: Your YNAB username (email)
- YNAB_PASSWORD: Your YNAB password

# URL Secret

This is used to verify that the webhook is coming from your bank. To use it, please set the URL_SECRET environment variable to a random string, and then append `?secret=THAT_STRING` to the webhook URL when adding it to your bank.