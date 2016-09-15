```html
	<!DOCTYPE html>
	<html>
	<head>
		<script src="jquerymin.js" type="text/javascript"></script>
		<script src="mediaelement-and-player.min.js" type="text/javascript"></script>
		<link href="mediaelementplayer.css"  rel="stylesheet" />

		<script type="text/javascript">		
			// global for movie player
			var player;

			$(document).ready(function () {
				player = new MediaElementPlayer('#videoPlayer');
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
				
				player.setSrc(newSrc);
				player.load();
				player.play();
				return false;
			}
		 
		</script>
	</head>
	<body>
		<video id="videoPlayer" src="attachments/wm_reel.mp4" width="600" height="450"></video>
		<a href="#" onclick="return ChangeVideo(1)">video 1</a><br />
		<a href="#" onclick="return ChangeVideo(2)">video 2</a>
	</body>
	</html>
```

If you want to start without any video sources pre-set, you still have to specify "type" (see https://github.com/johndyer/mediaelement/issues/295).