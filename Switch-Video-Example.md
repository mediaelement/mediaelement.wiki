&lt;!DOCTYPE html>

&lt;html>
<code><pre>
	<head>
		<script src="js/jQuery/jquery-1.5.1.min.js" type="text/javascript"></script>
		<script src="js/mediaelement_2.1.1/mediaelement-and-player.min.js" type="text/javascript"></script>
		<link href="js/mediaelement_2.1.1/mediaelementplayer.css"  rel="stylesheet" />

		<script type="text/javascript">		
			// global for movie player
			var videoPlayer;

			$(document).ready(function () {
				var mePlayer = $('#videoPlayer').mediaelementplayer();
				var videoPlayer = mePlayer[0];
			});

			function ChangeVideo(vid) {
				var newSrc = '';
				switch (vid) {
					case 1:
						newSrc = 'images/video1.mp4';
						break;
					case 2:
						newSrc = 'images/video2.mp4';
						break;
				}
				if (videoPlayer.player) {
					// player exists (is Flash), so set our variable to the player.media
					videoPlayer = VidPlayer.player.media;
				}
				videoPlayer.setSrc(newSrc);
				videoPlayer.play();
				return false;
			}
		 
		</script>
	</head>
	<body>
		<video id="videoPlayer" src="attachments/wm_reel.mp4" width="600" height="450"></video>
		<a href="#" onclick="return ChangeVideo(1)">video 1</a><br />
		<a href="#" onclick="return ChangeVideo(2)">video 2</a>
	</body>

</pre></code>
&lt;/html>