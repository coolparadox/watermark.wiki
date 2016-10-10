# Watermark

_process images for internet publication_

This repository is a collection of small scripts I wrote for applying [ImageMagick](http://imagemagick.org/) tools to my images prior to publication in the wild:

* [resize](https://github.com/coolparadox/watermark/wiki/resize-help) - Resizes an image to medium quality for web publication
* [watermark](https://github.com/coolparadox/watermark/wiki/watermark-help) - Watermarks an image with a textual label
* [label](https://github.com/coolparadox/watermark/wiki/label-help) - Labels an image at the bottom with a textual line.

A common workflow is to pipe them:

    $ ./resize -m 480 <sample.jpg | ./watermark -a 20 -l 'MY\nWATERMARK' | ./label -l 'MY LABEL' >sample_publish.jpg

The above example transforms the following original picture `sample.jpg`:

![original sample image](https://coolparadox.files.wordpress.com/2016/10/sample.jpg)

To the following result `sample_publish.jpg`:

![result image](https://coolparadox.files.wordpress.com/2016/10/sample_publish.jpg)

All these effects and much much more can be achieved by mastering ImageMagick tools directly.

Regards,

Rafael Lorandi
