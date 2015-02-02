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

With multiple sources
<pre><code>
<script>
new MediaElement("#player", {success: function(player) {
    $("a.thumb").click(function() {
        player.setSrc( [
            {src: this.href + '.mp4', type: 'video/mp4'},
            {src: this.href + '.webm', type: 'video/webm'}
        ]);
        player.load();
        player.play();
        return false;
    });
}});
</script>
</code></pre>
(from https://github.com/johndyer/mediaelement/issues/59)