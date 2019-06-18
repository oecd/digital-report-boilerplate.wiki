# `header` block

This block is, as one would imagine, the top part of the page. Below is a screenshot of a specific instance of the header.  It contains several sub-parts, such as:

* top tabs - [`header-top` submodule](../blob/master/src/modules/header/top/header-top.html)
* the logo section (including the search form) - [`site-header` submodule](../blob/master/src/modules/header/site-header/site-header.html)
* the blue tabs - [`main-nav` submodule](../blob/master/src/modules/header/navigation/main-nav.html)

There is not much customisation that is necessary or desirable, unless the logo or any of the links change.  Except however, the links to other language versions of that page (see the "ES" and "FR" links on the right hand side.). This needs to be adapted in [this file](../blob/master/src/modules/header/navigation/main-nav.html), make sure you make the changes whereever they occur. I think there are three places where it needs changing.

[[/images/header.png|The header screenshot]]