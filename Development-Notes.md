Notes for building Theseus Services and other tools usage.

[Release Build](../blob/master/tools/make.py) command line:
```
$ make.py version increment_build <other-increment-args> force checkexternal release
```

[ImageMagick](http://www.imagemagick.org) [Eden Editor Asset Previews](https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Asset_Previews) batch conversion:
```
$ magick convert -resize 455x256 *.png -set filename:fname %t +adjoin '%[filename:fname].jpg'
$ rm *.png
$ rename "tacs_" "" *
$ rename "_I_" "_" *
$ rename "_B_" "_" *
```
_Make sure color grading is equivalent to Vanilla Editor Asset Previews!_