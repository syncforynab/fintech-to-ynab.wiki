To import your Starling bank history, you will need a Starling personal access token, and your YNAB account id.

- You can get your Starling access token [here](https://developer.starlingbank.com)
- [Get your YNAB account ID](https://github.com/scottrobertson/fintech-to-ynab/wiki/Getting-Your-YNAB-Account-ID)

To import your Starling history, just run the following:

```
Import::Starling.new(starling_access_token, ynab_account_id).import
```