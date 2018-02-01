We support bank imports from Barclays, Isle of Man Bank, Metro Bank, Nationwide, Natwest, Royal Bank of Scotland, Santander, Tesco, TSB, Ulster Bank NI and HSBC UK via [teller.io](https://teller.io).

First of all, you need to create a Teller account, connect some bank accounts and generate a personal access token. Header over to [teller.io](https://teller.io) to do that

Once you have your access token, you need to get the account ID from Teller. To do this, run the following: 

```
ap Import::Teller.new(teller_access_token, nil, nil).accounts
```

This will give you a list of accounts. Take the `id` of the one you want.

Next you need to get the YNAB account id for that account. You can get your YNAB account by selecting your Starling account in YNAB, and grabbing it from the URL (it's the last part of the URL - https://app.youneedabudget.com/budget_id/accounts/account_id)

Once you have that, run the following to import your data:

```
Import::Teller.new(teller_access_token, teller_account_id, ynab_account_id).import
```