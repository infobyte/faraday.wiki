Faraday's installers (.deb or .rpm) will install Faraday Server **as a service**.

**Faraday Server** is the interface between PostgreSQL and **Faraday Client** and the WebUI. The Server's responsibility is to transmit information between the client or WebUI and PostgreSQL, and make sure that they are kept in sync.

It is recommended to install Faraday Server on the same instance as PostgreSQL and use a reverse proxy server when deploying to production. See [NGINX setup] for instructions.

<a name="centos/redhat"></a>
## CentOS7/RedHat7

#### Before installation

Please note that PostgreSQL YUM repository and Faraday, depend on EPEL repository for some packages. Users with RHEL, CentOS, etc. should install EPEL repo RPM along with PGDG repo RPMs to satisfy dependencies. In order to do that, follow these instructions:

If you are using RHEL, first run the following command:
```
$ subscription-manager repos --enable rhel-7-server-optional-rpms --enable rhel-7-server-extras-rpms
```

Run the following commands to install EPEL repo in RHEL or CentOS:
```
$ curl -o epel.rpm http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ rpm -Uvh epel.rpm
```
<a name="centos"></a>
#### Installing Faraday
1. Download Faraday's installer from our [Github] or [Portal] (Paid Users)
2. Install **postgresql >= 9.6** (locally or in a [remote server]). In order to install PostgreSQL, you can run the following command:
3. After the installation is completed, verify that PostgreSQL version is higher than 9.6 by running:
</br>
`$ psql -c "SELECT version()" postgres`
</br>
4. Go to your Download directory and run the following command:
</br>
`$ sudo yum install ./yourInstallFileName.rpm`
</br>
5. If PostgreSQL is running in a remote machine please follow these [remote server] instructions. If, instead, it is running locally, you need to open the **pg\_hba.conf** file. 
</br>
There, you need to modify the localhost authentication type from "ident" to "md5". To do this, change host IPV4 local and IPV6 local from "ident" to "md5":
    Open the pg\_hba.conf file (remember to specify the right PostgreSQL version):
    ```
    $ nano /var/lib/pgsql/POSTGRESQL_VERSION/data/pg_hba.conf
    ```
    Once you have opened the file, you need to edit the following lines so the authentication type is set from "ident" to "md5":
    ```
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            md5
    # IPv6 local connections:
    host    all             all             ::1/128                 md5
    ```
6. Restart PostgreSQL server and initialize the database:
```
$ sudo systemctl restart postgresql
$ sudo faraday-manage initdb
```
7. Start Faraday's server by running:
`$ systemctl start faraday-server`

#### After installation

Once the installation is completed, we can start Faraday's server by running:

```
$ faraday-server
```

***

If you find yourself lost, you can check this [first steps] guide.

[NGINX Setup]:/NGINX-Setup
[Github]:https://github.com/infobyte/faraday/releases
[Portal]:http://portal.faradaysec.com/
[remote server]:/Remote-PostgreSQL-database-configuration
[first steps]: /Workspaces