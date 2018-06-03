1. Clone the insobot repository somewhere.
2. Follow the [building instructions](https://github.com/baines/insobot/wiki/Building)    
    _tl;dr: run `make`_
3. Follow the [running instructions](https://github.com/baines/insobot/wiki/Running)    
    _tl;dr: copy `insobot.sh.example` to `insobot.sh` and edit the hostname/port/channel etc_
4. Connect to the server, join the channel and use !m to see the modules enabled for that channel. (some are global, and won't be listed in !m)
5. Use !mon or !moff to enable/disable modules as you see fit (requires [whitelist](https://github.com/baines/insobot/wiki/File_Formats#mod_whitelist-whitelistdata))
6. Done!

You probably won't want all the modules though, like hmnrss or hmninfo, so have a look at the `MODULES` var [documentation here](https://github.com/baines/insobot/wiki/Building#choosing-modules)

**See [this page](Twitch-setup) for a more complete set-up guide for twitch.tv's chat**

