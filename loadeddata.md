loadeddata: The browser has loaded enough video data to begin playback at the current position. [[http://www.w3.org/TR/html5/video.html#event-media-loadeddata]]

MediaElement method:

```javascript
MediaElement('videoPlayer', {success: function(me) {
	me.addEventListener('loadeddata', function() {
		alert('video loaded')
	}, false);
}});
```

MediaElementPlayer method:

```javascript
vidPlayer = new MediaElementPlayer('#videoPlayer', { success: function (me) {
	me.addEventListener('loadeddata', function () {
		alert('loadeddata');
	})
}});
```