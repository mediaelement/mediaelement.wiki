## Media Element methods, events, and properties

### Media Properties
* paused (get)
* ended (get)
* seeking (get)
* duration (get)
* playbackRate (HTML5 spec n/a to MediaElement)
* defaultPlaybackRate (HTML5 spec n/a to MediaElement)
* seekable (HTML5 spec n/a to MediaElement)
* played (HTML5 spec n/a to MediaElement)
* muted(get), setMuted()
* volume(get), setVolume()
* currentTime (get), setCurrentTime()
* src(get), [[setSrc()]]

### Media Methods
* play()
* pause()
* load()
* stop()
* remove()

### Media Events
* [[loadeddata]]
* progress
* timeupdate
* seeked
* [[canplay]]
* play
* playing
* pause
* loadedmetadata
* ended
* volumechange


_Note: the player only starts if it's visible, so the "ready" event won't be called as long as the player is hidden._