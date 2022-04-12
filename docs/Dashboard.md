**(V3 Deprecated)**

Faraday's Dashboard contains a summary of all data within a Workspace. Each box is a visualization for an specific aspect of the collected information.

When you create a new **Workspace** an empty dashboard will look as below 

![](images/dashboard/dashboard-empty.png)

Once you start adding data by importing scans, running tools, etc, it will be like this

![](images/dashboard/dashboard-full.png)

Let's see in more detail the functionality and information displayed in the dashboard

## Switching Workspaces

Top left corner next to **F** you can see the current Workspace, click on it and
a drop-list will be displayed to switch between Workspace quickly

![](images/dashboard/dashboard-switch-ws.png)

## Top Bar
You can navigate between different section of Faraday  
![](images/dashboard/dashboard-top-bar.png)

There are also 4 icons at the end (left to right)  
![](images/dashboard/dashboard-top-icon.png)  
**Refresh**  
Reload information and charts manually  
**Workspace Settings**   
Will open the [Workspace Edit](../Workspaces/#edit-a-workspace) View  
**User Notifications**      
The icon will change when another user add `@your_username` in Vulnerabilities Comment fields
**Confirmed Vulnerabilties Only**  
In the Vulns view you can mark vulnerabilities as `Confirmed` the Dashboard can
display the information of all or confirmed vulnerabilities only


## Progress and Vulnerabilities Distribution/Counters
Percentage of time spend using Workspace settings (start/end date)
and pie charts for vulnerabilies by `Severity` and `Status` also total counters
of vulnerabilities by `Severity` included

![](images/dashboard/dashboard-progress.png)
![](images/dashboard/dashboard-vulns-cnt.png)
    
## Activity Feed
Users and actions with results performed on the workspace for quickly seeing the
progress been made on the workspace

![](images/dashboard/dashboard-activity.png)

## Last Vulnerabilities 
Quick list of latest vulnerabilities added into the workspace

![](images/dashboard/dashboard-last-vulns.png)

## Service Report
A counter view of `Services` found in the workspace

![](images/dashboard/dashboard-service.png)

## Workspace Summary
An overall summary of Hosts, Services and Vulnerabilties found so far

![](images/dashboard/dashboard-summary.png)

## Hosts
List of `Hosts` and `Services` currently in the workspace including `OS` type,
there is also a link to _shodan.io_ website of each hosts

![](images/dashboard/dashboard-hosts.png)

## Command History
A detail table of command executed on Faraday by each user including duration

![](images/dashboard/dashboard-command.png)

## Timeline
Amount of vulnerabilties added by each users by time

![](images/dashboard/dashboard-timeline.png)

## Tags

!!! info ""
    This feature is only available on **Profesional & Corporate** versions only

The Vulns view allow to add `Tags` to each vulnerability, this are displayed on
size-by-amount type graph

![](images/dashboard/dashboard-tags.png)
