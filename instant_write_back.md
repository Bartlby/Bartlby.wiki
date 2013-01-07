Output Path 
# synopsis

specifies if bartlby should immediatly write back the service output and status to the dataloader (default: mysql) or not

this can be a massive performance bottle neck on BIG setups, so if you don't want to have a instantly up-to-date database 
specify false here, the data will get synced on shutdowns and reloads

	
	instant_write_back=BOOL


# Preferred Values


	
	true


# enables config options


