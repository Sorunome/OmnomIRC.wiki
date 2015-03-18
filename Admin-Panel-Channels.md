[&lt;&lt; Back to Admin Panel](https://github.com/Sorunome/OmnomIRC2/wiki/Admin-Panel)

This is where you configure which channels exist and to which network they belong.

![Admin Panel Channels](https://img.ourl.ca/channels_index_page.png)

You can add a new channel with the button, it will be added by default to all your networks. As long as you edit the channel name without entering the advanced settings it'll be automatically changed for all networks added.

![Channel Advanced Settings](https://img.ourl.ca/channels_advanced_settings.png)

In the advanced settings you can manually add/remove networks and make the channel have different names across networks. **It is recommended that channel names always start with a #**

If you decide that you do not want to use a channel later on, you just disable it, **NEVER modify the JSON manually to remove it**, that would destroy logging and cause weird bugs.

OmnomIRC networks have, in the advanced settings, an _order_ option, and that is the index by which the channels will be, individually for each network, sorted, starting with the smallest number.

OmnomIRC networks also have a _hidden_ option which will only make that channel appear if you enable the hidden channels in the options menu.

**A restart of the bot.py file is required if you change channels concerning an IRC network**