<a name="linux"></a>

### Ubuntu/Debian/Kali/CentOS/RedHat

1. Install PostgreSQL >= **9.6** (local or [remote])  
   Follow the install guide from PostgreSQL site for:  
   <a href="https://www.postgresql.org/download/linux/ubuntu/" target="_blank">Ubuntu</a>  
   <a href="https://www.postgresql.org/download/linux/debian/" target="_blank">Debian/Kali</a>  
   <a href="https://www.postgresql.org/download/linux/redhat/" target="_blank">RedHat/CentOS</a>  

2. Download Faraday installer (.deb or .rpm)  
<a href="https://github.com/infobyte/faraday/releases" target="_blank">GitHub</a> for Community Edition  
<a href="https://portal.faradaysec.com/" target="_blank">Faraday Portal</a> for Professional/Corporate

3. Go to your Download directory and run the following command  
```
sudo apt install ./faraday-server_amd64.deb
```
  or
```
sudo yum install ./faraday-server_amd64.rpm
```

4. Once installed, add your user to the faraday group and re-login
```
sudo usermod -aG faraday $USER
```

5. Initialize PostgreSQL (first time only)   
   This will be generate a random password, use it for <a href="http://localhost:5985" target="_blank">Faraday WebUI</a> and change it  
```
sudo faraday-manage initdb
```

6. Import license from Faraday Portal (**Professional/Corporate** only)  
```
sudo faraday-manage import-license
```

7. Start Faraday server by running:  
```
sudo systemctl start faraday-server
```

We highly recommend you to check our [First Steps] guide.

[remote]:/Remote-PostgreSQL
[First Steps]:/First-Steps
