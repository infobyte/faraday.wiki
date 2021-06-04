

###Before installation

Please note that PostgreSQL YUM repository and Faraday, depend on EPEL repository for some packages. Users with RHEL, CentOS, etc. should install EPEL repo RPM along with PGDG repo RPMs to satisfy dependencies. In order to do that, follow these instructions:

If you are using RHEL, first run the following command: 

Install EPEL using the following command:
```
yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
```
Refresh repo by typing the following command: 
```
yum repolist

```

### RedHat8 Installation Guide

1. Install PostgreSQL >= **9.6** (local or [remote]).
   Follow the Postgres installation guide for Redhat: <a href="https://www.postgresql.org/download/linux/redhat/" target="_blank">Postgres(RedHat) </a>  

2. Download Faraday installer (.rpm)  
<a href="https://github.com/infobyte/faraday/releases" target="_blank">GitHub</a> for Community Edition  
<a href="https://portal.faradaysec.com/" target="_blank">Faraday Portal</a> for Professional/Corporate

3. Go to your Download directory and run the following command  

```
sudo yum install ./faraday-server_amd64.rpm
```

4. Once installed, add your user to the faraday group and **re-login**
```
sudo usermod -aG faraday $USER
```

5. Initialize database (**first time only**)   
   This will generate a random password, use it for <a href="http://localhost:5985" target="_blank">Faraday Web UI</a> and change it  
```
faraday-manage initdb
```

6. Import license from Faraday Portal (**Professional/Corporate** only)  
```
faraday-manage import-license
```

7. Start Faraday server by running:  
```
sudo systemctl start faraday-server
```

We highly recommend you to check our [First Steps] guide.

[remote]:../Remote-PostgreSQL
[First Steps]:../First-Steps
