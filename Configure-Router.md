You will need to follow the below steps if:

* a) Comandarr is installed on your local computer/server *(only Comandarr will need it's port forwarded)* or
* b) Comandarr is installed on a cloud web server *(Sonarr, Radarr and Lidarr will need their ports forwarded)*.

This article describes how to forward the applications ports to the internet which enables Comandarr to connect to API.ai and to Sonarr, Radarr and Lidarr correctly. 

*This is a quick overview, you should perform your own research on the security risks involved of port forwarding, you are opening a part of your network to the internet. Both Comandarr and I do not take any responsibility of any issues caused by following this article, I do recommended ensuring you have your firewall enabled and router is not using the default authentication credentials*


## Find your Routers IP Address

To determine the IP address of your router, use this simple steps:

* **Windows 10/8/7/Vista:** Type `ipconfig/all` in the command prompt. Then look for the area that says Default Gateway.
* **Windows XP:** Type `ipconfig/all` in the command prompt. Then look for the area that says Default Gateway.
* **Mac:** Type `netstat -nr` in the terminal.
* **Linux:** Type `ifconfig wlan0` in the terminal.

Type the IP address of your router into the URL box of your web browser to open the router’s admin console. Often times, the default router gateway address is `192.168.1.1`.


## Port Forwarding

Below is a list of common routers and steps to take to forward the port.

**NOTE:** Your routers software may look different to the below steps however should be similar. 

*If you'd like to add a model of router to this list for use by the community, please see the Contributing.md file*

**Table of Contents**

* [DD-WRT](https://github.com/Comandarr/Comandarr/wiki/Configure-Router/#dd-wrt)

### DD-WRT

Enter the username and password you chose while you configured the router’s security configuration. If you have not yet configured the security settings, enter the default username and password for dd-wrt which is root and admin. We recommend you never leave the default username and password. Always change it to increase the security for access to your network.

![DD-WRT Port Forward Screenshot](http://www.flashrouters.com/blog/wp-content/uploads/2012/09/Port-forwarding-section-ddwrt-2.png)

Different DD-WRT builds may have a different interfaces. On the most recent builds, navigate to the **NAT/QOS** and you will find an array of port related options including **Port Forwarding, Port Range Forwarding, Port Triggering,** & **UPnP**.

To configure an open port, navigate to **NAT/QOS** > **Port Forwarding**

1. Click **Add** and a new empty row will appear.
1. Enter the name of your **Application** such as **Comandarr**.
1. For **Protocol**, unless you know otherwise, choose **Both**.
1. Leave the **Sourcenet** field **blank**.
1. Under **Port From**, enter the port you’d like to forward *(eg. 7676)*.
1. Under **IP Address**, enter the  **IP** you’d like to forward the port to (*eg. 192.168.1.101)*.
1. Under **Port To**, enter the port you’d like to forward to. Often this is the same port, this action is redirecting the information to go directly to that port but specifically on your machine assigned to expedite the process.
1. Click **Save**.
1. If you need to add more forwards, click **Add**. If you are done, click **Apply Settings**.
1. To complete the Port Forwarding setup, reboot your router. Go the the **Administration** Tab, scroll to the bottom and click **Reboot Router**.

