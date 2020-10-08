Faraday's installers (.deb or .rpm) will install Faraday Server **as a service**.

**Faraday Server** is the interface between PostgreSQL and **Faraday Client** and the WebUI. The Server's responsibility is to transmit information between the client or WebUI and PostgreSQL, and make sure that they are kept in sync.

It is recommended to install Faraday Server on the same instance as PostgreSQL and use a reverse proxy server when deploying to production. See [Nginx setup](https://github.com/infobyte/faraday/wiki/NGINX-Setup) for instructions.


<a name="index"></a>
* [Debian/Ubuntu/Kali](#linux)
* [CentOS7/RedHat7](#centos/redhat)
* [Mac OSx](#macos)
* [Binary Files](#binary-files)
* [Installation from PyPI](#pypi)
* [Installation from Git repo](#git-repo)

<a name="binary-files"></a>
## Binary files

#### Downloading Faraday

1. Download Faraday's installer from our Github [project](https://github.com/infobyte/faraday/releases)

2. Once you have downloaded the package, you need to unzip it:

```
$ unzip linux_binaries.zip
```

This binary package contains four executable files:

* faraday-client
* faraday-server
* faraday-manage
* faraday-fplugin

3. In order to install Faraday, please run the file **faraday-server**:

```
$ ./faraday-server
```

Once the installation is completed, we can run every executable file as follow:

* To run Faraday's Server:

    ```
    $ ./faraday-server
    ```

* To run Faraday's Client:
    ```
    $ ./faraday-client
    ```

* To run Faraday's Manage:
    ```
    $ ./faraday-manage
    ```

* To run Faraday's Plugin:
    ```
    $ ./faraday-fplugin
    ```

<a name="pypi"></a>
## Installation from PyPI

You can install Faraday from PyPI by running the following command:

```
$ pip install faradaysec
```

#### After installation

Once the installation is completed, we can start Faraday's server by running: 

```
$ faraday-server
```

To know how to run Faraday's multiple commands, please follow this [link](https://github.com/infobyte/faraday/wiki/How-to-run-Faraday).

<a name="git-repo"></a>
## Installation from Git repo

In order to install Faraday's Community version, you can use pip to install Faraday or you can clone the repository.

Before installing Faraday, we need to create a virtualenv so Faraday runs in it. In order to install and create a virtualenv, run the following commands:

```
$ pip install virtualenv
$ virtualenv faraday_venv
$ source faraday_env/bin/activate
```

For more information about virtualenv, please follow this [link](https://virtualenv.pypa.io/en/latest/userguide/).

**Installing Faraday**

* Installing using Pip
```
$ pip install git+git@github.com:infobyte/faraday.git
```

* Cloning the repository:

```
$ git clone git@github.com:infobyte/faraday.git
$ cd faraday-dev/
$ python setup.py install
```

#### After installation

Once the installation is completed, we can start Faraday's server by running:

```
$ faraday-server
```

To know how to run Faraday's multiple commands, please follow this [link](https://github.com/infobyte/faraday/wiki/How-to-run-Faraday).

***
