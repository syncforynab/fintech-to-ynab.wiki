Fintech to YNAB is a web app, which needs to be hosted somewhere with internet access (if you wish to use Monzo webhooks). Below are some instructions on how to get started with it.

# Deploy the App

### Local

If you just want to use imports and not webhooks from Monzo, then you can just run this locally. You will need Ruby installed, but once you have that all you need to do is:

```
git clone git@github.com:scottrobertson/fintech-to-ynab.git
cd fintech-to-ynab
bundle
```

Setup an `.env` file with the Environment Variables below. And then run the following:

```
rails c
```

And that is you into the console. From here you can run all the import scripts. Check the README for those instructions.

### Heroku

The easiest way to install Fintech to YNAB is by using Heroku.

1) Click this link to launch the app on [Heroku](https://heroku.com/deploy?template=https://github.com/scottrobertson/fintech-to-ynab)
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

- URL_SECRET: This is a secret used for the webhooks endpoint. See [here](#url-secret) for details.
- YNAB_ACCESS_TOKEN: Your YNAB access token (Get it [here](https://api.youneedabudget.com/#authentication))
- YNAB_BUDGET_ID: Optional: Default budget ID. If not provided, we will use the first account.
- YNAB_ACCOUNT_ID: Optional: Default account ID. If not provided, we will use the first account.

# URL Secret

This is used to verify that the webhook is coming from your bank. To use it, please set the URL_SECRET environment variable to a random string, and then append `?secret=THAT_STRING` to the webhook URL when adding it to your bank.