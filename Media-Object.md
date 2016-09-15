Here is how you can uniformly access the media object via javascript whether the video component is HTML5 or Flash

Create the player:
```javascript
var mediaelementplayer = $('#playerId').mediaelementplayer({success: function(mediaElement, domElement) {
        // now that the player is ready you can call methods on it
       mediaElement.setCurrentTime(50);
}});
```

Now you can use the [[events and methods]] of videoPlayer object as you'd expect, cross-browser.

For example switching the source of the video ([[setSrc()]]) and then auto-playing it:
```javascript
videoPlayer.setSrc(src);
videoPlayer.load(); // this is a required HTML5 convention
videoPlayer.play();
```