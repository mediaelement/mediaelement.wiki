Example to change the Src for html5 and Flash fallback players

Creates the media Object
<pre><code>var mediaObject = $('#id').mediaelementplayer({ success: function (me) {
	me.play();
}</code></pre>

Sets VidPlayer with the first media Object 
<pre><code>VidPlayer = mediaObject[0];</pre></code>

This part is very important if you are setting the src if the player is using Flash
<pre><code>if (VidPlayer.player) {
	VidPlayer = VidPlayer.player.media;
}</pre></code>

This will replace the src for the VidPlayer
<pre><code>VidPlayer.setSrc(src);
VidPlayer.play();</pre></code>