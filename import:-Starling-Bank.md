# Webhooks

We are waiting for Starling to support Personal Webhooks. Once that is done, things should be ready to roll! You can follow the progress [here](https://github.com/scottrobertson/fintech-to-ynab/issues/23).

# Imports

To import your Starling bank history, you will need a Starling personal access token, and your YNAB account id.

- You can get your Starling access token [here](https://developer.starlingbank.com)
- [Get your YNAB account ID](https://github.com/scottrobertson/fintech-to-ynab/wiki/YNAB-Account-ID)

To import your Starling history, just run the following:

```
Import::Starling.new(starling_access_token, ynab_account_id).import
```