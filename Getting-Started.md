The easiest way to install Fintech to YNAB is by using Heroku.

# Deploy the app to Heroku

1) Click this link to launch the app on [Heroku](https://heroku.com/deploy?template=https://github.com/scottrobertson/fintech-to-ynab)
2) Give the app a name. For example: "scott-fintech-to-ynab"
3) Setup the Environment Variables when prompted, including your YNAB account details
4) Once it's finished booting, go to Settings, and then Domains and certificates
5) Copy the domain for the next stage

# Adding the Monzo webhook

1) Login to https://developers.monzo.com/
2) Click "Register webhook" on the left
3) Paste the Heroku URL from above into the "url" value of the Request Body, followed by /webhook. For example: "https://scott-monzo-to-ynab.herokuapps.com/webhook

That should be it!