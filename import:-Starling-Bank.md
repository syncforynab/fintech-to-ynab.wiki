# Webhooks

To get Starling webhooks working with this app, you need to set up a personal webhook in the Developer Console. To do that:

1) Login to https://developer.starlingbank.com with your starling account
2) Click "Personal Access" 
3) Click "Create Webhook" and select the types you wish to track.
4) Give it any name
5) Paste the URL of your app from above into the "Payload URL" field, followed by /starling. For example: "https://scott-monzo-to-ynab.herokuapps.com/starling
6) Setup the `YNAB_STARLING_ACCOUNT_ID` environment variable to your ![account id](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/YNAB-Account-ID)

*If you have setup a [URL Secret](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started#url-secret-optional), please remember to include it step 5.* 

# Imports

## Direct

To import your Starling bank history, you will need a Starling personal access token, and your YNAB account id.

- You can get your Starling access token [here](https://developer.starlingbank.com)
- [Get your YNAB account ID](https://github.com/scottrobertson/fintech-to-ynab/wiki/YNAB-Account-ID)

To import your Starling history, just run the following:

```
Import::Starling.new(starling_access_token, ynab_account_id).import
```

## CSV

You can also export the Starling Bank CSV from within the app, and import that. This saves you from generating access tokens etc:

```
Import::Csv::StarlingBank.new(path_to_csv, ynab_account_id).import
```