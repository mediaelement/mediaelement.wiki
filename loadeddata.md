loadeddata: The browser has loaded enough video data to begin playback at the current position. [[http://www.w3.org/TR/html5/video.html#event-media-loadeddata]]

MediaElement method:

<pre><code>MediaElement('videoPlayer', {success: function(me) {
	me.addEventListener('loadeddata', function() {
		alert('video loaded')
	}, false);
}});
</code></pre>

MediaElementPlayer method:

<pre><code>vidPlayer = new MediaElementPlayer('#videoPlayer', { success: function (me) {
	me.addEventListener('loadeddata', function () {
		alert('loadeddata');
	})
}});
</code></pre>