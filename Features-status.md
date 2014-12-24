# Features status


This page is an attempt to have an overview of which features are and will be available.

## RTMP

_Note that RTMP can only be supported through Flash._

_Note: don't forget to specify "flashStreamer" in the javascript constructor call_

In the last version, it seems that "flashStreamer" is not required anymore.

**Status**: mostly working (see Flash plugin later on)

Examples:
* live: 
```html
<video>
        <source src="rtmp://server-ip/appname/streamname" type="video/rtmp" />
</video>
```
```javascript
player = new MediaElementPlayer('VIDEO', {flashStreamer:"rtmp://server-ip/appname"});
```

* vod: 
```html
<video>
        <source src="rtmp://server-ip/appname/myvideo.mp4" type="video/rtmp" />
</video>
```
```javascript
player = new MediaElementPlayer('VIDEO', {});
```

Depending on the server software, you may need to prefix the file name with its type, like "mp4:myvideo.mp4".


## HLS

HTTP Live Streaming is Apple's streaming protocol used for its devices (iPad, iPhone)

**Status**: does seem to work on Flash, doesn't seem to work on iPad

Examples:
* live: ...
* vod: ...

Note: html5 browsers (beside iPad) usually don't support HLS.

## HDS

HTTP Dynamic Streaming is a Adobe's http-based streaming protocol used for Flash

**Status**: ?

Examples:
* live: ...
* vod: ...


## Flash plugin

The Flash plugin allows mejs to play Flash-only protocols (rtmp)

**Status**: mostly working (fullscreen is broken)

Some callbacks don't work (on pause, ...)