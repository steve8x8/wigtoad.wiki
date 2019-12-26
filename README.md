# WigToad 0.1.0 by Steve Sixty-Four, based on work by Thomas Stromberg and The GeoToad Project (c) 2002 - 2019 #

## Table of Contents: ##
  * [About WigToad](#about-wigtoad)
  * [System Requirements](#system-requirements)
  * [Getting Started](#getting-started)
  * [Command-Line Syntax](#command-line-syntax)
  * [Command-Line Examples](#command-line-examples)

GeoToad lacks support to download Wherigo cartridges. WigToad will download Wherigos.
(Nowadays, both c:geo and WhereYouGo can do that dirty work, too.)


## About WigToad ##
WigToad is an open-source download tool to download WherIGo cartridges from
the wherigo.com website.


## System Requirements ##
  * Windows (untested)
    * Windows 98 or Higher
  * Mac OS (untested)
    * Mac OS X 10.4 or Higher
  * Other Operating Systems
    * You may need to install Ruby before running WigToad.
      * RedHat/Fedora Linux: built-in
      * Debian/Ubuntu Linux: **`apt-get install ruby libruby`**, then **`dpkg -i wigtoad_*.deb`**
      * FreeBSD: **`pkg_add -r ruby`**


## Getting Started ##
...


## Command-Line Syntax ##
Unlike GeoToad, WigToad doesn't come with a friendly text user interface.
It's purely command-line instead.

If you run `wigtoad -h`, you will get a screen
with a list of of options such as the following:

```
syntax: wigtoad [options]

 -u <username>          Geocaching.com username, required for coordinates
 -p <password>          Geocaching.com password, required for coordinates
...
 -P                     HTTP proxy server, http://username:pass@host:port/
 -C                     selectively clear local browser cache
```


## Command-Line Examples ##
... none yet
