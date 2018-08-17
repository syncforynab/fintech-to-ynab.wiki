# Webhooks

To get Monzo webhooks working with this app, you need to set up a webhook in the Developer Console. To do that:

1) Login to https://developers.monzo.com with your Monzo account.
2) Click "Register webhook" on the left
3) Paste the URL of your app from above into the "URL" value of the Request Body, followed by /monzo. For example: "https://scott-monzo-to-ynab.herokuapps.com/monzo. The `account_id` here should be your uk_retail account from the `List Accounts` tab on the Monzo Dashboard
4) Setup the `YNAB_MONZO_ACCOUNT_ID` environment variable to your [account id](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/YNAB-Account-ID)

*If you have setup a [URL Secret](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started#url-secret-optional), please remember to include it step 3.* 

# Import

To import your Monzo bank history, you will need a Monzo personal access token, Monzo account ID and your YNAB account id.

- You can get your Monzo access token [here](https://developers.monzo.com)
- Once you have logged into the developer dashboard above, click on the "List Accounts" endpoint, and get the account_id from there. 

**Note:** If you had an old Prepaid Monzo account, make sure you get the account_id from your `uk_retail` account, not the prepaid one
- [Get your YNAB account ID](https://github.com/scottrobertson/fintech-to-ynab/wiki/YNAB-Account-ID)

To import your Monzo history, just run the following:

```ruby
Import::Monzo.new(monzo_access_token, monzo_account_id, ynab_account_id).import
```