<a name="pypi"></a>
## Installation from PyPI

!!! info ""
    We recomend to install Faraday inside a [virtualenv].
    ```
    $ pip3 install virtualenv
    $ virtualenv faraday_venv
    $ source faraday_env/bin/activate
    ```

You can install Faraday from PyPI by running the following command:

```
$ pip3 install faradaysec
```

!!! danger ""
    In case the command gives some error, navigate to [troubleshooting](#troubleshooting-pypi).



#### After installation
Once the installation is completed, we can start Faraday's server configuration by running: 

```
$ faraday-server
```

You should see the following output:

```
Could not connect to PostgreSQL.

Please check:

  * if database is running
  * configuration settings are correct.

For first time installations execute:

  faraday-manage initdb
```

Now, run the following command:
```
faraday-manage initdb
```

You should receive the following output (different password):
```
username: faraday
password: a7e8d3seWqy5
```

Great! Your faraday server is ready, lets make it run:
```
faraday-server
```

We highly recommend you to check our [first steps] guide.

***

<a name="git-repo"></a>
## Installation from Git repo

In order to install Faraday's Community version, you can use pip to install Faraday or you can clone the repository.

Before installing Faraday, we need to create a virtualenv so Faraday runs in it. In order to install and create a virtualenv, run the following commands:

!!! info ""
    We recomend to install Faraday inside a [virtualenv].
    ```
    $ pip3 install virtualenv
    $ virtualenv faraday_venv
    $ source faraday_env/bin/activate
    ```

**Installing Faraday**

First, clone the repository:

```
$ git clone https://github.com/infobyte/faraday.git
```

Move into the repo's folder:
```
$ cd faraday/
```

Install Faraday:
```
$ pip3 install .
```

!!! danger ""
    In case the command gives some error, navigate to [troubleshooting](#troubleshooting-git-repo).

#### After the installation

Once the installation is completed, we can start Faraday's server configuration by running: 

```
$ faraday-server
```

You should see the following output:

```
Could not connect to PostgreSQL.

Please check:

  * if database is running
  * configuration settings are correct.

For first time installations execute:

  faraday-manage initdb
```

Now, run the following command:

```
faraday-manage initdb
```

You should receive the following output (different password):

```
username: faraday
password: a7e8d3seWqy5
```

!!! info ""
    Keep or Store these credentials, they are the only user available for accesing the WebUI or the Client.


Great! Your faraday server is ready, lets make it run:

```
faraday-server
```

We highly recommend you to check our [first steps] guide.

***

<a name="Nix"></a>
## Installation with Nix

Before installing Faraday, we need to install Nix so Faraday runs with it. In order to install it, run the following commands with a [sudo user]:

```
$ sh <(curl -L https://nixos.org/nix/install)
```
!!! danger ""
    Wait until seen this, if not, navigate to [troubleshooting](#troubleshooting-nix).

```
Installation finished! To ensure that the necessary environment
variables are set, either log in again, or type

  . ~/.nix-profile/etc/profile.d/nix.sh

in your shell.
```

Next, activate your nix installation running this:

```
$ echo '. ~/.nix-profile/etc/profile.d/nix.sh' >>~/.bashrc
```

Relogin, and Check the Nix Installation:

```
$ nix --version
```

For more information about Nix, please follow this [link](https://nixos.org/guides/nix-pills/install-on-your-running-system.html).

**Installing Faraday**

```
$ git clone git@github.com:infobyte/faraday.git
$ cd faraday-dev/
$ nix-shell
```

Once the nix-shell command finish, run:

```
$ faraday-server
```

#### After installation

Once the installation is completed, we can start Faraday's server by running:

```
$ faraday-server
```

***

## Troubleshooting

### Troubleshooting Pypi

If you're getting the following error:

```
    Complete output from command python setup.py egg_info:
    running egg_info
    creating pip-egg-info/psycopg2.egg-info
    writing pip-egg-info/psycopg2.egg-info/PKG-INFO
    writing dependency_links to pip-egg-info/psycopg2.egg-info/dependency_links.txt
    writing top-level names to pip-egg-info/psycopg2.egg-info/top_level.txt
    writing manifest file 'pip-egg-info/psycopg2.egg-info/SOURCES.txt'
    Error: b'You need to install postgresql-server-dev-NN for building a server-side extension or libpq-dev for building a client-side application.\n'

    ----------------------------------------
Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-install-mkj8d84u/psycopg2/
```

You never install PostgreSQL before, you must install it first, by doing this:

```
$ sudo apt install postgresql-dev-11
```

Once you uninstalled this, run the [pip3 command](#installation-from-pypi) again.

```
$ pip3 install faradaysec
```

### Troubleshooting Git Repo

If you're getting the following error:

```
    Complete output from command python setup.py egg_info:
    running egg_info
    creating pip-egg-info/psycopg2.egg-info
    writing pip-egg-info/psycopg2.egg-info/PKG-INFO
    writing dependency_links to pip-egg-info/psycopg2.egg-info/dependency_links.txt
    writing top-level names to pip-egg-info/psycopg2.egg-info/top_level.txt
    writing manifest file 'pip-egg-info/psycopg2.egg-info/SOURCES.txt'
    Error: b'You need to install postgresql-server-dev-NN for building a server-side extension or libpq-dev for building a client-side application.\n'

    ----------------------------------------
Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-install-mkj8d84u/psycopg2/
```

You never install PostgreSQL before, you must install it first, by doing this:

```
$ sudo apt install postgresql-dev-11
```

Once you uninstalled this, run the [pip3 command](#installation-from-git-repo) again.

```
$ pip3 install .
```

### Troubleshooting Nix

**directory /nix exists, but is not writable by you**

If you never install Nix before, this error appears because you have installed Faraday's server or client .deb or .rpm on the system. 
You must uninstall it first, by doing this:

```
$ sudo apt remove faraday-server
```
Once you uninstalled this, remove /nix directory and then run the [Nix command](#installation-with-nix) again.

```
$ sudo rm -rf /nix
```

**Error: while setting up the build environment: mounting /proc: Operation not permitted**

This happens when running Nix on a container like LXC or similar. In this cases, you should disable the sandbox.

First, create the following file:

```
$ ~/.config/nix/nix.conf
```

Run the following command to add the flag to the file:

```
echo 'sandbox = false' >> ~/.config/nix/nix.conf
```

The, run the [Nix command](#installation-with-nix) again.

[sudo user]:https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-18-04-quickstart
[virtualenv]:https://virtualenv.pypa.io/en/latest/installation.html
[first steps]:(/first_steps.md)