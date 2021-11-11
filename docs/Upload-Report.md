This wiki will help you to learn the different ways that Faraday has to import a report.

### Through the Web UI.

* Go to the tab **Status Report** and click on the button:  ![](./images/status_report/upload_report.png)
* Click on **Select File** in order to select the report that you are going to upload.
* Once you have selected the report, click on **Upload File** and your file will be uploaded.

### Through Faraday-Cli
_Faraday-Cli must be running in each case._


#### Faraday-Cli (Community)

It's possible to use Faraday in Command-Line Interface (CLI) mode, allowing you to process your reports in batch. So lets say you want to process the XML output of an nmap scan located in **/tmp/nmap_scan.xml** and send the results to a workspace called **project_one**. The way to do it using CLI mode would be to run:

    $ faraday-client --cli --workspace project_one --report /tmp/nmap_scan.xml

#### Cli (Professional and Corporate versions)

If you're using a Professional or Corporate version, you'll probably need to run Faraday as a certain user, with permissions to access your workspaces. You can pass your credentials using a simple json file that contains both your username and password. You have a template in the directory of your Faraday installation called credentials.json, but you are allowed to use any path and filename for this json file. The structure is this:

    {
        "username": "your_user_here",
        "password": "your_password_here"
    }


And then run Faraday:

    $ faraday-client --cli --workspace project_one --report /tmp/nmap_scan.xml --creds-file /path/to/file/credentials.json

### Through the API

In order to see information about uploading a report through the API, follow this [link](./API-Server.md).
