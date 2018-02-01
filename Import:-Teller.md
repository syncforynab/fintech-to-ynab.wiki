We support bank imports from Barclays, Isle of Man Bank, Metro Bank, Nationwide, Natwest, Royal Bank of Scotland, Santander, Tesco, TSB, Ulster Bank NI and HSBC UK via [teller.io](https://teller.io).

First of all, you need to create a Teller account, connect some bank accounts and generate a personal access token. Header over to [teller.io](https://teller.io) to do that

Once you have your access token, you need to get the account ID from Teller. To do this, run the following: 

```
ap Import::Teller.new(teller_access_token, nil, nil).accounts
```

This will give you a list of accounts. Take the `id` of the one you want.

Next you need to [get your YNAB account ID](https://github.com/scottrobertson/fintech-to-ynab/wiki/Getting-Your-YNAB-Account-ID)


Once you have that, run the following to import your data:

```
Import::Teller.new(teller_access_token, teller_account_id, ynab_account_id).import
```