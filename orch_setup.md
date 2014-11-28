start multiple instances


* master
* node01
* node02
* node03



on master:

mkdir /opt/bartlby/keys
cd /opt/bartlby/keys
leave the password empty
ssh-keygen -t rsa -C "BARTLBY MASTER KEY" -f bartlby_master.priv

transfer keys to nodes
ssh-copy-id -i bartlby_master.priv root@bartlby-node01.kite
ssh-copy-id -i bartlby_master.priv root@bartlby-node02.kite
ssh-copy-id -i bartlby_master.priv root@bartlby-node03.kite




go on master gui:
Sites->Manage->Master Settings
