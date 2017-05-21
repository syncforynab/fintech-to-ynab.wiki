fintech-to-ynab is a web app, which needs to be hosted somewhere with internet access (so that Monzo or Starling can send requests to it). Below are some instructions on how to get started with it.

# Deploy the App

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
3) Paste the Heroku URL from above into the "url" value of the Request Body, followed by /webhook. For example: "https://scott-monzo-to-ynab.herokuapps.com/webhook

### Starling

We are waiting for Starling to support Personal Webhooks. Once that is done, things should be read to roll!