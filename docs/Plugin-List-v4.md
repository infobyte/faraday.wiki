The main purpose of Faraday is to re-use the available tools in the community to take advantage of them in a multiuser way.

> You break it. We keep track of the pieces!

To maximize flexibility Faraday Plugins run only on the client, which means you can have custom, private plugins all for yourself!

There are three kinds of plugins available for Faraday; **console**, **report** and **API** also called **online**. However, these are not mutually exclusive, meaning that some tools have more than one Plugin to process their output. For example, **Nmap** has a Console plugin which allows you to run it directly from ZSH, but it also has a Report one, in order to import scans that were run outside of Faraday.

### Console

Check [Faraday-Cli](https://docs.faraday-cli.faradaysec.com/) to use this feature!

Plugins that intercept commands, fired directly when a command is detected in the console. These are transparent to you and no additional action on your part is needed.

### Report

Use the web UI to import reports. Check this [Article](../Report)! 

### API

Plugin connectors or online (BeEF, Metasploit, [Burp](https://portswigger.net/bappstore/82f3cbaea46c4f158fd85bbccc90c31c)), these connect to external APIs or databases, or talk directly to [Faraday's API](https://api.faradayec.com).

### Custom

If you think your favourite tool is missing [code your own plugin](/Basic-plugin-development) or [ask us to do it](https://support.faradaysec.com/portal/en/newticket)!


* [Acunetix](https://twitter.com/acunetix) (REPORT) (XML)
* [Amap](https://www.thc.org/thc-amap/) (CONSOLE)
* [Appscan](https://www.hcltechsw.com/appscan) (REPORT)
* [AppSpider](https://www.rapid7.com/products/appspider/) (REPORT)
* [Arachni](https://twitter.com/ArachniScanner) (REPORT, CONSOLE) (XML)
* [arp-scan](http://linux.die.net/man/1/arp-scan) (CONSOLE)
* [AWS Prowler](https://github.com/toniblyx/prowler) (REPORT)
* [Bandit](https://pypi.org/project/bandit/) (REPORT)
* [BeEF](https://twitter.com/beefproject) (API)
* [Brutexss](https://github.com/rajeshmajumdar/BruteXSS) (REPORT)
* [Burp, BurpPro](https://twitter.com/Burp_Suite) (REPORT, API) (XML)
* [Core Impact, Core Impact](https://twitter.com/CoreSecurity) (REPORT) (XML)
* Dig (CONSOLE)
* [Dirb](http://tools.kali.org/web-applications/dirb) (CONSOLE)
* Dirsearch (REPORT,CONSOLE)
* [Dnsenum](https://github.com/fwaeytens/dnsenum) (CONSOLE)
* [Dnsmap](https://github.com/makefu/dnsmap) (CONSOLE)
* [Dnsrecon](https://github.com/darkoperator/dnsrecon) (CONSOLE)
* [Dnswalk](https://github.com/leebaird/discover) (CONSOLE)
* [evilgrade](http://twitter.com/infobytesec) (API)
* [Fierce](http://tools.kali.org/information-gathering/fierce) (CONSOLE, REPORT)
* [Fortify](https://www.microfocus.com/en-us/cyberres/application-security/static-code-analyzer) (REPORT)
* [Fruitywifi](http://www.fruitywifi.com/index_eng.html) (API)
* ftp (CONSOLE)
* [Goohost](http://www.aldeid.com/wiki/Goohost) (REPORT, CONSOLE) (XML)
* [hping3](http://tools.kali.org/information-gathering/hping3) (CONSOLE)
* [Hydra](https://www.thc.org/thc-hydra) (CONSOLE) (XML)
* Ip360 (REPORT)
* [Junit](https://digital.ai/technology/junit) (REPORT)
* [Lynis](https://cisofy.com/lynis/) (REPORT)
* [Maltego](https://www.paterva.com/web6/products/maltego.php) (REPORT)
* [Microsoft Baseline Security Analyzer](https://www.microsoft.com) (REPORT)
* [Medusa](http://h.foofus.net/?page_id=51 ) (CONSOLE)
* [Metasploit](https://twitter.com/metasploit), (REPORT, API) (XML) XML report
* [Naabu](https://github.com/projectdiscovery/naabu) (CONSOLE) (REPORT)
* [Ncrack](https://nmap.org/ncrack/) (REPORT)
* [Ndiff](https://nmap.org/ndiff/) (REPORT, CONSOLE)
* [Nessus](https://twitter.com/tenablesecurity), (REPORT) (XML .nessus)
* Netdiscover (CONSOLE)
* [Netsparker](https://twitter.com/Netsparker) (REPORT) (XML)
* Netsparker Cloud (REPORT)
* [Nexpose, Nexpose Enterprise](https://twitter.com/rapid7), (REPORT) (simple XML, XML Export plugin (2.0))
* [NextNet](https://nextnetproject.eu/) (CONSOLE)
* [Nikto](https://cirt.net/Nikto2) (REPORT, CONSOLE) (XML)
* [Nipper](https://www.titania.com/products/nipper/) (REPORT)
* [Nmap](https://twitter.com/nmap) (REPORT, CONSOLE) (XML)
* [Nuclei](https://github.com/projectdiscovery/nuclei) (REPORT)
* [OpenScap](https://www.open-scap.org/) (REPORT)
* [Openvas](https://twitter.com/openvas) (REPORT) (XML)
* [PasteAnalyzer](https://github.com/Ezequieltbh/pasteAnalyzer) (CONSOLE)
* [Peeping Tom](https://bitbucket.org/LaNMaSteR53/peepingtom/) (CONSOLE)
* ping (CONSOLE)
* [propecia](http://packetstormsecurity.com/files/14232/propecia.c.html) (CONSOLE)
* [Qualysguard](https://www.qualys.com/) (REPORT) (XML)
* [QualysWebApp](https://www.qualys.com/apps/web-app-scanning/) (REPORT)
* [rdpscan](https://github.com/robertdavidgraham/rdpscan) (CONSOLE)
* [Recon-NG](https://hackertarget.com/recon-ng-tutorial/) (REPORT)
* [Retina](http://www.beyondtrust.com/Products/RetinaNetworkSecurityScanner/) (REPORT) (XML)
* [Reverseraider](http://sourceforge.net/projects/complemento/files/) (CONSOLE)
* [Shodan](https://twitter.com/shodanhq) (API)
* [Skipfish](https://code.google.com/p/skipfish/) (CONSOLE)
* [SonarQube](https://www.sonarqube.org/) (REPORT)
* [SourceClear](https://app.sourceclear.io/login) (REPORT)
* [SSHdefaultscan](https://github.com/atarantini/sshdefaultscan) (CONSOLE)
* [SSL Labs](https://www.ssllabs.com/) (REPORT)
* [SSLyze](https://github.com/nabla-c0d3/sslyze) (REPORT, CONSOLE) (XML)
* [Sublist3r](https://github.com/aboul3la/Sublist3r) (REPORT,CONSOLE)
* Telnet (CONSOLE)
* [Theharvester](https://github.com/laramies/theHarvester) (CONSOLE)
* Traceroute (CONSOLE)
* [W3af](https://twitter.com/w3af) (REPORT) (XML)
* [Wapiti](http://wapiti.sourceforge.net/) (CONSOLE)
* Wcscan (CONSOLE)
* [WebInspect](https://resources.infosecinstitute.com/webinspect/#gref) (REPORT,CONSOLE)
* [Wfuzz](https://github.com/xmendez/wfuzz) (CONSOLE)
* [Wfuzz](https://wfuzz.readthedocs.io/en/latest/index.html) (CONSOLE)
* [WhatWebPlugin](https://morningstarsecurity.com/research/whatweb) (REPORT)
* [WhiteSource](https://www.whitesourcesoftware.com/) (REPORT)
* whois (CONSOLE)
* [WPScan](https://wpscan.org/) (CONSOLE)
* [Xsssniper](https://github.com/gbrindisi/xsssniper) (REPORT)
* [X1, Onapsis](https://twitter.com/onapsis) (REPORT) (XML)
* [Zap](https://twitter.com/zaproxy) (REPORT) (XML)