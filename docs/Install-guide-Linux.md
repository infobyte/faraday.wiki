# Installation Guide for Ubuntu/Debian/Kali/CentOS/RedHat

## PostgreSQL
Install PostgreSQL >= **9.6** (local or [remote])  
Follow the installation guide from PostgreSQL site for:

* [Ubuntu](https://www.postgresql.org/download/linux/ubuntu/)

* [Debian](https://www.postgresql.org/download/linux/debian/)

* [Redhat](https://www.postgresql.org/download/linux/redhat/)

## Redis

Install Redis using apt-get

```
apt-get redis-server
```
Then add into the server.ini(/faraday/.faraday/config):

```
redis_session_storage = localhost
```

## Installing Faraday
### Step 1 - Downloading Faraday Installer
To download Faraday installer (.deb or .rpm)  

*    [GitHub](https://github.com/infobyte/faraday/releases) for Community Edition  

*    [Faraday Portal](https://portal.faradaysec.com) for Professional/Corporate

### Step 2 - Installing the package
Go to your Download directory and run the following command  
```
sudo apt install ./faraday-server_amd64.deb
```
  or
```
sudo yum install ./faraday-server_amd64.rpm
```
### Step 3 - Adding User to faraday Group

Once installed, add your user to the faraday group and **re-login**

```
sudo usermod -aG faraday $USER
```
### Step 4 - Initializing the Database (**first time only**)   

This will generate a random password, use it for [Faraday Web UI](http://localhost:5985) and change it  

```
faraday-manage initdb
```

## Importing License (Professional/Corporate **only**) 

```
faraday-manage import-license
```

## Running Faraday

Start Faraday server by running:  

```
sudo systemctl start faraday-server
```

We highly recommend you to check our [First Steps] guide.

[remote]:../Remote-PostgreSQL
[First Steps]:../First-Steps
