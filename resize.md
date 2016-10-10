    resize [-h | --help | OPTIONS] [<input file>]
    
    Resize an image to medium quality for web publication
    
    Options:
      -h, --help          This help text.
      -o, --output FILE   Output file.
      -m, --maximum DIM   Use DIM as maximum dimension in pixels.
      -v, --version       Version information.
    
    Output file name is the same as input with '_resized' appended.
    If input file is '-' or absent, reads from stdin and writes to stdout.
    If output file is '-', writes to stdout.
    
    DIM defaults to 480 pixels.
    
    This script requires ImageMagick <www.imagemagick.org> tools.
    
    Please file bug reports to:
    http://github.com/coolparadox/watermark/issues