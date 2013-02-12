make DB Dump
mysqldump bartlbydev > /var/www/htdocs/bartlby.januschka.com/mydb.sql
bzip2 /var/www/htdocs/bartlby.januschka.com/mydb.sql

upload the dump:
http://susestudio.com/appliance/edit/825101#/configuration
URL: www.bartlby.org//mydb.sql.bz2

call make_susestuio.sh
target url: www.bartlby.org/bartlby.tar.bz2 


http://susestudio.com/appliance/edit/825101#/files
delete existing bartlby.tar.bz2
add file via url: www.bartlby.org/bartlby.tar.bz2 

select file and move/rename - > /usr/local/src/


BUILD APPLIANCE

START UP APPLIANCE
http://susestudio.com/a/wErfnN/bartlby-in-a-box
enable networking and SSH to it :)


DELETE OLD FILES
rm -vfr /opt/bartlby-agent
rm -vfr /opt/bartlby


go to src dir:
cd /usr/local/src

IF YOU WANT TO USE DEVEL branch
do a 
git checkout development/stage

bartlby-core:
./autogen.sh
./configure --enable-nrpe --enable-ssh  --enable-ssl --prefix=/opt/bartlby/ 
make
make install
vi /opt/bartlby/etc/bartlby.cfg
#EDIT mysql
# host localhost
# user bartlby
# pass bartlby
# db bartlby



bartlby-php:
phpize
./configure
make
make install

bartlby-agent:
./autogen.sh
./configure --prefix=/opt/bartlby-agent/ --enable-ssl
make
make install

bartlby-plugins
./configure --prefix=/opt/bartlby-agent/plugins
make
make install

bartlby-ui:
rm -vf setup.php
cp -pva * /srv/www/htdocs/bartlby-ui/



### MAKE FILES available for new applilances

make tar of installed files

tar cjvf /root/bartlby-core.tar /opt/bartlby/
tar cjvf /root/bartlby-agent.tar /opt/bartlby-agent/
tar cjvf /root/bartlby-ui.tar /srv/www/htdocs/bartlby-ui/


download following files
* /root/bartlby-ui.tar
* /root/bartlby-core.tar
* /root/bartlby-agent.tar
* /usr/lib64/php5/extensions/bartlby.so






 

