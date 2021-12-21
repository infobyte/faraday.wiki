In order to install Faraday Community version, you can use pip to install Faraday or you can clone the repository.

!!! info ""
    We recomend to install Faraday inside a [virtualenv].
    ```
    pip3 install virtualenv
    virtualenv faraday_venv
    source faraday_venv/bin/activate
    ```

## PostgreSQL
Install PostgreSQL >= **9.6** (local or [remote])  
Follow the installation guide from PostgreSQL site for:

*   [Ubuntu](https://www.postgresql.org/download/linux/ubuntu/)

*   [Debian](https://www.postgresql.org/download/linux/debian/)

*   [Redhat](https://www.postgresql.org/download/linux/redhat/)

## Redis

Install Redis using apt-get

```
apt-get redis-server
```
Then add into the server.ini(/faraday/.faraday/config):

```
redis_session_storage = localhost
```

## Installation from PyPI

You can install Faraday from PyPI by running the following command:

```
pip3 install faradaysec
```

## Installation from GitHub 

First, clone the repository:

```
git clone git@github.com:infobyte/faraday.git
```
Clone Frontend:
```
git clone https://github.com/infobyte/faraday_angular_frontend.git faraday/frontend
```
Move into the repo's folder:
```
cd faraday
```
Install Faraday:
```
pip install .
```

## After Installation

Once the installation is completed, make sure you have a PostgreSQL (local or [remote])

Then initialize the database  
This will generate a random password, use it for <a href="http://localhost:5985" target="_blank">Faraday Web UI</a> and change it
```
faraday-manage initdb
```

Start Faraday server by running:
=== "As a service"
    ```
    sudo systemctl start faraday-server
    ```
=== "As a process"
    ```
    faraday-server
    ```

We highly recommend you to check our [First Steps] guide.

[remote]:../Remote-PostgreSQL
[virtualenv]:https://virtualenv.pypa.io/en/latest/installation.html
[First Steps]:../First-Steps
