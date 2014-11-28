
# Setup Bartlby  in an Orchestra Mode

## start multiple instances
in this example we have 4 machines 
* master ( this is the Master node - wich serves the UI and API)
* node01 
* node02
* node03

the nodes themself are dumb - the just need to gain access to the portier (port9031) and mysql from ne master node - they retrieve there config from there - and submit/report back the status to the master.
in addition the master handles the notifications - so the nodes do not have localusers - the whole user/trigger/notification management is handled via "upstream_notifications"

## on Each node do the following pre steps

### Enable Notification Upstreaming
/opt/bartlby/etc/bartlby.cfg  

    upstream_has_local_users=false
    upstream_enabled=true
    upstream_host=bartlby-master.kite
    upstream_port=9031
    upstream_my_node_id=0
    portier_password=123

> You should adopt the password 123 to a more secure one

### On the Master Node
**Generate a SSH access Key - wich allows the master to access each node by ssh**  

    mkdir /opt/bartlby/keys
    cd /opt/bartlby/keys
    #leave the password empty
     ssh-keygen -t rsa -C "BARTLBY MASTER KEY" -f bartlby_master.priv  
  

**Create some intermediate folders**  

    mkdir /opt/bartlby/nodes/
    mkdir /var/www/bartlby-ui/nodes/
  

**Create a mysql user wich the nodes can use**
  
> NOTE: choose a more secure PW

    mysql -u root --password=docker 
    grant all on bartlby.* to 'orch'@'%' identified by 'orch';

**Set a Portier Password**
  

> this has to match the one you'v choosen for the nodes  

/opt/bartlby/etc/bartlby.cfg 
  

    portier_password=123
    allowed_ips=ip-of-node1,ip-of-node-2

**transfer keys to nodes**
  

    ssh-copy-id -i bartlby_master.priv root@bartlby-node01.kite
    ssh-copy-id -i bartlby_master.priv root@bartlby-node02.kite
    ssh-copy-id -i bartlby_master.priv root@bartlby-node03.kite
  

> You may lockdown the key to specific ip address - by manually editing the authorized_key file  


# On the MASTER GUI:
**Sites->Manage->Master Settings**

    local-ui-path: /var/www/bartlby-ui/
    local-core-path: /opt/bartlby/
    local-core-replication-path: /opt/bartlby/nodes/
    local-ui-replication-path: /var/www/bartlby-ui/nodes/
    orch external name: bartlby-master.kite
    orch db user: orch
    orch db pw: orch
    orch db db: bartlby
    orch external port: 9031
    orch master pw: 123
  


## for each node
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
    /var/www/bartlby-ui/rrd/:/var/www/bartlby-ui/rrd/

**SAVE**


activate node (checkbox)

