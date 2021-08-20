In this guide we are going to learn how to develop a new plugin for Faraday.

1. To add custom plugins in faraday, you first need to add the path where you have your custom plugins in the ```.faraday/server/config.ini``` file, inside [faraday_server]:

    ```md hl_lines="9"
    [faraday_server]
    port = 5985
    bind_address = 0.0.0.0
    websocket_port = 9000
    debug = false
    secret_key = I1WHxxcCFa19SxLz6MqPoQINj
    agent_token = E3CITLqEfISPsCqLogm8vtd0c
    agent_registration_secret = 7W45PKETYD2YUWOW
    custom_plugins_folder = /home/user/custom_plugins
    ```

2. Create the folder `new_plugin` inside the `custom_plugins` folder and add the following files inside the `new_plugin` folder:
    
    Plugin Structure:
    
    ```shell
    new_plugin/
        __init__.py # leave this file empty
        plugin.py
    ```
    
    !!! warning
        Please respect both file names:
        
        `__init__.py` and `plugin.py`

3. With the following information and examples, develop your own plugin:
    
    #### Plugin classes
    
    * PluginBase
        - PluginByExtension
            + PluginXMLFormat
            + PluginJsonFormat
            
    
    ```PluginBase``` is the base class, right now we support Xml (```PluginXMLFormat```), Json (```PluginJsonFormat```) and MultipleLineJson (```PluginMultiLineJsonFormat```) files but you can add other by creating a subclass of ```PluginByExtension```
    
    Your plugin class ```__init__``` method must define the ```id```, that will be the identifier of your plugin.
    
    Here's an example of the Ping tool plugin:
    ```python hl_lines="3"
    def __init__(self, *arg, **kwargs):
        super().__init__(*arg, **kwargs)
                self.id = "ping"
                self.name = "Ping"
                self.plugin_version = "0.0.1"
                self.version = "1.0.0"
                self._command_regex = re.compile(r'^(sudo ping|ping|sudo ping6|ping6)\s+.*?')
    ```
    
    Beware that it must be unique, you can list all the plugins identifiers with this command: ```python -m faraday_plygins list```
   
    ##### PluginByExtension:
    This class adds the functionality off identify a report by its extension by setting the variable ```extension``` int the ```__init__```
    
    It can be one extension (".xml") o a list ("['.xml', '.xxx']") if your report can have multiple extensions
   
    ##### PluginXMLFormat:
    Use this class if the plugin generates vulns from a xml file,  with a ```.xml``` extension
    
    If your report has xml format but a different extension (like nessus), remember to define the ```extension``` variable
    To identify the report set in the variable ```identifier_tag``` the main tag of the xml (example_tool in the example), it also can be one tag or a list of tags
    ```python
    class ExampleXMLTool(PluginXMLFormat):
    
        def __init__(self):
            super().__init__()
            self.identifier_tag = 'tool_tag'
            self.extension = ".xml"
            self.open_options = {"mode": "rb"} # Here you cant specify the mode to open the file, also the encoding ("encoding": "utf-8")
    ```
   
    ##### PluginJsonFormat:
    Use this class if the plugin generates vulns from a json file, with a ```.json``` extension
    
    If yor report has json format but a different extension, remember to define the ```extension``` variable
    To identify the report set in the variable ```json_keys``` a set with some of the identifiers keys of the json object
    ```python
    class ExampleJsonTool(PluginJsonFormat):
    
        def __init__(self):
            super().__init__()
            self.json_keys = {'name', 'hosts'}
            self.extension = ".json"
    ```
    
    ##### PluginBase:
   
    This class give you all the main methods to create hosts, services, vulnerabilities, credentials, etc.
    See more of this and more methods on the faraday_plugins/plugins/plugin.py starting from line 338.
    ```python
    def createAndAddHost(self, name, os="unknown", hostnames=None, mac=None, scan_template="", site_name="",
                        site_importance="", risk_score="", fingerprints="", fingerprints_software=""):
    
    def createAndAddServiceToHost(self, host_id, name, protocol="tcp?", ports=None, status="open", version="unknown",
                                description=""):
    
    def createAndAddVulnToHost(self, host_id, name, desc="", ref=None, severity="", resolution="", vulnerable_since="", 
                                scan_id="", pci="", data="", external_id=None, run_date=None):
    
    def createAndAddVulnToService(self, host_id, service_id, name, desc="", ref=None, severity="", resolution="", 
                                risk="", data="", external_id=None, run_date=None):
    
    def createAndAddVulnWebToService(self, host_id, service_id, name, desc="", ref=None, severity="", resolution="",
                                    website="", path="", request="", response="", method="", pname="",
                                    params="", query="", category="", data="", external_id=None, run_date=None):
       
    def createAndAddCredToService(self, host_id, service_id, username, password):
        
    ```
---
#### Examples:

=== "Plugin from XML"

    This is an example of a Faraday Plugin that process a xml report.
    
    Plugin Code
    
    In this example we will create a plugin to analyze this XML provided by the ouput of a tool.
    ```xml
    <?xml version="1.0" ?>
    <!DOCTYPE example_tool>
    <example_tool scanstart="Thu Nov  9 15:59:13 2017">
    <details>
    <item id="999979" ip="10.23.49.232" os="linux">
    <uri>http://test.com/example.php</uri>
    <issue severity="low">Some vuln text</issue>
    </item>
    <item id="39023023" ip="10.232.62.20" os="linux">
    <uri>http://test.com/login.php</uri>
    <issue severity="low">Some other text</issue>
    </item>
    <item id="8348343" ip="10.12.37.24" os="linux">
    <uri>http://test.com/example.php</uri>
    <issue severity="low">Yet another vuln text</issue>
    </item>
    <statistics elapsed="402" itemsfound="3" itemstested="10" />
    </details>
    </example_tool>
    ```
    
    **plugin.py**
    
    ```python
    from urllib.parse import urlparse
    from faraday_plugins.plugins.plugin import PluginXMLFormat
    import xml.etree.ElementTree as ET
    
    class ExampleToolXmlParser:
    
        def __init__(self, xml_output):
            self.vulns = self.parse_xml(xml_output)
    
        def parse_xml(self, xml_output):
            vulns = []
            tree = ET.fromstring(xml_output)
            items = tree.iterfind('details/item')
            for item in items:
                ip = item.get('ip')
                os = item.get('os')
                uri = item.find('uri').text
                url = urlparse(uri)
                hostname = [url.netloc]
                path = url.path
                if url.scheme == 'https':
                    port = 443
                else:
                    port = 80
                issue = item.find('issue')
                severity = issue.get('severity')
                issue_text = issue.text
                vuln = {'ip': ip, 'uri': uri, 'os': os,
                        'hostname': hostname, 'port': port, 'path': path,
                        'issue_text': issue_text, 'severity': severity}
                vulns.append(vuln)
            return vulns
    
    
    class ExampleToolPlugin(PluginXMLFormat):
        def __init__(self):
            super().__init__()
            self.identifier_tag = "example_tool"
            self.id = "example_tool"
            self.name = "Name of the tool"
            self.plugin_version = "0.0.1"
    
        def parseOutputString(self, output, debug=False):
            parser = ExampleToolXmlParser(output)
            for vuln in parser.vulns:
                h_id = self.createAndAddHost(vuln['ip'], vuln['os'], hostnames=vuln['hostname'])
                s_id = self.createAndAddServiceToHost(h_id, 'webserver', protocol='tcp', ports=vuln['port'])
                v_id = self.createAndAddVulnWebToService(h_id, s_id, vuln['issue_text'], severity=vuln['severity'],
                                                         path=vuln['path'])
    
    def createPlugin():
        return ExampleToolXmlParser()
    ```

    The ```createPlugin``` function is the entry point, and it must return an instance of your plugin

=== "Plugin from JSON"

    This is an example of a Faraday Plugin that process a json report.
    
    In this example we will create a plugin to analyze this JSON provided by the output of a tool.
    
    ```json
    {
      "ip": 312693178,
      "hash": -899650457,
      "port": 4664,
      "transport": "tcp",
      "cloud": {
        "region": "ap-east-1",
        "service": "AMAZON",
        "provider": "Amazon"
      },
      "vulns": {
        "CVE-2018-10549": {
          "verified": false,
          "references": [
            "http://php.net/ChangeLog-5.php",
            "http://php.net/ChangeLog-7.php",
            "http://www.securityfocus.com/bid/104019"
          ],
          "cvss": "6.8",
          "summary": "An issue was discovered in PHP before 5.6.36, 7.0.x before 7.0.30, 7.1.x before 7.1.17, and 7.2.x before 7.2.5. exif_read_data in ext/exif/exif.c has an out-of-bounds read for crafted JPEG data because exif_iif_add_value mishandles the case of a MakerNote that lacks a final '\\0' character."
        },
        "CVE-2014-5459": {
          "verified": false,
          "references": [
            "http://lists.opensuse.org/opensuse-updates/2014-09/msg00024.html",
            "https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=759282"
          ],
          "cvss": 3.6,
          "summary": "The PEAR_REST class in REST.php in PEAR in PHP through 5.6.0 allows local users to write to arbitrary files via a symlink attack on a (1) rest.cachefile or (2) rest.cacheid file in /tmp/pear/cache/, related to the retrieveCacheFirst and useLocalCache functions."
        },
        "location": {
          "city": "Frankfurt am Main",
          "region_code": "05",
          "area_code": null,
          "longitude": 8.68417,
          "country_code3": null,
          "latitude": 50.11552,
          "postal_code": null,
          "dma_code": null,
          "country_code": "DE",
          "country_name": "Germany"
        },
        "http": {
          "robots_hash": null,
          "redirects": [],
          "securitytxt": null,
          "title": null,
          "sitemap_hash": null,
          "waf": "CacheWall (Varnish)",
          "robots": null,
          "server": "dcv 2wire Gateway 4D_WebSTAR_S/5.0 4D_WebSTAR_S/5.102.1 5.1.2600 2/Service Pack 3",
          "host": "18.193.150.188",
          "html": "",
          "location": "/",
          "securitytxt_hash": null,
          "sitemap": null,
          "html_hash": 0
        },
        "tags": [
          "cloud",
          "honeypot"
        ],
        "timestamp": "2021-05-05T15:20:58.361654",
        "hostnames": [
          "ec2-18-193-150-188.eu-central-1.compute.amazonaws.com"
        ],
        "org": "A100 ROW GmbH",
        "data": "PMS/1.71.0 Windows_7-x86-6.1, UPnP/1.0, PMS/1.72.0 Windows_XP-amd64-5.2, UPnP/1.0",
        "asn": "AS16509",
        "cpe23": [
          "cpe:2.3:a:openssl:openssl:0.9.7b"
        ],
        "isp": "Amazon.com, Inc.",
        "cpe": [
          "cpe:/a:openssl:openssl:0.9.7b"
        ],
        "domains": [
          "amazonaws.com"
        ],
        "ip_str": "18.193.150.188",
        "_id": "20f91c66-00a1-40e6-a035-a73812e143f2",
        "os": null,
        "_shodan": {
          "crawler": "49217c0cdcbcebaf23c2979ae16d4eba64180b1f",
          "ptr": true,
          "id": "dc0ab40d-a8ad-4cc6-93ea-15a565e20187",
          "module": "http-simple-new",
          "options": {}
        },
        "opts": {}
      }
    }
    ```

    **plugin.py**

    ```python
    import re
    import json
    from faraday_plugins.plugins.plugin import PluginXMLFormat
    
    class ExampleToolJsonParser:
    
        def __init__(self, xml_output):
            super().__init__(*arg, **kwargs)
            self.id = "shodan"
            self.name = "Shodan"
            self.plugin_version = "0.0.1"
            self.version = "1.0.0"
            self._command_regex = re.compile(r'^(shodan)\s+.*?')
            self._use_temp_file = True
            self._temp_file_extension = "json"
            self.filename_re = re.compile(r"(?<=download).\w+")
            self.filenameWithExtension_re = re.compile(r"(?<=download).*.(json)")
            self.json_keys = {'_shodan'} # This line is to search the _shodan key on the JSON file, that way we detect is from this plugin.


        def parseOutputString(self, output):
            """
            Here we receive the ouput as a JSON file because we already to the processCommandString,
            now its time to parse it and generate the faraday vulns, hosts, services, and much more.
            Once we assign the ip, the port, the vulns, and the hostname/s form the json file to there variables,
            we call the self.createAndAddHost(), self.createAndAddServiceToHost() and the self.createAndAddVulnToService()
            to send the json file data to Faraday.
            See more of this and more methods on the faraday_plugins/plugins/plugin.py starting from line 338.
            """
            output_dict = json.loads(output)
            ip = output_dict.get('ip_str')
            port = output_dict.get('port')
            vulns = output_dict.get('vulns')
            transport = output_dict.get('transport')
            hostnames = output_dict.get('hostnames')
            h_id = self.createAndAddHost(ip, hostnames=hostnames)
            s_id = self.createAndAddServiceToHost(h_id, "http", protocol=transport, ports=port)
            if vulns is not None:
                for name, vuln_info in vulns.items():
                    description = vuln_info.get('summary')
                    references = vuln_info.get('references')
                    self.createAndAddVulnToService(h_id, s_id, name, desc=description, severity=0, ref=references)


    
    
        def processCommandString(self, username, current_path, command_string):
            """
            This will check if the user has already add the -o 'file' or the method to get the output of the command
            on a JSON file. If not, will add the -o 'file' to the command and run it.
            Adds the path to a temporary file parameter to get .json output to the command string that the
            user has set.
            In this case, if the user has execute the search command on the Shodan tool,
            it will replace it by the download method to get the output on a json file.
            This returns the command_string to be execute it.
            """
            def __init__(self):
                super().processCommandString(username, current_path, command_string)
                file_name_with_extension = self.filenameWithExtension_re.search(command_string)
                if 'search' in command_string:
                    raise NotImplementedError('Shodan search command not available, use download instead.')
                if file_name_with_extension is None:
                    shodan_filename = self.filename_re.search(command_string).group(0).strip()
                else:
                    shodan_filename = file_name_with_extension.group(0).strip()
                return command_string.replace(shodan_filename, self._output_file_path, 1)

    
    def createPlugin():
        return ExampleToolJsonParser()
    ```
---

#### Test and Debug

You can test your plugin by enable the custom_plugins_folder setting, and try it with faraday.


You can also test your plugin from the command line.

##### Commands

**List all available plugins**

    Verify that the plugins is loaded by the plugin manager
    ```shell
    python -m faraday_plugins list-plugins
    
    Available Plugins:
    ...
    ...
    ...
    example_tool - Name of the tool
    Loaded Plugins: 84
  ```

**Test plugin report detection**

    Verify that your file is detected by your plugin
    
    ```shell
    python -m faraday_plugins detect-report /path/to/report.xml
    
    Plugin: example_tool
    ```


**Test plugin process report**

    Verify that your plugin parses the file ok and generate the json structure that will be loaded into faraday
    
    ```shell
    python -m faraday_plugins process-report --plugin_id YourPluginId /path/to/report.xml
    
    
    {"hosts": [{"ip": "10.23.49.232", "os": "linux", "hostnames": ["test.com"], "description": "", "mac": null, "credentials": [], "services": [{"name": "webserver", "protocol": "tcp", "port": 80, "status": "open", "version": "unknown", "description": "", "credentials": [], "vulnerabilities": [{"name": "Some vuln text", "desc": "", "severity": "low", "refs": [], "external_id": null, "type": "VulnerabilityWeb", "resolution": "", "data": "", "website": "", "path": "/example.php", "request": "", "response": "", "method": "", "pname": "", "params": "", "query": "", "category": ""}]}], "vulnerabilities": [], "scan_template": "", "site_name": "", "site_importance": "", "risk_score": "", "fingerprints": "", "fingerprints_software": ""}, {"ip": "10.232.62.20", "os": "linux", "hostnames": ["test.com"], "description": "", "mac": null, "credentials": [], "services": [{"name": "webserver", "protocol": "tcp", "port": 80, "status": "open", "version": "unknown", "description": "", "credentials": [], "vulnerabilities": [{"name": "Some other text", "desc": "", "severity": "low", "refs": [], "external_id": null, "type": "VulnerabilityWeb", "resolution": "", "data": "", "website": "", "path": "/login.php", "request": "", "response": "", "method": "", "pname": "", "params": "", "query": "", "category": ""}]}], "vulnerabilities": [], "scan_template": "", "site_name": "", "site_importance": "", "risk_score": "", "fingerprints": "", "fingerprints_software": ""}, {"ip": "10.12.37.24", "os": "linux", "hostnames": ["test.com"], "description": "", "mac": null, "credentials": [], "services": [{"name": "webserver", "protocol": "tcp", "port": 80, "status": "open", "version": "unknown", "description": "", "credentials": [], "vulnerabilities": [{"name": "Yet another vuln text", "desc": "", "severity": "low", "refs": [], "external_id": null, "type": "VulnerabilityWeb", "resolution": "", "data": "", "website": "", "path": "/example.php", "request": "", "response": "", "method": "", "pname": "", "params": "", "query": "", "category": ""}]}], "vulnerabilities": [], "scan_template": "", "site_name": "", "site_importance": "", "risk_score": "", "fingerprints": "", "fingerprints_software": ""}], "command": {"tool": "example_tool", "command": "example_tool", "params": "/path/to/report.xml", "user": "faraday", "hostname": "", "start_date": "2020-04-01T18:43:34.552623", "duration": 2650, "import_source": "report"}}
    ```


If you dont have faraday-server installed or dont have the custom_plugins_folder setting, you can use the ```--custom_plugins_folder``` parameter with any if the commands (list, detect and process)

Example:
```shell
python -m faraday_plugins list-plugins --custom-plugins-folder /home/user/.faraday/plugins/
```

**Debug**

In the ```PluginBase``` there is a logger defined in ```self.logger``` that you can use.

If you need to debug for plugins with the command line set this variable:

```shell
export PLUGIN_DEBUG=1
python -m faraday_plugins process appscan /path/to/report.xml
2019-11-15 20:37:03,355 - faraday.faraday_plugins.plugins.manager - INFO [manager.py:113 - _load_plugins()]  Loading Native Plugins...
2019-11-15 20:37:03,465 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [acunetix]
2019-11-15 20:37:03,495 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [amap]
2019-11-15 20:37:03,549 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [appscan]
2019-11-15 20:37:03,580 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [arachni]
2019-11-15 20:37:03,613 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [arp_scan]
2019-11-15 20:37:03,684 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [beef]
2019-11-15 20:37:03,714 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [brutexss]
2019-11-15 20:37:03,917 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [burp]
2019-11-15 20:37:03,940 - faraday.faraday_plugins.plugins.manager - DEBUG [manager.py:123 - _load_plugins()]  Load Plugin [dig]
...
```
