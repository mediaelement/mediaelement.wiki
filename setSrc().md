Example to change the src of a video:

`// global for movie player`

`var vidPlayer;`

`$(document).ready(function () {`

`	vidPlayer = new MediaElementPlayer('#videoPlayer');`

`});`

`function ChangeVideo(vid) {`

`	vidPlayer.setSrc('images/otherVideo.mp4');`

`	vidPlayer.load(); // load it`

`	return false;`

`}`

