# Faraday CLI
Use faraday directly from your favorite terminal

=== "Install from source"

    ```shell
    git clone git@gitlab.com:faradaysec/images/faraday-cli/.git && cd faraday-cli && pip install .
    ```

=== "Install from pip"

    ```
    TBA
    ```

### Adding Autocomplete to our shell

=== "Zsh"
    ```shell
    echo ". $(pwd/images/faraday-cli/-autocomplete_zsh.sh" >> $HOME/.zshrc
    ```

=== "Bash"
    ```shell
    echo ". $(pwd/images/faraday-cli/-autocomplete_bash.sh" >> $HOME/.bashrc
    ```

## Commands

### Login

Configure auth for farday-cli

```shell
$ faraday-cli auth
```

![Example](/images/faraday-cli/auth.svg){: style="width:100%;"}

### View faraday-cli status

```shell
$ faraday-cli status
```

```
Faraday Cli - Status

faraday_url            token                                                ssl_verify
---------------------  -----------------------------------------------------  ------------
http://localhost:5985  XXXXXXXXX                                              False

workspace
-----------
demo
```

### Select default workspace

```shell
$ faraday-cli workspace -a select -n WORKSPACE_NAME
```

### Import vulns from tool report

```shell
$ faraday-cli report "/path/to/report.xml"
```

### Import vulns from command

```shell
$ faraday-cli command "ping -c 1 www.google.com"
```

### List workspaces

```shell
$ faraday-cli workspace
```
![Example](/images/faraday-cli/list_workspace.svg){: style="width:100%;"}

### Create a workspace

```shell
$ faraday-cli workspace -a create -n WORKSPACE_NAME
```

### Delete a workspace

```shell
$ faraday-cli workspace -a delete -n WORKSPACE_NAME
```

### List hosts of a workspace

```shell
$ faraday-cli host
```
![Example](/images/faraday-cli/list_hosts.svg){: style="width:100%;"}

### Get host

```shell
$ faraday-cli host -a get -hid HOST_ID
```
![Example](/images/faraday-cli/get_host.svg){: style="width:100%;"}

### Create hosts

```shell
$ faraday-cli host -a create -d '[{"ip": "stan.local", "description": "some server"}]'
```
or pipe it
```shell
$ echo '[{"ip": "stan.local", "description": "some server"}]' | faraday-cli host -a create --stdin
```
![Example](/images/faraday-cli/create_host.svg){: style="width:100%;"}

### Delete host

```shell
$ faraday-cli host -a delete -hid HOST_ID
```

### List agents

```shell
$ faraday-cli agent
```

### Get agent

```shell
$ faraday-cli agent -a get -aid 1
```

### Run executor

```shell
$ faraday-cli agent -a run -aid 1 -eid 1 -p '{"port_list": "1-9000", "target": "192.168.66.1"}'
```

![Example](/images/faraday-cli/agent.svg){: style="width:100%;"}
