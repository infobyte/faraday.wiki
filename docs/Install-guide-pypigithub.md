In order to install Faraday Community version, you can use pip to install Faraday or you can clone the repository.

!!! info ""
    We recomend to install Faraday inside a [virtualenv].
    ```
    pip3 install virtualenv
    virtualenv faraday_venv
    source faraday_venv/bin/activate
    ```

<a name="pypi"></a>
## Installation from PyPI

You can install Faraday from PyPI by running the following command:

```
pip3 install faradaysec
```

<a name="git-repo"></a>
## Installation from GitHub 

First, clone the repository:

```
git clone https://github.com/infobyte/faraday.git
```

Move into the repo's folder:
```
cd faraday/
```

Install Faraday:
```
pip3 install .
```

<a name="after-install"></a>
## After Installation

Once the installation is completed, make sure you have a PostgreSQL (local or [remote])

Then initialize Faraday DB  
This will be generate a random password, use it for <a href="http://localhost:5985" target="_blank">Faraday WebUI</a> and change it
```
faraday-manage initdb
```

Start Faraday server by running:
```
faraday-server
```

We highly recommend you to check our [First Steps] guide.

[remote]:/Remote-PostgreSQL
[virtualenv]:https://virtualenv.pypa.io/en/latest/installation.html
[First Steps]:/First-Steps
