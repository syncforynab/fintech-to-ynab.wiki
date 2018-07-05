# YNAB Access Token

First of all, you need will to acquire a [YNAB Personal Access Token](https://api.youneedabudget.com/#authentication-overview). You will need this later when setting up Fintech to YNAB.

# Setup Fintech to YNAB

There are 2 ways to run Fintech to YNAB, with webhooks and without webhooks. If you wish to use webhooks, then YNAB needs to be hosted on the internet on something like Heroku. Using webhooks allows us to push transactions to YNAB as soon as they happen. Without webhooks, you will need to run the import script to get your transactions into YNAB.

## Without Webhooks

If you just want to use imports and not webhooks from Monzo, then you can just run this locally. You will need [Ruby installed](https://www.ruby-lang.org/en/documentation/installation/), and be able to use [Git](https://help.github.com/articles/cloning-a-repository/)

- Clone the Git repo (`git@github.com:scottrobertson/fintech-to-ynab.git`) 
- In that directly, run `bundle install` to install all the dependencies
- Rename `.env.example` to `.env`, and setup all the values you need from below.
- Once you have done that, enter the Rails Console but running `rails c`

Once you are into the console, you can run all the import scripts need need. Check the README for those instructions (there are instructions for each bank).

## With Webhooks

The easiest way to install Fintech to YNAB with Webhooks is by using Heroku.

1) Click this link to launch the app on [Heroku](https://heroku.com/deploy?template=https://github.com/scottrobertson/fintech-to-ynab)
2) Give the app a name. For example: "scott-fintech-to-ynab"
3) Setup the Environment Variables when prompted

#### Environment Variables

| Variable                   | Description                                                                                                                                                  | Required |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| YNAB_ACCESS_TOKEN          | Your YNAB access token (Get it [here](https://api.youneedabudget.com/#authentication))                                                                       | Yes      |
| YNAB_BUDGET_ID             | Which YNAB budget to use. By default, it will use the first one.                                                                                             | No       |
| YNAB_ACCOUNT_ID            | Which YNAB account to use. By default, it will use the first one. (Get it [here](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/YNAB-Account-ID))   | No       |
| URL_SECRET                 | This is used to secure your webhook endpoints. More info [here](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started#url-secret-optional) | No       |
| SKIP_FOREIGN_CURRENCY_FLAG | We set a flag on foreign transactions. Setting this to true will disable that                                                                                | No       |
| SKIP_EMOJI                 | When using Monzo, we append the emoji they supply to the description. Setting this to true will disable that.                                                | No       |
| SKIP_TAGS                  | When using Monzo, we append the hashtags they supply to the description. Setting this to true will disable that.                                             | No       |

#### URL Secret (Optional)

This is used to verify that the webhook is coming from your bank. To use it, please set the `URL_SECRET` environment variable to a random string, and then append `?secret=THAT_STRING` to the webhook URL when adding it to your bank.

# Connect your Bank

Please check the [README.md](https://github.com/scottrobertson/fintech-to-ynab/blob/master/README.md#imports) for instructions on how to import your bank's transactions.