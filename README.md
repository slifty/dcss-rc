DCSS RC
=======
This project has settings and lua code for use in configuration files for
[DCSS](http://crawl.develz.org/wordpress/).

This script was built from [gammafunk's dcss-rc repository](https://github.com/gammafunk/dcss-rc) and I've modified a few places.  The fork is decoupled to prevent accidental PRs, but ultimately that's the repo with the clout (and frankly the copyright).  There are plenty more cool scripts in that repository which I'm not using.

I use webtiles, so installing this script involves editing the `rc` file and replacing it with the contents of `slifty.rc`.

## Features of this RC file

If I've done this right the following keybind is in place:

* `+` now saves the current skill settings (enabled + target) for the current species + background combi, which will be loaded any time a new game with that combo is started.
