1. Download <br>
http://taku910.github.io/mecab/#download
1. Move <br>
`mv ../Downloads/mecab-0.996.tar.gz ./tool/`
1. Install package in order to compile <br>
`sudo apt-get install gcc`
`sudo apt-get install build-essential`
1. Build Mecab <br>
`./configure --with-charset=utf-8`
1. Install <br>
`make & sudo make install`
1. Configure pathes <br>
`emacs ./bashrc` <br>
    - `export LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"`
1. Check version <br>
`mecab --version`