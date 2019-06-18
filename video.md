# `video` block

This block consists of a title, potentially a paragraph, and the video itself.  You need a video still to use as background image that incites the user to click.  This will go in the `style` attribute of the `<div>` element with the `class='video__cover'` attribute. Ideally, it should be a still from the video, but theoretically you could use any image, provided the width/height ratio is respected. Make sure that the image has been size optimised (see the Wiki page for [banner](banner) for more explanation).

The URL for the video (could be Youtube or other providers) should be added as the value of the `data-video` attribute. It should be the embed link which shows just the video, not the Youtube page. If you're using another video hosting provider, like Cadmore Media, make sure you use the right link.

You can also provide a label for the play button, by default it uses "Play the video".  There is also a possibility to change the background colour of the round button.

Finally, there is the possibility to share this video and you can adapt the existing `data-title`, `data-url` and `data-text` attributes.

Below a screenshot where you see the heading, no paragraph, the video with just one share option (Twitter).

[[/images/video.png]]

Note also the "Chevron" in the top-right corner of the video which overlaps the image.

When the user clicks the Play button, a overlay will be created that will contain the actual player. Another click is required to start the video.