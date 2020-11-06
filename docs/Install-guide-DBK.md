Faraday's installers (.deb or .rpm) will install Faraday Server **as a service**.

**Faraday Server** is the interface between PostgreSQL and **Faraday Client** and the WebUI. The Server's responsibility is to transmit information between the client or WebUI and PostgreSQL, and make sure that they are kept in sync.

It is recommended to install Faraday Server on the same instance as PostgreSQL and use a reverse proxy server when deploying to production. See [NGINX setup] for instructions.

### System requirements

Prior to installing, you should make sure that your system meets the [system requirements] for Faraday.

!!! info ""
    Install PostgreSQL on faraday's server same machine or remote machine

<a name="linux"></a>
## Debian/Ubuntu/Kali
1. Download Faraday's installer from our [Github] or [Portal] (Paid Users)
2. Install **postgresql >= 9.6** (locally or in a [remote server]). In order to install PostgreSQL, you can run the following command:
<br/>
`$ sudo apt install postgresql`
<br/>
3. Go to your Download directory and run the following command:
<br/>
`$ sudo apt install ./yourInstallFileName.deb`
<br/>
Once installed, add your user to the faraday group:
<br/>
`$ sudo usermod -G faraday $USERNAME`
<br/>
Relogin
4. If PostgreSQL is running in a remote machine please follow these [remote server] instructions. If, instead, it is running locally, simply run:
<br/>
`$ sudo faraday-manage initdb`
<br/>
5. Import licenses from Portal
`$ sudo faraday-manage import-license`
<br/>
5. Start Faraday's server by running:
<br/>
`$ sudo systemctl start faraday-server`
<br/>

#### After installation

Once the installation is completed, we can start Faraday's server by running: 

```
$ faraday-server
```

We highly recommend you to check our [first steps] guide.

[NGINX Setup]:/NGINX-Setup
[Github]:https://github.com/infobyte/faraday/releases
[Portal]:http://portal.faradaysec.com/
[remote server]:/Remote-PostgreSQL-database-configuration
[first steps]:/first_steps
[system requirements]:/requirements