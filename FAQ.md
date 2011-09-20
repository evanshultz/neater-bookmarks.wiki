FAQ
===

**﻿Notice: Neat Bookmarks has been sold and I'm no longer the owner of the extension.**

Can I resize the width and height of the popup?
-----------------------------------------------

For the width, yes, by dragging on the left (or right for RTL systems) edge of the popup. For the height, no, because it resizes automatically based on the bookmarks displayed. Note that Google Chrome sets a **maximum limit** on the popup width and height, so it may not expand that far for high resolution screens.

Why not use a better (more native-looking) toolbar icon?
--------------------------------------------------------

There is a difference between Chrome's default toolbar icons and extension's toolbar icon. Chrome's icons are basically simple glyphs and shapes to indicate the purpose of the toolbar action. They are simple and dynamic, in a way that can change colors based on the current theme applied. As for extensions, the icon doesn't just indicate purpose but is also a form of *branding* which sets it apart from all the other extensions. Also, extension icons are not dynamic and don't change based on the theme applied. So, if the extension icon contains just one color (black or dark gray, like the default icons), it won't be able to adapt when you choose a theme with totally different colors.

However, Neat Bookmarks provides a way to replace the default toolbar icon with a custom one via 'Options' > 'Advanced Options'.

Sidebar instead of popup please?
--------------------------------

Coming soon. Check out [this issue](http://crbug.com/51084).

Is there a keyboard shortcut to open Neat Bookmarks (popup)?
------------------------------------------------------------

Currently, there's no way for me to implement it. Check out [this issue](http://crbug.com/27702).

Does Neat Bookmarks support [Google Bookmarks](http://www.google.com/bookmarks)?
-----------------------------------------------

No. I have no plans to support it, because it's lacking an **official** public API and Chrome already has its own bookmarks system with Sync. I would recommend using [Yet Another Google Bookmarks Extension](https://chrome.google.com/webstore/detail/jdnejaepfmacfdmhkplckpfdcjgbeode) if you need Google Bookmarks support.

How do I report bugs or suggest features?
-------------------------------

Preferably via the [issue tracker](https://github.com/cheeaun/neat-bookmarks/issues). [Email](mailto:cheeaun@gmail.com) or [Twitter](http://twitter.com/cheeaun) as well. The 'User Reviews' section is okay too. If you're reporting bugs, **please** include at least the version/build of Chrome used.

Why isn't this built into Google Chrome by default?
----------------------------------------------------

I have no idea. That's why I built Neat Bookmarks.