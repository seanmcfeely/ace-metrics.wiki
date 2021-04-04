# CbInterface

`cbinterface` is a command line tool and library for interfacing with Carbon Black environments.

This Wiki documents functionality and includes a How-To Guide for common use cases and problems.

Please read the [README](https://github.com/ace-ecosystem/cbinterface2/blob/master/README.md) before proceeding in this wiki.

## Why did I create this tool? XXX
 
 ========================
If 99% of "alerts" generated are some form of false positive, we must disposition those alerts as fast as humanly possible.
Intel, Detection, and Response depends upon agility, speed, context, attack coverage.
Speed.
Attack Coverage.
In IDR, It's always the case that an event timeline reveals areas for improvement.
 ==============================


## Who is this tool for?

IDR teams using Carbon Black, analysts who are command line first, developers tasked with enabling IDR Analysts.

## CLI Navigation

The tool has a lot of nested options, so `-h` is your friend and tabbed **auto-completion** works. There are also command aliases.

**NOTE**: If you only have PSC configured, you will only see PSC specific functionality; if you only have Response configured, you will only see Response specific functionality. This means you will not see the following base level commands unless you have both a Response *and* PSC environment configured.

The base level command entry point:

```
$ cbinterface -h
usage: cbinterface [-h] [-d] [-e {response:ashland,psc:ashland}]
                          [-sde {response:ashland,psc:ashland}]
                          [-tz TIME_ZONE]
                          [--set-default-timezone SET_DEFAULT_TIMEZONE]
                          {query,pq,q,investigate,proc,i,live-response,lr,session,enumerate,e,sensor-query,sq,response_watchlist,rwl,device,d,ubs,intel}
                          ...

Interface to Carbon Black for IDR teams.

positional arguments:
  {query,pq,q,investigate,proc,i,live-response,lr,session,enumerate,e,sensor-query,sq,response_watchlist,rwl,device,d,ubs,intel}
    query (pq, q)       Execute a process search query. 'query -h' for more
    investigate (proc, i)
                        Investigate process events and metadata.
    live-response (lr)  Perform live response actions on a device/sensor.
    session             Interact with Cb live response server sessions.
    enumerate (e)       Data enumerations for answering common questions.
    sensor-query (sq)   Execute a sensor query (Response). Valid search
                        fields: 'ip', 'hostname', and 'groupid'
    response_watchlist (rwl)
                        Work with response watchlists.
    device (d)          Execute a device query (PSC).
    ubs                 Interface with the Universal Binary Store (UBS) to
                        download files and/or get information.
    intel               Intel Feeds, Watchlists, Reports, & IOCs

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Turn on debug logging.
  -e {response:ashland,psc:ashland}, --environment {response:ashland,psc:ashland}
                        specify an environment to work with.
                        Default=psc:ashland
  -sde {response:ashland,psc:ashland}, --set-default-environment {response:ashland,psc:ashland}
                        configure your default Cb environment
  -tz TIME_ZONE, --time-zone TIME_ZONE
                        specify the timezone to override defaults. ex.
                        "US/Eastern" or "Europe/Rome"
  --set-default-timezone SET_DEFAULT_TIMEZONE
                        configure your default timezone. ex. "US/Eastern" or
                        "Europe/Rome"
```
