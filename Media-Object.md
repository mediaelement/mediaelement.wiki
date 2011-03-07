Here is how you can uniformly access the media object via javascript whether the video component is HTML5 or Flash

Create the player:
<pre><code>var mePlayer= $('#playerId').mediaelementplayer()
var videoPlayer = mePlayer[0];
if (videoPlayer.player) {
	// player exists (is Flash), so set our variable to the player.media
	videoPlayer = VidPlayer.player.media;
}</code></pre>

Now you can use the [[events and methods]] of videoPlayer object as you'd expect, cross-browser.

For example switching the source of the video ([[setSrc()]]) and then auto-playing it:
<pre><code>videoPlayer.setSrc(src);
videoPlayer.play();</pre></code>