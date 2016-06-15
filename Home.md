# FactionsFramework

## Developers

Here are some great topics to help you get started.

* [[Setting up development environment]]
* [[Using FPlayer/FPlayers]]
* [[Using Faction/Factions]]
* [[Listening to Events]]
* [[Creating Commands]]
* [[Existing Plugins]]

## What is Factions Framework?

Developing for Factions can be _a little_ frustrating. The internal API changes regularly between releases, and with no deprecation policy in place it's common for some methods to be removed or added without notice - causing your plugins to break instantly for some versions but work perfectly for the other. :cry: 

That sucks, and causes things to fall apart on your server.

![](http://49.media.tumblr.com/4993b6feea602ea6f29b4d941aa7f445/tumblr_mip5pjUyNT1rpm29co2_500.gif)

_(not quite like that - but similar, right?)_

Factions Framework is best described as a middle man. It sits in-between your plugin and the Factions plugin you have installed.

The framework has it's own standard for creating commands, getting factions, using events, and other features required for Factions plugins. This means that you only have to create your plugin to work with Factions Framework. These are automatically routed into Factions, using the correct standard for your installed plugin.

In some cases, Factions Framework is more powerful than using the existing Factions API. We've extended on the features in events and other classes, allowing you to do more things easily. 

Deprecation is another common issue, our deprecation policy is minimum 6 months notice, with an additional 4 weeks before it is removed. This means that there will be a notice when a method is being changed or removed and since it's still available during this time - your plugins won't break. Allowing developers a minimum of 7 months to update their plugins if something changes. :smile: 

Factions Framework supports Factions UUID and all versions of Factions 2.

![](http://45.media.tumblr.com/tumblr_m3dpc0XWyk1rpm29co1_500.gif)