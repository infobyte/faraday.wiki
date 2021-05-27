!!! info "" 
    **Important**  
    You need to have installed <a href="https://brew.sh/" target="_blank">`brew`</a> package manager in advance  
    You must install Faraday inside a Python Virtual Environment to avoid issues with native OSX Python

## Installation for MacOS 

!!! info ""
    Tested on MacOS 10.15 (Catalina) and MacOS 11.0 (Big Sur)

Install Python and PostgreSQL using `brew`
```
brew install postgres
brew install python
```

First, clone the repository:

```
git clone https://github.com/infobyte/faraday.git
```

Move into the repo's folder:
```
cd faraday/
```

Create Virtual Environment (Using Python3 PATH from `brew` package)
```
/usr/local/bin/python3 -m venv venv
source venv/bin/activate
```

Install Faraday:
```
pip3 install .
```

!!! error ""
    If you find below error in MacOS **Big Sur** when installing `Pillow` dependency
    ```
    The headers or library files could not be found for jpeg,
    a required dependency when compiling Pillow from source.
    ```
    Install `libjpeg` with `brew`
    ```
    brew install libjpeg
    ```

## After Installation

###Initialize Faraday DB

This will generate a random password, use it for <a href="http://localhost:5985" target="_blank">Faraday WebUI</a> and change it
```
faraday-manage initdb
```

Start Faraday server by running:
```
faraday-server
```

We highly recommend you to check our [First Steps] guide.

[First Steps]:/First-Steps
