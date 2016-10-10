Watermark

Process images for internet publication

The _watermark_ repository is a collection of small scripts for applying ImageMagick tools to my images prior to publication in the wild.

A common workflow is to pipe them:

    $ ./resize -m 480 <sample.jpg | ./watermark -a 20 -l 'MY\nWATERMARK' | ./label -l 'MY LABEL' >sample_publish.jpg



