## [[Features / Limitations]]
(this page has been referenced in "General feature inquiry" <br>
https://github.com/mediaelement/mediaelement/issues/2681 <br>

qra Dada - 21 Aug 2019, 23:07 to mediaelement/mediaelement, Subscribed

Wanted to ask a few questions about feature support:
* what browsers are supported?
Not 100% percent sure about this today.

Someone might implement a plugin such as "COMPATIBILITY and feedback plugin"
 - ask the user, at first run of the player, if he wants to send feedback about gold,silver,bronze,no COMPATIBILITY (inspiration from the "Crossover Compatibility Database" (from CodeWeavers, the Company supporting the Wine project).
 - put the information in the appropriate database (redis ?)
 - format the output in a usefull table (inspired from rockbox builds and compatibility targets webpage)

Berryamin: I've put a note in "Issues" for ME-plugins: <br>
https://github.com/mediaelement/mediaelement-plugins/issues/160

- is there in-built tracking?
* what audio types are supported?
[HTML5 media format support, Mozilla](https://developer.mozilla.org/en-US/docs/Web/HTML/Supported_media_formats)

* is native mobile supported? YES
* are there thumbnail previews? YES

but plugin is old, might need some update for current version:
[ME Plugin - "Time rail thumnails"](https://github.com/jronallo/mep-feature-time-rail-thumbnails)

* mirroring/ over-the-air support?
* VR?
* PiP ? YES

but plugin is old, might need some update for current version:
[ME Plugin - "Picture in Picture"](https://github.com/mediaelement/mediaelement-plugins/pull/131#pullrequestreview-278443783)

* Logging?
* what's the bundle/library size?
* what's the build system?
Grunt

* is it extendable? YES
Plugins are available at
http://github.com/mediaelement/mediaelement-plugins

## [[Installation and Usage]]

The full documentation on how to install MediaElement.js is available at [Installation](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip).
A brief guide on how to create and use instances of MediaElement available at [Usage](https://github.com/johndyer/mediaelement/tree/master/docs/usage.md).


## [[API and Configuration]]

MediaElement.js has many options that you can take advantage from. Visit [API and Configuration](https://github.com/johndyer/mediaelement/tree/master/docs/api.md) for more details.


## [[Guidelines for Contributors]]

If you want to contribute to improve this package, please read [Guidelines](https://github.com/johndyer/mediaelement/tree/master/docs/guidelines.md).