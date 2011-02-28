Example to change the src of a video:

<pre><code>// global for movie player
var vidPlayer;
$(document).ready(function () {
	vidPlayer = new MediaElementPlayer('#videoPlayer');
});

function ChangeVideo() {
	vidPlayer.setSrc('images/otherVideo.mp4');
	vidPlayer.load(); // load it - this is needed!!
}
</code></pre>
