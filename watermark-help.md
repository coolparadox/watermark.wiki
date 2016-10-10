    watermark [-h | --help | OPTIONS] [<input file>]
    
    Watermarks an image with a textual label.
    
    Options:
      -h, --help          This help text.
      -a, --alpha A%      Alpha factor of the watermark in percentage.
      -l, --label LABEL   Textual label to be used for watermarking.
      -o, --output FILE   Output file.
      -v, --version       Version information.
    
    Output file name is the same as input with '_watermarked' appended.
    If input file is '-' or absent, reads from stdin and writes to stdout.
    If output file is '-', writes to stdout.
    
    LABEL defaults to 'www.\ncoolparadox\n.com'.
    A% defaults to 10.
    
    This script requires ImageMagick <www.imagemagick.org> tools.
    
    Please file bug reports to:
    http://github.com/coolparadox/watermark/issues