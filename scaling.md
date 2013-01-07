Output Path 
Notice: /tmp/Liquibase-DokuWiki-to-Markdown-Converter/input/scaling.txt (line 15): Possible nested indent, which isn't handled
Notice: /tmp/Liquibase-DokuWiki-to-Markdown-Converter/input/scaling.txt (line 16): Possible nested indent, which isn't handled
Notice: /tmp/Liquibase-DokuWiki-to-Markdown-Converter/input/scaling.txt (line 102): Possible nested indent, which isn't handled
Notice: /tmp/Liquibase-DokuWiki-to-Markdown-Converter/input/scaling.txt (line 104): Possible nested indent, which isn't handled
Notice: /tmp/Liquibase-DokuWiki-to-Markdown-Converter/input/scaling.txt (line 105): Possible nested indent, which isn't handled
# Intro

Bartlby was build with **large** server and service infrastructure in mind
even of that there are some limitations we can't workaround (CPU, Memory and some OS limitations)

`<note warning>`
you should not use any network based filesystem for logfiles performance handlers
`</note>`

the note above may not be important if your using any fibre-channel stuff

# Preferred Hardware

you can use the development box as a reference:

*  HP netserver LH 3000
    * CPU Dual 733Mhz
    * 512 MB RAM

`<note tip>`
 the debug and test set:

Hosts:12  	Services:1551

Avg Round Time:44338.33 ms
`</note>`

normaly you should'nt have a problem, when using some kinda modern hardware (dual xeon, opteron)
btw: a server should'nt have less than 512 MB ram ;), if in production


# Common Pitfalls

There are some pitfalls you will **definitly** touch when you scale up to a BIG setup 

## Service interval

You definitly will come in the situation that your configured service interval will not take place
this happens when the round time takes really long

you should take a look at [max_concurent_checks]({{ site.url }}/{{ page.lang }}/max_concurent_checks.html),[sched_round_pause]({{ site.url }}/{{ page.lang }}/sched_round_pause.html) and [max_load]({{ site.url }}/{{ page.lang }}/max_load.html)

the [sched_round_pause]({{ site.url }}/{{ page.lang }}/sched_round_pause.html) should be **1**

remember that there are some "fork limit" when turning [max_concurent_checks]({{ site.url }}/{{ page.lang }}/max_concurent_checks.html) to a high value

we mostly use a max_concurrent = 3 and a max_load up to 50

## Shared Memory Size

as a default debian 3.1 (as running on development box) ships with a 32MB fixed maximum Shared memory size
this will be probably your first problem you ll touch

fixing that is really easy:

	
	echo YOURSIZE > /proc/sys/kernel/shmmax

### calculate size

you can calculate the aprox. shm size

`<note>`
s = (X * S) + (Y * W) + (Z * D) + H + (E * MAX_EVENT_QUEUE)
`</note>`

*  X  Number of services

*  S size of 1 service ( ~17020 Bytes ) 

*  Y number of workers

*  W size of 1 worker ( ~12824 Bytes)

*  Z number of downtimes

*  D size of 1 downtime ( ~2068 Bytes  )

*  H size of shm header ( ~100 bytes )

*  E Event size ( ~ 1032 bytes )

`<note>`
since version 1.1.2b bartlby announces the formula values at startup
`</note>`
## Config Cache

`<note tip>`
config caching is only available in versions prior to 1.2.1b
`</note>`
to minimize the disk I/O the config variable read-out's are cached in a cheap way
as of this the MAXIMUM of available elements in cache is set in the **bartlby.h**

#define MAX_CCACHE 1024

so sometimes its usefull in a BIG SETUP to tune up this value




## Event Queue

as the event queue is pretty small by default (128) you may 
get in trouble and in worst case you loose some events in any third party application listening to the event stream

to work around this you have to modify the */your/source/dir/bartlby-core/include/bartlby.h*
and tune the **EVENT_QUEUE_MAX** value

## Network traffic

i dont have to say that all your monitoring traffic should use some internal-only network interface

many services/servers may produce A LOT of tcp/ip traffic (but in a time of fibre-channel and GigaBit dumping prices, this should not really be a problem)



## User Interface

The user interface may get a trouble-child when using many services

*  Service Dropdowns
    * The service dropdowns will get big, as of this some browsers may have problems to solve this look at the [ajaxed]({{ site.url }}/{{ page.lang }}/ajaxed.html) and [disable_dropdown_search]({{ site.url }}/{{ page.lang }}/disable_dropdown_search.html)

*  Reports
    * Reports may consum a lot of CPU
    * reporting may take a lot of time



## Performance Handlers

as the performance handlers are fired on the central monitor host
this has several disadvantages

*  many many performance handlers will be fired

*  the load may get HIGH

*  RRD files getting big

*  RRD file may consum a lot of space

you can either disable performance handlers [perfhandler_enabled]({{ site.url }}/{{ page.lang }}/perfhandler_enabled.html)
or you will have to oversize your HW setup to fix the list above

its also one big point in the roadmap to support decentralized performance handlers 

## Logfiles

as the logfile may get big, you have to handle the common file problems (2GB on old systems)
`<note>`
bartlby rotates the logfile himself
`</note>`
