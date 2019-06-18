# `breadcrumb` block

This block just contains a list of links that indicates in some form where inside the (logical) structure of the site the current page is situated.

```
<ul class="breadcrumb">
	<li><a class="link" href="http://www.oecd.org/">oecd.org</a></li>
	<li><a class="link" href="http://www.oecd.org/employment/">employment</a></li>
	<li><a class="link" href="https://www.oecd-ilibrary.org/sites/9ee00155-en/index.html?itemId=/content/publication/9ee00155-en" target="_blank" rel="noopener"><span class="active">discover the employment outlook 2019</span></a></li>
</ul>
```
which corresponds to this screenshot:

[[/images/breadcrumb.png]]

Here, you probably want to update the links as well as the labels of each link. You can have more or less items in the list, but do some testing regarding its length to make sure it works in all scenarios (mobile, desktop, ...).

> Note some specifics for the last link which, for some reason, is an external link. It opens in a new tab (`target='_blank'`) and prevents the opened tab to take control of the original, opening window via JavaScript(via `rel='noopener'`).

