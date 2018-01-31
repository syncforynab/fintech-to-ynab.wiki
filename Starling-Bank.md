To import your Starling bank history, you will need a Starling personal access token, and your YNAB account id.

- You can get your Starling access token [here](https://developer.starlingbank.com)
- You can get your YNAB account by selecting your Starling account in YNAB, and grabbing it from the URL (it's the last part of the URL - https://app.youneedabudget.com/budget_id/accounts/account_id)

To import your Starling history, just run the following:

```
Import::Starling.new(starling_access_token, ynab_account_id).import
```