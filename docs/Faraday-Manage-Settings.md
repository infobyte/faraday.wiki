### Faraday-manage settings

The porpouse of this documentation is to explain how to use `faraday-manage settings` 

--

#### Update executive reports configuration
In case you want to update executive reports configuration to enable markdown
```
faraday-manage settings -a show executive_reports

markdown: True
border_size: 3
```
Then restart your Faraday server instance
```
systemctl restart faraday-server
```

--

#### Update smtp configuration
To setup your smtp configurations

```
faraday-manage settings -a update smtp

enabled:
username
host:
port: 
sender: 
ssl:
```

Then update every field to the desired configuration

--
#### Update reports configuration and custom plugin folder

To update the custom plugin folder run the following command
```
faraday-manage settings -a update reports

ignore_info_severity[False]: 
custom_plugins_folder:
```
then update the field custom plugin folder to the specified path

--
#### Update dashboard configuration

To update the dashboard configuration,
```
faraday-manage settings -a update dashboard

show_vulns_by_price[False]: 
```

