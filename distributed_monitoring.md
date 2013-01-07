Output Path 
# distributed monitoring

distributed monitoring called DM from now on.



have a quick look at the graphic below to see what DM is meant to be:

{{:distr_mon.png?300x200|:distr_mon.png}}

the goal or the main purpose for doing such a setup is to manage a lot of server rooms (locations)

for example you, your company, has 3 locations (vienna, linz, new york) and you have three teams in your operative department
each one managing one location of your company's IT infrastructure


so you set up 3 standalone bartlby instances one for each team and location
this is a really good way, but there is another operative sub-team wich is responsible for ALL your locations


then you configure your 3 locations with "distributive" core extension
and set up another "the central" instance on whatever host you want and add all the configuration from the other locations
expect that on "the central" all services are registered as PASSIVE services

the 3 locations will submit the check results (if state is changed) to "the central"
wich is somewhat like a  "company-wide-status-display" :)
even if you have turned on , notifications, on the 3 locations, "the central" can also act as a notificator

sure, you don't have even to enable notifications on all the 3 locations, e.g.: you don't have 3 teams but 3 locations ;)
then: organization is the key to success, so managing notifications, status, reports, logging, on one central host.





## Configuration


*  Get the extension Loaded into the core

the extension is called "distributiv" it included in the source release under "bartlby-extensions" or as a pre-build binary .deb file

after you have the .SO file put it in /usr/local/bartlby/lib/

add to your core config ([bartlby.cfg]({{ site.url }}/{{ page.lang }}/bartlby.cfg.html))

	
	extension_count=1
	extension[1]=/usr/local/bartlby/lib/distributive.so
	
	distributive_command=/usr/local/bartlby/bin/send_to_central
	
	


restart the core and see in the logfile to verify the extension is loaded


*  You need a little helper script lets call it "send_to_central"


the script is called with following parameters

/usr/local/bartlby/bin/send_to_central  `<SERVER_ID>` `<SERVICE_ID>` `<SERVER_NAME>` `<SERVICE_NAME>` `<CURRENT_STATE>` `<SERVICE_OUTPUT>`

expecting you are having the bartlby_portier setted up on "the central"

	
	#!/bin/sh
	
	#path to the passive sending binary
	PASSV_CMD=/usr/local/bartlby-agent/bartlby_cmd
	BARTLBY_CENTRAL=central.bartlby.org
	BARTLBY_CENTRAL_PORT=9031
	
	$PASSV_CMD -i $BARTLBY_CENTRAL -p $BARTLBY_CENTRAL_PORT -s $2 -a set_passive -m "$6" -e $5
	
	



now you just have to verify that ALL services wich get mirrord from remote are configured as PASSIVE services, because all other transfered data will be dropped if associated service is not a passive one



`<note>`
if you are using the portier its definitly important that the ID's match and are company wide uniq
best you are doing this with a predefined auto_increment value on every stand alone DB
or you do somewhat like a sync script to sync the slaves with the central's DB


** since 1.2 series you can use the php function bartlby_set_service_id for changing the auto_incremented id **
`</note>`
