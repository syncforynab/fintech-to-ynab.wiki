Before you do anything, please read the [Getting Started](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started) guide.

With this importer, you can import your Revolut Business transactions into YNAB.

**Note: This does not work for personal Revolut accounts, they do not have an API available for that yet**

- Get your [YNAB Account ID](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/YNAB-Account-ID) for your Revolut account

- Get your [Revolut Business API Key](https://business.revolut.com/settings/api) for your Revolut account

Once you have that, run the following to import your data. 

```bash
./bin/import revolut_business --token [Revolut API Key] --ynab_account_id [YNAB Account ID]
```