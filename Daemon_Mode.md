# rTorrent Daemon Mode Explained

:smiling_imp: | Version 0.9.7+ has a built-in daemon mode disabling the user interface, so you can only control it via XMLRPC. See [issue #446](https://github.com/rakshasa/rtorrent/pull/446) for the changes.
:--- | :---

To use it, set the [following option](https://github.com/rakshasa/rtorrent/pull/446#issuecomment-410493583) in your rtorrent.rc:

```
system.daemon.set = true
```

:bangbang: **TODO: This needs to get explained in more detail.**