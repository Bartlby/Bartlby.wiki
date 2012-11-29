# Intro

Bartlby was build with **large** server and service infrastructure
in mind even of that there are some limitations we can't workaround
(CPU, Memory and some OS limitations)





you should not use any network based filesystem for logfiles
performance handlers
the note above may not be important if your using any fibre-channel
stuff

# Preferred Hardware

you can use the development box as a reference:

-   HP netserver LH 3000
    -   CPU Dual 733Mhz
    -   512 MB RAM






the debug and test set:
Hosts:12 Services:1551

Avg Round Time:44338.33 ms
normaly you should'nt have a problem, when using some kinda modern
hardware (dual xeon, opteron) btw: a server should'nt have less
than 512 MB ram ;), if in production

# Common Pitfalls

There are some pitfalls you will **definitly** touch when you scale
up to a BIG setup

## Service interval

You definitly will come in the situation that your configured
service interval will not take place this happens when the round
time takes really long

you should take a look at
[max\_concurent\_checks](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=max_concurent_checks "max_concurent_checks"),[sched\_round\_pause](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=sched_round_pause "sched_round_pause")
and
[max\_load](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=max_load "max_load")

the
[sched\_round\_pause](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=sched_round_pause "sched_round_pause")
should be **1**

remember that there are some “fork limit” when turning
[max\_concurent\_checks](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=max_concurent_checks "max_concurent_checks")
to a high value

we mostly use a max\_concurrent = 3 and a max\_load up to 50

## Shared Memory Size

as a default debian 3.1 (as running on development box) ships with
a 32MB fixed maximum Shared memory size this will be probably your
first problem you ll touch

fixing that is really easy:

    echo YOURSIZE > /proc/sys/kernel/shmmax

### calculate size

you can calculate the aprox. shm size





s = (X \* S) + (Y \* W) + (Z \* D) + H + (E \* MAX\_EVENT\_QUEUE)
-   X Number of services
-   S size of 1 service ( \~17020 Bytes )
-   Y number of workers
-   W size of 1 worker ( \~12824 Bytes)
-   Z number of downtimes
-   D size of 1 downtime ( \~2068 Bytes )
-   H size of shm header ( \~100 bytes )
-   E Event size ( \~ 1032 bytes )





since version 1.1.2b bartlby announces the formula values at
startup
## Config Cache





config caching is only available in versions prior to 1.2.1b
to minimize the disk I/O the config variable read-out's are cached
in a cheap way as of this the MAXIMUM of available elements in
cache is set in the **bartlby.h**
\#define MAX\_CCACHE 1024

so sometimes its usefull in a BIG SETUP to tune up this value

## Event Queue

as the event queue is pretty small by default (128) you may get in
trouble and in worst case you loose some events in any third party
application listening to the event stream

to work around this you have to modify the
*/your/source/dir/bartlby-core/include/bartlby.h* and tune the
**EVENT\_QUEUE\_MAX** value

## Network traffic

i dont have to say that all your monitoring traffic should use some
internal-only network interface

many services/servers may produce A LOT of tcp/ip traffic (but in a
time of fibre-channel and GigaBit dumping prices, this should not
really be a problem)

## User Interface

The user interface may get a trouble-child when using many
services

-   Service Dropdowns
    -   The service dropdowns will get big, as of this some browsers
        may have problems to solve this look at the
        [ajaxed](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=ajaxed "ajaxed")
        and
        [disable\_dropdown\_search](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=disable_dropdown_search "disable_dropdown_search")

-   Reports
    -   Reports may consum a lot of CPU
    -   reporting may take a lot of time


## Performance Handlers

as the performance handlers are fired on the central monitor host
this has several disadvantages

-   many many performance handlers will be fired
-   the load may get HIGH
-   RRD files getting big
-   RRD file may consum a lot of space

you can either disable performance handlers
[perfhandler\_enabled](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=perfhandler_enabled "perfhandler_enabled")
or you will have to oversize your HW setup to fix the list above

its also one big point in the roadmap to support decentralized
performance handlers

## Logfiles

as the logfile may get big, you have to handle the common file
problems (2GB on old systems)



bartlby rotates the logfile himself


