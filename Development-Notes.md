Notes for building Theseus Services and other tools usage.

[Release Build](../blob/master/tools/make.py) command line:
```
make.py force checkexternal release MAJOR.MINOR.PATCH
```

[GitHub Changelog Generator](https://github.com/skywinder/github-changelog-generator) command line:
```
github_changelog_generator --user Theseus-Aegis --project TheseusServices --token <token> --no-issues --no-pr-wo-labels --unreleased-only --exclude-labels duplicate,question,invalid,wontfix,tools,translation --bug-labels bug,"critical bug" --enhancement-labels enhancement,"feature request" --no-author --no-compare-link
```

[ImageMagick](http://www.imagemagick.org) [Eden Editor Asset Previews](https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Asset_Previews) batch conversion:
```
magick convert -resize 455x256 *.png -set filename:fname %t_tn +adjoin %[filename:fname].jpg
```