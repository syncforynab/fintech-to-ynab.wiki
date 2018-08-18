# YNAB Access Token

First of all, you need will to acquire a [YNAB Personal Access Token](https://api.youneedabudget.com/#authentication-overview). You will need this later when setting up Fintech to YNAB.

# Setup Fintech to YNAB

There are 2 ways to run Fintech to YNAB, with webhooks and without webhooks. 

Webhooks are used by Monzo and Starling to send transactions in real time to Fintech to YNAB. To run this, it needs to be hosted somewhere like Heroku so that Monzo and Starling can reach it.

If you do not want real time transactions, or you don't use Monzo or Starling, you can just run the app locally, and push your transactions into YNAB when you feel like it by running some commands.

## Without Webhooks

If you just want to use imports and not webhooks from Monzo, then you can just run this locally. You will need [Ruby installed](https://www.ruby-lang.org/en/documentation/installation/), and be able to use [Git](https://help.github.com/articles/cloning-a-repository/)

- Clone the Git repo (`git@github.com:scottrobertson/fintech-to-ynab.git`) 
- In that directly, run `bundle install` to install all the dependencies
- Rename `.env.example` to `.env`, and setup all the values you need from below.
- Once you have done that, enter the Rails Console but running `rails c`

Once you are into the console, you can run all the import scripts need need. Check the README for those instructions (there are instructions for each bank).

## With Webhooks

The easiest way to install Fintech to YNAB with Webhooks is by using Heroku. However, as this is just a basic Ruby on Rails app, you have a lot of options on how to host it. 

### Heroku

#### Deploy to Heroku

1) Click this link to launch the app on [Heroku](https://heroku.com/deploy?template=https://github.com/scottrobertson/fintech-to-ynab)
2) Give the app a name. For example: "scott-fintech-to-ynab"
3) Setup the Environment Variables when prompted

To run enter the console on Heroku (to run historical imports etc), you can run the following after installing the Heroku CLI tool:

```
heroku run -a APP_NAME rails c
```

*Note:* This will not update automatically, please follow the steps below to setup updates.

#### Updates on Heroku

When we push updates, they are not automatically deployed to your Heroku app. Heroku makes this process a little bit difficult, and it involves using a few extra steps.

- First of all, you need to "fork" this repository. To do so, click the "Fork" button at the top of this page. This essentially creates a copy of the Fintech to YNAB codebase in your Github account.
- From there, go to your Heroku app in the Heroku dashboard, and click the "Deploy" tab
- Under "Deployment method" select "Github"
- Now in the "Connect to GitHub" section, type "fintech-to-ynab" in the "repo-name" text field and hit search
- Then click "Connect" next to the repository it found (this is the fork we created earlier)
- If you wish, you can "Enable Automatic Deployments", which will remove some steps later on

This will now tell Heroku to deploy the code from your personal copy of Fintech to YNAB. However, your fork on Github will not automatically keep in sync with changes from our main repository. For this to happen, you need to update the fork. To do this, you can either follow Github's CLI [help guide](https://help.github.com/articles/syncing-a-fork/), or:

- Go to https://upriver.github.io/
- Login with Github
- Select your fork in the "into" box
- Ensure that the "fintech-to-ynab/fintech-to-ynab" repo is selected in the "from" box
- Click "pull"

Once you have updated your fork, Heroku will automatically deploy those changes if you enabled that option. If you did not, just head back over to Heroku and click Deploy. 

You will need to update the fork and Heroku every time you want to deploy the latest version.

### Docker

We build a [Docker image](https://hub.docker.com/r/fintechtoynab/fintech-to-ynab/) with every push to master, so feel free to use that if you want to host this anywhere yourself. This works on systems like Kubernetes just fine (it's how i run it).

#### Environment Variables

| Variable                   | Description                                                                                                                                                  | Required |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| YNAB_ACCESS_TOKEN          | Your YNAB access token (Get it [here](https://api.youneedabudget.com/#authentication))                                                                       | Yes      |
| YNAB_BUDGET_ID             | Which YNAB budget to use. By default, it will use the first one.                                                                                             | No       |
| URL_SECRET                 | This is used to secure your webhook endpoints. More info [here](https://github.com/fintech-to-ynab/fintech-to-ynab/wiki/Getting-Started#url-secret-optional) | No       |
| SKIP_FOREIGN_CURRENCY_FLAG | We set a flag on foreign transactions. Setting this to true will disable that                                                                                | No       |
| SKIP_EMOJI                 | When using Monzo, we append the emoji they supply to the description. Setting this to true will disable that.                                                | No       |
| SKIP_TAGS                  | When using Monzo, we append the hashtags they supply to the description. Setting this to true will disable that.                                             | No       |

#### URL Secret (Optional)

This is used to verify that the webhook is coming from your bank. To use it, please set the `URL_SECRET` environment variable to a random string, and then append `?secret=THAT_STRING` to the webhook URL when adding it to your bank.

# Connect your Bank

Please check the [README.md](https://github.com/scottrobertson/fintech-to-ynab/blob/master/README.md#imports) for instructions on how to import your bank's transactions.