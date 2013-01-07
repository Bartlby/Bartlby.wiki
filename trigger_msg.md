Output Path 
# synopsis

a Template for the notification text

you can use the following macros:


* $READABLE_STATE

* $PROGNAME 

* $VERSION 

* $SERVER

* $SERVICE

* $MESSAGE

	
	trigger_msg=msg long long long string


# Preferred Values


	
	trigger_msg=State Change ($READABLE_STATE)\\\\n*********** $PROGNAME $VERSION ********************\\\\n[  Server: $SERVER, Service: $SERVICE, State: $READABLE_STATE]\\\\n$MESSAGE


# enables config options


