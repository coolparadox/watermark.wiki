    label [-h | --help | OPTIONS] [<input file>]
    
    Labels an image at the bottom with a textual line.
    
    Options:
      -h, --help          This help text.
      -l, --label LABEL   Text label to be used for labeling.
      -o, --output FILE   Output file.
      -v, --version       Version information.
    
    Output file name is the same as input with '_labeled' appended.
    If input file is '-' or absent, reads from stdin and writes to stdout.
    If output file is '-', writes to stdout.
    
    LABEL defaults to 'www.coolparadox.com'.
    
    This script requires ImageMagick <www.imagemagick.org> tools.
    
    Please file bug reports to:
    http://github.com/coolparadox/watermark/issues