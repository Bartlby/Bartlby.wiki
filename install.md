# Important notes

This document tries to guide you through the installation process
of bartlby.

If you have any question email:
[helmut@bartlby.org](mailto:helmut@NOSPAMjanuschka.com "helmut@NOSPAMjanuschka.com")

# Requirements

-   a webserver which is able to serve php pages, i.e.:
    [http://httpd.apache.org/](http://httpd.apache.org/ "http://httpd.apache.org/")
-   php \>= 5.0 (development box is running a php5 series)
-   mysql-devel (mysql.h etc..)
-   mysqlclient10-devel
-   php-devel

# Getting Source Code

## Tar.gz

You should get the current release or SVN tarball at

[http://www.bartlby.org/cvs/get.php](http://www.bartlby.org/cvs/get.php "http://www.bartlby.org/cvs/get.php")
(SVN nightly build)

[http://sourceforge.net/project/showfiles.php?group\_id=146886](http://sourceforge.net/project/showfiles.php?group_id=146886 "http://sourceforge.net/project/showfiles.php?group_id=146886")
(Latest Release)

You should usually download it to `'/usr/local/src/`' and then
unpack it

    cd /usr/local/src/
    wget ''URL''
    tar xjvf bartlby-X.Y.Z.tar.gz

## GIT

    cd /usr/local/src
    mkdir bartlby-X.Y.Z
    cd bartlby-X.Y.Z
    
    
    git clone https://github.com/hjanuschka/Bartlby.git
    cd Bartlby
    git submodule init
    git submodule update # wich fetches all modules
    

# Installation

We expect your $PWD is `'/usr/local/src/bartlby-X.Y.Z/Bartlby`'
from now :)

you should have there the following direcotrys

-   bartlby-core
    -   Contains the Source files of the `'Core`'


-   bartlby-ui
    -   Web interface Files

-   bartlby-php
    -   Php extension src

-   bartlby-plugins
    -   Some default out of the box plugins, in source

-   bartlby-chrome
    -   an chrome status viewer extension

-   bartlby-extensions
    -   a few sample .SO extensions for bartlby


in the follwing steps your are guided through the installation of
bartlby

**disable SELinux (/etc/selinux/config), if you are using it**![;-)](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/lib/images/smileys/icon_wink.gif)

### Mysql Database initialization





FOR MANUAL INSTALLATION (not recommended, not needed any longer,
just use “sh postinstall-pak” after “make” on bartlby-core)
    cd bartlby-core
    mysql -u root --password=YOURPASS
    mysql> create database bartlby;
    mysql> grant all on bartlby.* to 'bartlby'@'localhost' identified by 'SOMEPASS';
    mysql>exit
    mysql -u root --password=YOURPASS bartlby < mysql.shema

### Core

    cd bartlby-core
    ./configure --prefix=/usr/local/bartlby/ --with-mysql-user=root --with-mysql-password=xxx --with-mysql-db=bartlby --with-plugin-dir=/usr/local/bartlby/plugins/ --enable-nrpe --enable-snmp --enable-ssl --with-user=bartlby
    make
    sh preinstall-pak #adds a user to the system
    make install
    cd /usr/local/src/bartlby-X.Y.Z/bartlby-core
    sh postinstall-pak #creates a mysql db with default data/or upgrades a database - skip if you want and go to manual MYSQL init

Make sure the user givven with *–with-user* does exist before
running *make install*.

#### Configure Options

-   –prefix
    -   Installation path (default /usr/local/bartlby/)

-   –enable-nrpe
    -   enables `'EXPERIMENTAL`' NRPE
        ([http://www.nagios.org](http://www.nagios.org "http://www.nagios.org"))
        Check support

-   –enable-snmp
    -   enables in-core SNMP check support (default: no)

-   –enable-ssl
    -   enables OpenSSL support in various parts of bartlby (default:
        if found yes)

-   –with-mysql-user
    -   Sets the default mysql username (default: root)

-   –with-mysql-password
    -   Sets the default mysql password (default: xxxx)

-   –with-mysql-host
    -   sets the default mysql host (default: localhost)

-   –with-mysql-db
    -   The default DB (default: bartlby)

-   –with-plugin-dir
    -   specifies where the plugins are located (Default:
        $prefix/bartlby-plugins/)

-   –with-mysql-inc=PATH
    -   include path for MySQL headers

-   –with-mysql-lib=PATH
    -   library path for MySQL libraries

-   –with-user
    -   Bartlby User (default: bartlby)


### UI

You need to have your apache up&running (with php enabled)

    cd bartlby-ui/
    vi config.php
    # Change the on variable to '''/usr/local/bartlby/etc/bartlby.cfg''' or whatever prefix you used! 
    cp -pva * <YOUR DOCUMENT ROOT>/bartlby-ui/

### PHP

    cd bartlby-php
    phpize
    ./configure
    make
    make install

to Test the php module run the following





with php-5.3 there is a big change and “DL()” is not allowed by
default anymore
you have to load the bartlby-extension via php.ini by setting
following variables:

    extension_dir = "/usr/local/lib/php/extensions/no-debug-non-zts-20090626/"
    extension=bartlby.so

note2: wherease extension\_dir is reported after “make
install”

    php
    <?
    echo confirm_bartlby_compiled("bartlby");
    ?>

Should return:

    Congratulations! You have successfully modified ext/bartlby/config.m4. Module bartlby is now compiled into PHP.

### Plugins

    cd bartlby-plugins/
    ./configure
    make all
    cp -pva * /usr/local/bartlby/bartlby-plugins/

# Starting it UP

## Core

    cd /usr/local/bartlby/
    
    ./etc/bartlby.startup start
    
    tail -20 var/log/bartlby.YYYY.MM.DD
    
    ./etc/bartlby.startup status

You can link the bartlby.startup script in your normal RC
directorys for automatic startup/shutdown

e.g.: **on a debian system**:

    cd /usr/local/bartlby/
    cp etc/bartlby.startup /etc/init.d/bartlby
    update-rc.d bartlby defaults

## UI

This should already be started, when your apache is startet ;)

## Agent

The agent should start with inet/xinetd (maybe you have to restart
it on a fresh install)

# Agent Setup

## Linux

    cd ../bartlby-agent/
    ./configure --enable-ssl=yes
    make
    sh preinstall-pak #adds a user
    make install
    sh postinstall-pak #installs either inetd/xinetd/openbsd-inted service

if you require SSL you should go with agentV2

### Agent V2

after installation is completed, go to your “inted.conf” and
change the line with the path to “bartlby\_agent” to
“bartlby\_agent\_v2” after that edit your agent config
(bartlby.cfg) and add the “agent\_use\_ssl” variable to
“1”

## Win32

-   you should use NRPE clients, like NRPE\_NT:
    [http://sourceforge.net/projects/nrpent/](http://sourceforge.net/projects/nrpent/ "http://sourceforge.net/projects/nrpent/")

## Mac OSx

configure / make / make install (like in the linux description)

DO NOT RUN THE POSTINSTALL

go to the user management (search for “User” in spotlight) add
a user called “bartlby”

startup a shell:

    sudo echo -e "bartlbya\t9030/tcp" >> /etc/services

after that do the following to enable bartlby-agent via apple's
“launchd”

    cd /your/source/directory/
    sudo launchctl load bartlby_agent.plist

# Passive Agent Setup

on the client host:

    mkdir /usr/local/bartlby-agent/
    mkdir /usr/local/bartlby-agent/plugins/

copy the plugins from the root host to the “plugins” directory.
copy the binary **bartlby\_cmd** (from bartlby-core) to the agent
directory

copy following script:
([run.sh](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=run.sh "run.sh"))
to **/usr/local/bartlby-agent/**



you may have to modify **SERVER\_ID** and **BARTLBY\_HOST** in the
run.sh




to find out the server id look at the web interface
(server\_detail.php)
add following line to your crontab

    */1 * * * * /usr/local/bartlby-agent/run.sh

# Configuration

Basicly the Syntax of the Config file is as follow

    KEY=VALE
    KEY1=VALUE1

Refer to a detailed list and description of all current options

[bartlby.cfg](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=bartlby.cfg "bartlby.cfg")

# First Steps

-   The really first step after installing and starting up all the
    stuff is to verify your installation by surfing to

[http://YOURHOST/bartlby-ui](http://YOURHOST/bartlby-ui "http://YOURHOST/bartlby-ui")

HINT: default username: **admin**, password: **password**



