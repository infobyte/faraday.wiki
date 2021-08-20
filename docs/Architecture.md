# Technical introduction 

Faraday is a web application, the Server is made with python using Flask and the frontend is made with AngularJS (**we are moving to ReactJS**). It is deployed as a standard WSGI application. Its possible to interact with the Server using [Faraday CLI](./faraday-cli) and you can **automatize tool usage** with [Faraday agent](./agents.md).

![Faraday architecture overview](images/architecture/Faraday_Architecture.jpg)

## Faraday Server 

Faraday is accessed by a Web Browser or the Faraday CLI. Both clients communicate with Faraday Server via its [REST API](https://api.faradaysec.com/). 

The data is persisted within a PostgreSQL database, processed with python libraries as SQLAlchemy and Marshmallow.

The server has other main components as [the Report Processor](/Executive-Report/), or the Websocket Server. The latter provides information to the CLI and the Agents.

## Faraday CLI

Faraday CLI provides an interface for interacting with a terminal that allows the user to execute commands which results will be loaded inside Faraday Server. 
The CLI also allows the user to upload tool reports, create workspaces and configure your instance.

## Faraday Agent 

The Faraday Agents allows to automate the upload of different data to the server, such as integration with other applications or services; or execute some tools that the [Faraday plugins](Plugin-List.md) can process. Moreover, the Agents can be executed on any remote computer and its Executors can be written in any language.

## Burp / Zap Addons

Faraday has [Burp](Burp-proxy-extender.md)/[Zap](./Faraday-Zap-extension.md) Extensions that run inside the third party application. Using Faraday addons provides flexibility to ingress information inside Faraday Server from other applications.


# Appendix

## Database schema

Faraday manage command can generate the current database schema with:

```
faraday-manage database-schema
```


- [frontend](https://github.com/infobyte/faraday_angular_frontend)
- [server](https://github.com/infobyte/faraday)
- [faraday_client](https://github.com/infobyte/faraday-cli)
- [faraday_agent_dispatcher](https://github.com/infobyte/faraday_agent_dispatcher)
- [faraday_agent_parameters_types](https://github.com/infobyte/faraday_agent_parameters_types)
- [api_docs](https://api.faradaysec.com/)
- [faraday_plugins](https://github.com/infobyte/faraday_plugins)
- [burp_addon](https://github.com/infobyte/faraday_burp)
- [zap_addon](https://github.com/infobyte/faraday_zap)

