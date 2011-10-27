Here is how you can uniformly access the media object via javascript whether the video component is HTML5 or Flash

Create the player:
<pre><code>var mediaelementplayer = $('#playerId').mediaelementplayer({success: function(mediaElement, domElement) {
        // now that the player is ready you can call methods on it
       mediaElement.setCurrentTime(50);
}});
</code></pre>

Now you can use the [[events and methods]] of videoPlayer object as you'd expect, cross-browser.

For example switching the source of the video ([[setSrc()]]) and then auto-playing it:
<pre><code>videoPlayer.setSrc(src);
videoPlayer.load(); // this is a required HTML5 convention
videoPlayer.play();</pre></code>