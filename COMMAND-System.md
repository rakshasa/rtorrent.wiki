# The `system.*` Command Group

WIP: see list here [
Comprehensive list of rTorrent 0.9 commands](https://github.com/rakshasa/rtorrent/wiki/rTorrent-0.9-Comprehensive-Command-list-(WIP)#system)

## system.env=NAME (since 0.9.7)

Query the value of an environment variable, returns an empty string if `NAME` is not defined. Example:

```ini
session.path.set=(cat,(system.env,RTORRENT_HOME),"/.session")
```