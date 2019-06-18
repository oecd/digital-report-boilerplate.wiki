# `banner` block

The banner block is characterised by a large image that spans the whole width of the page (no spacing left or right), on which are superimposed certain textual elements, such as a subtitle (or should that be a supertitle?), a main title that's shown really bold, another line that can be used for a hashtag. And then there are also three share options (Facebook, Twitter, LinkedIn) that can be activated.

The current example (Economic Outlook 2019) has a background image of 2000x1002 pixels. So that gives you some idea regarding its size and height width ratio; the width of your image should be 2000 pixels, the height depends also on the amount of text you want to display. Make sure it's not too big.

Also, make sure, the format is right (JPEG or PNG) and that you've optimised it using any one of the online image optimisers (just google image optimiser). I guess I prefer https://tinypng.com/ because of the panda ...

The image is referenced as a background image in a `style` attribute, on line two of the block.

Below is a screenshot of a banner block in action.

[[/images/banner.png]]

The different text elements can be easily modified in the HTML and line breaks can be forced using `<br/>` elements.  The same is true for the share options. For this you should fill in the attributes `data-title`, `data-text`, and `data-url` of the surrounding `<div>` element (see [banner block](../blob/master/src/modules/banner/banner.html)).