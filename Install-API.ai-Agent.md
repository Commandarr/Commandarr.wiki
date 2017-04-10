Comandarr functions in two parts, Webhook (back-end functionality) and API.ai (Natural Language Processing (NLP) and Machine Learning(ML)). This article details how to setup API.ai. The part actually processes your request via voice or text, It uses NLP and ML to understand how we, as humans, speak. This allows us to have a conversation with Comandarr as we would another human.

**Pre-requisites**

* Google Account
* Cloned Repo of Comandarr

## Create API.ai Agent

> Review of steps required here

1. Go to https://api.ai and create an account with you Google Account.
1. Once logged in create an agent called **Comandarr** and set the type to **Private**.
1. Click on the **Create Agent** button.
1. Click on the **settings gear** icon.
1. Click on the **Import/Export** menu option.
1. Click on the button **Restore** and select the zip file under the directory api-ai-backup of the Comandarr repository.
1. Click on the **Fulfillment** menu in the left hand side bar.
1. Switch the **Enabled** switch to active
1. Enter the HTTPS URL that we got from ngrok previously under the URL* text field and append */webook* to it (eg. `https://92832de0.ngrok.io/webhook`).
1. Click on the **Save** button.

Next add the [[Integrations]] that you wish to use with Comandarr.