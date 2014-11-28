start multiple instances


* master
* node01
* node02
* node03


on each node enable notification upstreaming - so the master is the one who manages notifications (and the nodes do not require to have users)
/opt/bartlby/etc/bartlby.cfg

upstream_has_local_users=false
upstream_enabled=true
upstream_host=bartlby-master.kite
upstream_port=9031
upstream_my_node_id=0
portier_password=123

on master:

mkdir /opt/bartlby/keys
cd /opt/bartlby/keys
leave the password empty
ssh-keygen -t rsa -C "BARTLBY MASTER KEY" -f bartlby_master.priv

mkdir /opt/bartlby/nodes/
mkdir /var/www/bartlby-ui/nodes/

mysql -u root --password=docker 
grant all on bartlby.* to 'orch'@'%' identified by 'orch';


edit /opt/bartlby/etc/bartlby.cfg 
add: portier_password=123
adopt allowed_ips= add the node01,node02 ips

transfer keys to nodes
ssh-copy-id -i bartlby_master.priv root@bartlby-node01.kite
ssh-copy-id -i bartlby_master.priv root@bartlby-node02.kite
ssh-copy-id -i bartlby_master.priv root@bartlby-node03.kite




go on master gui:
Sites->Manage->Master Settings
local-ui-path: /var/www/bartlby-ui/
local-core-path: /opt/bartlby/
local-cor-rep-path: /opt/bartlby/nodes/
local-ui-rep-path: /var/www/bartlby-ui/nodes/


orch external name:
bartlby-master.kite

orch db user: orch
orch db pw: orch
orch db db: bartlby
orch external port: 9031
orch master pw: 123



for each node
add nodes:
Sites->Manage->Nodes->Add Node

Alias: bartlby-node01
core path: /opt/bartlby/
ui path: /var/www/bartlby-ui
keyfile: /opt/bartlby/keys/bartlby_master.priv (as seen from master)
ssh-ip: bartlby-node01.kite
ssh-user: root
type: Orchestra Node
Reload DB before Transfer: On


PULL FOLDERS:
/var/www/bartlby-ui/rights/:%UINODEPATH%/rights/
/var/www/bartlby-ui/store/:%UINODEPATH%/store/
/var/www/bartlby-ui/rrd/:%UINODEPATH%/rrd/
/opt/bartlby/var/log/:%CORENODEPATH%/log/


PUSH FOLDERS:
%UINODEPATH%/rights/:/var/www/bartlby-ui/rights/

SAVE


activate node (checkbox)


