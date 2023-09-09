Notes for building Theseus Services and other tools usage.

<details>
  <summary>Deprecated Mikero Release Build command line</summary>

[Release Build](../blob/master/tools/make.py) command line:
```
$ make.py version increment_build <other-increment-args> force checkexternal release
```
</details>

[ImageMagick](http://www.imagemagick.org) [Eden Editor Asset Previews](https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Asset_Previews) batch conversion:
```
$ magick convert -resize 455x256 *.png -set filename:fname %t +adjoin '%[filename:fname].jpg'
rm *.png
rename "tacs_" "" *
rename "_I_" "_" *
rename "_B_" "_" *
```

Make sure color grading is equivalent to Vanilla Editor Asset Previews!
- Follow [https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Asset_Previews](https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Asset_Previews)
- **Sampling 100%**
- Depth of Field to `1` or higher
- Ambient Occlusion on (Strong/Hard)