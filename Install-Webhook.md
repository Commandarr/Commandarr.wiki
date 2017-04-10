Comandarr functions in two parts, Webhook (back-end functionality) and API.ai (Natural Language Processing and Machine Learning). This article details how to install the webhook. The webhook is the backend of Comandarr that takes your request (from API.ai) and processes it, connects to Sonarr, Radarr and Lidarr and interacts with the applications.

## Local Installation

**Pre-requisites**

* Python installed
* Pip installed
* GitHub repository cloned locally

### Windows

...Documentation required here...

### Mac OS X/Unix

1. Open terminal and navigate to the local cloned copy of Comandarr
1. Type `sudo pip install -r requirements.txt`
1. Once all the requirements are installed type `python app.py`
1. This will now run Comandarr on port 5000

Now that Comandarr is running locally we need to open it up to be visible from API.ai. We can do this with [ngrok](https://ngrok.com/).

1. Go to https://ngrok.com/ and click on the **Download** menu
1. Click on the **Download** button next to **Mac OS X 64-Bit**
1. Unzip the downloaded zip file.
1. Open the Terminal and type `ngrok http 5000`. This will now open port 5000 to the internet
1. Take note of the SSL address (eg. `https://ade5d945.ngrok.io`), we will need this in the next step


## Cloud Installation

### Heroku Deployment

Heroku is not yet supported

### AWS Deployment

AWS is not yet supported

### Azure Deployment

Azure is not yet supported


