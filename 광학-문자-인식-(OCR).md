# 광학 문자 인식 (OCR)
## Tesseract open source
### Linux (Ubuntu 14.04)

### Android (ARM)
컴파일에 필요한 Libjpeg를 ARM 운영체제 전용으로 먼저 Cross compile함

    $ cd /tmp
    $ wget www.ijg.org/files/jpegsrc.v9a.tar.gz
    $ tar -zxvf jepgsrc.v9a.tar.gz
    $ mv jpeg-9a/ libjpeg/
    $ cd libjpeg
    $ CC="arm-linux-gnueabihf-gcc" CXX="arm-linux-gnueabihf-g++" \
      ./configure --host=arm-linux --target=arm-linux --prefix=/tmp/libjpeg/release --enable-static --disable-shared
    $ sudo make -j8
    $ sudo make clean
    $ cd release
    $ tar -zcvf libjpeg.tar.gz bin/ include/ lib/ share/
    $ cd /usr/arm-linux-gnueabihf
    $ tar -zxvf /tmp/libjpeg/release/libjpeg.tar.gz
