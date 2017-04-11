# NEW
After installing Comandarr on your Operating System (OS) or on a Cloud service. Open you browser and navigate to `http://127.0.0.1:7676` or the url you set when setting up your cloud service.

The default user credentials are:

* **Username:** admin
* **Password:** default

## Configure Comandarr Settings

There are specific settings for Comandarr that will need to set first before linking Comandarr to Sonarr, Radarr and Lidarr.

### Authentication

As Comandarr is open to the internet to work, it is **HIGHLY** recommended to change the default username and password to protect yourself. Using Comandarr's menu's go to **Settings** > **General** > **Authentication** and create a new username and password.

## Connect to Sonarr, Radarr & Lidarr

So now we can connect to our apps services, using Comandarr's menu go to **Settings** > **Connect** and click on the on your services card (eg. Sonarr).

Here you'll set Sonarr's server details:

* **IP Address:** 192.168.1.100
* **Port:** 8989
* **SSL Enabled:** False

* **API Key:** xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

**NOTES:** *IP address will either be your server's Internal IP Address (local installation) or your networks Public IP Address (cloud installation). If you installed Comandarr on the cloud you will need to open Sonarr to the internet as well, this is done by setting authentication in Sonarr (**Settings** > **General** > **Security** > **Authentication**) and port forwarding Sonarr's port on your router.*

*Sonarr's API KEY will be available in Sonarr's web interface under: **Settings** > **General** > **Security** > **API Key**. Copy the API key into Comandarr's settings for Sonarr.*

---

# OLD

To use Comandarr you will need the following pre-requisites:

* A GitHub Account

## Forking Commandarr Repo

Forking is a term used by GitHub to copy a projects repository to your own account. This will then allow you to edit your configuration to your environment.

1. Navigate to [Comandarr's Repository](https://github.com/Comandarr/Comandarr) and click on the **Fork** button in the top right corner.
1. Once forked, under your GitHub account/repository navigate to config/example_config.yaml
1. Click on the edit icon and change the following:
    * **Name of file:** from *example_config.yaml* to *config.yaml*

    You will also need to change the following settings under each application (Sonarr, Radarr and Lidarr)

    * **server:addr:** to your servers IP address or dynamic DNS name
    * **server:port:** the port the application is running on *(currently set to default)*
    * **server:ssl:** if you have enabled SSL change the value to *True* or leave as *False*
    * **auth:apikey:** the applications API key *(see the **Get API Key** section below)*
    ```
    sonarr:
        server:
            addr: myserver.ddns.net # IP Address or Dynamic DNS
            port: 8989 # Default: 8989
            ssl: False # True or False
    auth:
        apikey: apikey
    ```
1. Click on the button **Commit Changes**

## Get API Key

The following details on how to get the applications API key so that Comandarr has authorisation to access Sonarr, Radarr and Lidarr.

### Sonarr

1. Navigate to your Sonarr Web interface.
1. Click on **Settings** > **General**.
1. Copy API Key to clipboard.

### Radarr

1. Navigate to your Sonarr Web interface.
1. Click on **Settings** > **General**.
1. Copy API Key to clipboard.

### Lidarrr

1. Navigate to your Sonarr Web interface.
1. Click on **Settings** > **General**.
1. Copy API Key to clipboard.