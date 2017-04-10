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