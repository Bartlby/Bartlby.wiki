# INSTALLATION
This document tries to guide you through the installation process of bartlby.

If you have any question email: helmut@bartlby.org

## Requirements
a webserver which is able to serve php pages, i.e.: http://httpd.apache.org/

* php >= 5.0 (development box is running a php5 series)
* mysql-devel (mysql.h etc..)
* mysqlclient10-devel
* php-devel

## Getting Source Code

```shell
cd /usr/local/src
mkdir bartlby-X.Y.Z
cd bartlby-X.Y.Z
git clone --recursive https://github.com/Bartlby/Bartlby.git
cd Bartlby
```

this will fetch all sources required for the bartlby project:

* bartlby-core
  * Contains the Source files of the 'Core', this is the main monitoring daemon
* bartlby-ui
  * PHP Files for the bartlby frontend
* bartlby-agent
  * source of the bartlby-agent - this should be checked out on every server you want to monitor
* bartlby-php
  * the php-extensions to communicate with bartlby-core
* bartlby-extensions
  * sample extensions - that can be loaded into the core - you do not require that


## Compiling:
we expect the current dir to be 
`/usr/local/src/bartlby-X.Y.Z/Bartlby/`
### bartlby-core

```shell
cd bartlby-core
./autogen.sh
./configure --prefix=/opt/bartlby/ --enable-nrpe --enable-ssl --enable-snmp
sh preinstall-pak #this adds a user called bartlby
make
make install
sh postinstall-pak #creates a mysql db with default data/or upgrades a database - skip if you want and go to manual MYSQL init
```

##### Configure Options

* -–prefix
  * Installation path (default /usr/local/bartlby/)
* –-enable-nrpe
  * enables 'EXPERIMENTAL' NRPE (http://www.nagios.org) Check support
* –-enable-snmp
  * enables in-core SNMP check support (default: no)
* –-enable-ssl
  * enables OpenSSL support in various parts of bartlby (default: if found yes)
* –-with-mysql-user
  * Sets the default mysql username (default: root)
* –-with-mysql-password
  * Sets the default mysql password (default: xxxx)
* –-with-mysql-host
  * sets the default mysql host (default: localhost)
* –-with-mysql-db
  * The default DB (default: bartlby)
* –-with-plugin-dir
  * specifies where the plugins are located (Default: $prefix/bartlby-plugins/)
* –-with-mysql-inc=PATH
  * include path for MySQL headers
* –-with-mysql-lib=PATH
  * library path for MySQL libraries
* –-with-user
  * Bartlby User (default: bartlby)

#### DB Init
connect to your mysql server and add a database e.g.: `bartlby`

info: the `mysql.shema` is in the root source dir of `bartlby-core`
run the following:

`mysql -u USER --password=PW bartlby < mysql.shema`

### UI
You need to have your apache up&running (with php enabled)
```shell
cd bartlby-ui/
vi config.php
# Change the on variable to '''/usr/local/bartlby/etc/bartlby.cfg''' or whatever prefix you used! 
cp -pva * <YOUR DOCUMENT ROOT>/bartlby-ui/
```

### PHP
we expect the current dir to be 
`/usr/local/src/bartlby-X.Y.Z/Bartlby/`

```shell
cd bartlby-php
phpize
./configure
make
make install
```

You have to enable the `bartlby.so` extension in your php.ini:

```shell
extension_dir = "/usr/local/lib/php/extensions/no-debug-non-zts-20090626/"
extension=bartlby.so
```

the extension_dir is reported on `make install`

to test and verify that the php extension is build correctly run the following

```php
<?
echo confirm_bartlby_compiled("bartlby");
?>
```

this should return
```php
Congratulations! You have successfully modified ext/bartlby/config.m4. Module bartlby is now compiled into PHP.
```

### Plugins

```shell
cd bartlby-plugins/
./configure
make all
cp -pva * /usr/local/bartlby/bartlby-plugins/
```

### Agent
#### Linux

```shell
cd bartlby-agent/
./configure --enable-ssl=yes
make
sh preinstall-pak #adds a user
make install
sh postinstall-pak #installs either inetd/xinetd/openbsd-inted service
```
##### AgentV2
this is the right agent if you require to  use SSL  
after installation is completed, go to your “inted.conf” and change the line with the path to “bartlby_agent” to   
“bartlby_agent_v2” after that edit your agent config (bartlby.cfg) and add the “agent_use_ssl” variable to “1”  

#### Windows
you should use NRPE clients, like NRPE_NT: http://sourceforge.net/projects/nrpent/

#### Mac OSx
configure / make / make install (like in the linux description)  
DO NOT RUN THE POSTINSTALL  
go to the user management (search for “User” in spotlight) add a user called “bartlby”  

startup a shell:

```shell
sudo echo -e "bartlbya\t9030/tcp" >> /etc/services
cd /your/source/directory/bartlby-agent
sudo launchctl load bartlby_agent.plist
```

#### Passive Agent Setup
on the client host:  
```shell
mkdir /usr/local/bartlby-agent/
mkdir /usr/local/bartlby-agent/plugins/
```
copy the plugins from the root host to the “plugins” directory. copy the binary bartlby_cmd (from bartlby-agent) to the agent directory  
copy following script: ([run.sh](run.sh)) to /usr/local/bartlby-agent/  

Add the following cronjob
`*/1 * * * * /usr/local/bartlby-agent/run.sh`

# Starting it Up
## Core
```shell
cd /opt/bartlby/
etc/bartlby.startup start
tail -f var/log/bartlby*
```

You can link the bartlby.startup script in your normal RC directorys for automatic startup/shutdown  
e.g.: on a debian system:  

```shell
cd /usr/local/bartlby/
cp etc/bartlby.startup /etc/init.d/bartlby
update-rc.d bartlby defaults
```

## UI
Should be up and running if your apache runs

## Agent
Should be already running with your inted/xinetd


## Configuration

Basicly the Syntax of the Config file is as follow  

```shell
KEY=VALE  
KEY1=VALUE1  
```

Refer to a detailed list and description of all current options [bartlby.cfg](bartlby.cfg)