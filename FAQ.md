## What is Comandarr?

Comandarr is a bot that allows you to communicate with Sonarr, Radarr and Lidarr over voice and text. This is done through devices like the Google Home and Amazon Alexa.

## What devices/apps can I use Comandarr on?

Currently Comandarr is only supported on Google Home and Slack. The following devices and applications that will be supported in the future are below:

* Amazon Alexa/Echo
* Microsoft Cortana
* Telegram
* Facebook Messenger
* Google Allo
* Google Assistant on Pixel

## What can I ask Comandarr to do?

At the moment Comandarr will only allow you to download media, for example:

* Comandarr, download the TV Show Supergirl.

In the future, however, Comandarr will be able to answer more questions and perform tasks such as:

* Comandarr, how many seasons do I have of The Simpsons?
* Comandarr, whats being released this week?
* Comandarr, how many episodes am I missing from The Big Bang Theory
* Comandarr, re-scan my Sonarr watch list.

## How does Comandarr work?

Comandarr uses [API.ai](https://api.ai) to process your requests using Natural Language Processing (NLP) and Machine Learning (ML). This means that you can have natural conversations with Comandarr, like you would a human, and Comandarr is smart enough to remember what you were talking about. For example:

> **You:** Download the TV Show Arrow.

> **Comandarr:**  Sure, there are 2 possible matches for Arrow. Which one would you like me to download? Arrow or The Black Arrow.

> **You:** Please download Arrow.

> **Comandarr:** No problem, Arrow has now been added to Sonarr's watch list.

The interaction between API.ai and Sonarr happens via a Python script called a webhook. It will retrieve your voice request from API.ai and ask Sonarr, Radarr or Lidarr if there are any matches. If there is only one match Comandarr will add your request to the watchlist, if there are no matches, Comandarr will tell you and if there are multiple matches, Comandarr knows to ask you which one you really want.