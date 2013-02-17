agent
core 
VIA DEB


PHP - 
apt-get install php5-dev
clone php
cd php
phpize
./configure && make && make install


vi /etc/php5/apache2/php.ini 
extension=bartlby.so
/etc/init.d/apache2 restart


cd /var/www/
clone UI
chmod -R a+rw bartlby-ui
surf to localhost/bartlby-ui/
DONE
