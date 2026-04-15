Welcome to the sysadmin wiki!

# Introduction
You can find here my personal wiki where the main useful information, orders, links helping me daily are gathered.

# Memento / Sheet cheats
|Subject|Link|
|--|--|
|Bash|[MementoBash](https://github.com/crea28/sysadmin/wiki/MementoBash)|
|GNU-Debian|[MementoDebian](https://github.com/crea28/sysadmin/wiki/MementoDebian)|
|SysAdmin|[MementoSysAdmin](https://github.com/crea28/sysadmin/wiki/MementoSysAdmin)|
|Docker|[MementoDocker](https://github.com/crea28/sysadmin/wiki/MementoDocker)|
|MySQL|[MementoMySQL](https://github.com/crea28/sysadmin/wiki/MementoMySQL)|
|PostgreSQL|[MementoPostgreSQL](https://github.com/crea28/sysadmin/wiki/MementoPSQL)|
|Compression tools|[MementoCompression](https://github.com/crea28/sysadmin/wiki/MementoCompressionTools)|

# Security tools
## :warning: Disclaimer :warning:
**Disclaimer:** Ethical hacking, also known as penetration testing, is a valuable and legitimate activity when performed with the appropriate permissions and in an ethical manner. The information and commands presented on this website are intended for educational and training purposes only. The use of these techniques or tools on systems or networks that you do not own or have explicit permission to test is illegal and unethical.

Attempting to exploit vulnerabilities on production systems or systems that you do not have permission to test can result in criminal and civil liability, as well as damage to critical infrastructure or data.

Security Tools list : 
- [OpenVas](#openVas-installation)
- [NMAP](#nmap)
- [Hydra](#hydra)
- [Metasploit](#metaploit)
- [WPScan](#wpscan)


## OpenVas Installation
### Introduction

OpenVAS (Open Vulnerability Assessment System) is a free and open-source vulnerability scanner that can be used to perform comprehensive vulnerability assessments of web applications, networks, and operating systems. OpenVAS can detect vulnerabilities and misconfigurations in target systems and provide detailed reports of its findings.

OpenVAS is composed of several components, including a server, a management interface, and various scanning modules. The server component runs vulnerability tests and provides the results to the management interface, which can be accessed via a web-based user interface or a command-line interface. The scanning modules are responsible for performing the actual vulnerability scans and can be customized to fit specific needs.

OpenVAS is a powerful tool that can be used for both network and web application penetration testing. It includes a large database of known vulnerabilities, and its scanning capabilities can be extended with plugins and custom scripts. Additionally, OpenVAS provides support for various security standards, including CVE (Common Vulnerabilities and Exposures) and OVAL (Open Vulnerability and Assessment Language).

### Docker-compose update

> sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

> sudo chmod +x /usr/local/bin/docker-compose

> docker-compose --version


### Installation
> curl -f -L https://greenbone.github.io/docs/latest/_static/docker-compose-22.4.yml -o docker-compose.yml

> sudo docker-compose -f docker-compose.yml -p greenbone-community-edition up -d

### Access
Now you can open a browser and go to [http://127.0.0.1:9392/](http://127.0.0.1:9392/ )

### Stop containers
> sudo docker-compose -f docker-compose.yml -p greenbone-community-edition stop

### Restart containers
> sudo docker-compose -f docker-compose.yml -p greenbone-community-edition restart

### Update datas
> sudo docker-compose -p greenbone-community-edition exec -u ospd-openvas ospd-openvas greenbone-nvt-sync

> sudo docker-compose -p greenbone-community-edition exec -u gvmd gvmd greenbone-feed-sync --type SCAP

> sudo docker-compose -p greenbone-community-edition exec -u gvmd gvmd greenbone-feed-sync --type CERT

> sudo docker-compose -p greenbone-community-edition exec -u gvmd gvmd greenbone-feed-sync --type GVMD_DATA

## NMAP
### Introduction
Nmap (Network Mapper) is a popular open-source tool for network exploration and security auditing. It is used to discover hosts and services on a network, identify open ports and operating systems, and perform security assessments of network devices.

Nmap is a command-line tool that provides a wide range of scanning options, including ping scans, TCP scans, UDP scans, and OS detection. It can also perform advanced scans, such as SYN scans and FIN scans, to identify specific types of network activity.

### Command summary

|Command|Description|
|--|--|
|nmap __target__|Scan by default|
|nmap -v __target__|Scan by default with verbose option|
|nmap -v -A __target__|Scan with OS detection|
|nmap -sV __target__|Scan with version detection|

### Add external script


## Metaploit
### Introduction
Metasploit is a widely used and powerful penetration testing tool that can be used to identify and exploit vulnerabilities in systems. It is an open-source framework that provides a range of features, including exploit development, payload generation, and post-exploitation activities.

Metasploit includes a large database of known vulnerabilities and exploits that can be used to identify vulnerabilities in target systems and launch attacks against them. It also includes features such as automated exploitation and brute-force attacks, making it a powerful tool for penetration testing.

Metasploit can be used for various types of penetration testing, including network penetration testing, web application penetration testing, and mobile device penetration testing. It is highly customizable and can be extended with various plugins and modules.

### Installation

According to the [official documentation](https://docs.metasploit.com/docs/using-metasploit/getting-started/nightly-installers.html) : 

> curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb > msfinstall

> chmod 755 msfinstall

> ./msfinstall


## Hydra
### Introduction

The Hydra tool is a password cracking tool that is used for brute-forcing login credentials on various network protocols and services. It can be used to automate password guessing attacks against systems that use weak or default login credentials. Hydra is a command-line tool that supports a wide range of protocols and authentication methods, including HTTP, SSH, FTP, Telnet, MySQL, and many others. It is primarily used by security professionals and penetration testers to test the security of network systems and to identify vulnerabilities in login systems.

### Installation
The installation is very simple, under GNU-Debian : 

> apt-get update

> apt-get install hydra

### How to use Hydra

Start with this list of flags and options : 
> hydra -v

The syntax of Hydra is pretty simple. The server used is hosted at 192.168.1.22. 

The command try to test the credentials for SSH : 

> hydra -l monuser -p babayaga 192.168.1.22 ssh

Here the result : 
```
[DATA] attacking ssh://192.168.1.22:22/
[22][ssh] host: 192.168.1.22   login: monuser   password: babayaga
1 of 1 target successfully completed, 1 valid password found
```
Pretty fun isn't it ?

If we prefer use a wordlists : 

> hydra -L users.txt -P pass.txt 192.168.1.22 ssh

Here is a list of options that you can use :

|Options|Description|
|--|--|
|-h|Get help|
|-S|SSL connecton|
|-s|Add a specific port|
|-e ns|"n" for empty passwords and "s" for empty logins"|
|-C __file__|It's an alternative of -L/-P. Syntax : "login:password"|
|-M __file__|Add a specific list of servers|
|-t|Number of parallel task|
|-v / -V / -d |Verbose/Debug mode|
|-4 / -6|Use ipv4 or ipv6|

## WPScan
### Introduction

WPScan is a security scanner specifically designed to identify vulnerabilities in WordPress websites. It helps security professionals and website administrators detect issues such as outdated plugins, weak passwords, misconfigurations, and known vulnerabilities in WordPress core, themes, and plugins. WPScan uses a comprehensive vulnerability database and is commonly used for both proactive security assessments and penetration testing. It's a command-line tool.

### How to use wpscan

```
sudo docker run -it --rm wpscanteam/wpscan --url MY_URL --detection-mode aggressive
sudo docker run -it --rm wpscanteam/wpscan --url MY_URL --enumerate vp --enumerate t --enumerate u --plugins-detection aggressive
```

## External Resources
- [Wordlists - Rock You](https://github.com/teamstealthsec/wordlists) : the archive contains 14,341,564 unique passwords
- [CSP Validator Tool](https://cspvalidator.org/#url=https://cspvalidator.org/)
- [Security Header Tool Check](https://securityheaders.com/)

## Todo
- [Check CrowdSec](https://github.com/crowdsecurity/crowdsec)


# Other tools
## dperf (Disk Performance)
### How to use
> wget https://github.com/minio/dperf/releases/latest/download/dperf-linux-amd64

and

> sudo ./dperf-linux-amd64 /mnt/disk_1
```
┌────────────┬───────────┐
│ TotalWRITE │ TotalREAD │
│ 691 MiB/s  │ 533 MiB/s │
└────────────┴───────────┘
```

> sudo ./dperf-linux-amd64 --help