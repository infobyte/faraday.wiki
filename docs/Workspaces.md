Information is organized into various **Workspaces**. Each Workspace contains a pentest team's assignments and all the intel that is discovered.

The workspaces are used to hold the information re-collected from the different tools and/ or commands used in the "actions" for each Penetration Test. Each workspace integrates all the results from pentesters from a given project in the Web console allowing you to identify and manage your information in one place.

### How to manage the Workspace

To manage your workspaces you need to access your Faraday's Web UI (User Interface) and click on your User Name slider menu on the right top of the screen and then on **Wokspaces**

![](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/workspace_menu.png)

The workspaces you can see on a list, where you can create, edit or eliminate them as you wish.

![workspaces](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/list.png)

## How to make a Workspace

### Web UI
From the workspaces window click on **New** and complete

* Workspace name
* Description (optional)
* Owner
* Start Date / End Date
* Scope of workspace
* Users that can access the workspace

![](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/new.png)

### Faraday CLI

On your faraday-cli terminal, execute:

### Scripting

This is the right way to create a Workspace from command line:

Inside the directory in which Faraday is installed, create a file named script.py, with the following code:

```python
#!/usr/bin/env python3
from persistence.server import server
import time

server.FARADAY_UP = False
#Change this with your Faraday server url
server.SERVER_URL = "http://127.0.0.1:5985"
#Change this with your Faraday server username and password
#Not necessary for community version
server.AUTH_USER = "YOUR_USERNAME"
server.AUTH_PASS = "YOUR_PASSWORD"

date_today = int(time.time() * 1000)
server.create_workspace('workspacename', 'DESCRIPTION', date_today, date_today, 'CUSTOMER NAME')
```

The see the various things you can do with scripting, take a look at [](/scripts)

And now, to import xml files to your newly created workspace run this in the terminal:
```
faraday-client --cli --workspace workspacename -r report/tmp/nmap_scan.xml
```
Where:
`workspacename`
the name of your newly-created workspace and
`report/tmp/nmap_scan.xml`
the path to the xml file you want to import, which in this example is named nmap_scan.xml

## Editing a Workspace

From the workspace window click on **Edit**

![](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/edit.png)

## Deactivating Workspaces or making them Read-Only
You can also activate/deactivate your Workspaces and/or mark them as Read-Only. This will affect the amount of active Workspaces in your license. For example, if your license has 5 concurrent Workspaces (default Professional version) and you need an extra one and don't need a previous one, all you need to do is deactivate the old one and now you can create a new Workspace for your project.

![](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/activation.png)

## Deleting Workspaces

From the workspaces window click on **Delete**

![](https://raw.github.com/wiki/infobyte/faraday/images/workspaces/delete.png)
