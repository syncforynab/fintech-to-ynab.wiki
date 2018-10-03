Before you do anything, please read the [Getting Started](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started) guide.

We support bank imports from Barclays, Isle of Man Bank, Metro Bank, Nationwide, Natwest, Royal Bank of Scotland, Santander, Tesco, TSB, Ulster Bank NI and HSBC UK via [teller.io](https://teller.io).

- Get your [YNAB Account ID](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/YNAB-Account-ID)

Once you have that, run the following to import your data. You will be asked which Teller account you want to import, or you can supply `--teller_account_id`.

```bash
./bin/import teller --token [Teller Token] --ynab_account_id [YNAB Account ID]
```