**(V3 Deprecated)**

You can manage your **Hosts** and their associated **Services** by accessing the Hosts View in the `Manage` section through the [Faraday Web UI](http://localhost:5985/).

## How to Manage Hosts 
![](images/hosts-services/host_list.png)

### Create a Host

From the **Host** View, click New and fill out the form   
The only mandatory field is `IP v4 or v6`

![](images/hosts-services/host_create.png)

### Edit a Host

From the **Host** View, click on the host IP field 

![](images/hosts-services/select_host.png)

The services list will be displayed and on the left side you click on **Edit** button to
add or modify details (hostnames, MAC address, owned, OS, description)

![](images/hosts-services/host_edit.png)

### Delete a Host

From the **Host** View, select one or more hosts and click **Delete**

![](images/hosts-services/host_delete.png)

## How to Manage Services

To manage services for an specific host, click on the host IP field you would like to make changes

![](images/hosts-services/select_host.png)

The services associated to the host will be displayed, you can also see how many
vulnerabilites again each service

![](images/hosts-services/service_list.png)

!!! info ""
    At the botton of the screen you can see the section **Tools for host**   
    This show historical details from where the Host entry was add/modified, for
    example from a scan reports or via commands like nmap, etc

![](images/hosts-services/host_tools.png)

### Create a Service

From the Services window, click New and fill out the form  
`Name`, `Port` and `Protocol` fields are mandatory 

![](images/hosts-services/service_new.png)

### Edit a Service

From the Services window, select the service and click **Edit**

![](images/hosts-services/service_edit.png)

### Delete a Service

From the Services window, select the service and click **Delete**

![](images/hosts-services/service_delete.png)
