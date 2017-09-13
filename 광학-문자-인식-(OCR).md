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

***

컴파일에 필요한 Libpng를 ARM 운영체제 전용으로 먼저 Cross compile함
이 과정에서 Libzlib와 Library dependency가 존재하므로 먼저 Libzlib를 Cross compile함

    $ cd /tmp
    $ wget http://prdownloads.sourceforge.net/libpng/zlib-1.2.8.tar.gz
    $ tar -zxvf zlib-1.2.8.tar.gz
    $ mv zlib-1.2.8 libz
    $ CC="arm-linux-gnueabihf-gcc" CXX="arm-linux-gnueabihf-g++" \
      ./configure --host=arm-linux --target=arm-linux --prefix=/tmp/libz/release --enable-static --disable-shared
    $ sudo make -j8
    $ sudo make clean
    $ cd release
    $ tar -zcvf libz.tar.gz include/ lib/ share/
    $ cd /usr/arm-linux-gnueabihf
    $ tar -zxvf /tmp/libz/release/libz.tar.gz

이 후에 Libpng를 정상적으로 Cross compile 할 수 있음

    $ cd /tmp
    $ wget http://sourceforge.net/projects/libpng/files/libpng15/1.5.28/libpng-1.5.28.tar.gz
    $ tar -zxvf libpng-1.5.28.tar.gz
    $ mv libpng-1.5.28 libpng
    $ CC="arm-linux-gnueabihf-gcc" CXX="arm-linux-gnueabihf-g++" \
      ./configure --host=arm-linux --target=arm-linux --prefix=/tmp/libpng/release --enable-static --disable-shared
    $ sudo make -j8
    $ sudo make clean
    $ cd release
    $ tar -zcvf libpng.tar.gz include/ lib/ share/
    $ cd /usr/arm-linux-gnueabihf
    $ tar -zxvf /tmp/libpng/release/libpng.tar.gz

***

목표는 statically linked인 Tesseract를 Compile하는 것이므로 먼저 statically linked leptonica library가 필요함

(위에서 Libjpeg와 Libpng를 컴파일 해서 이미 arm-linux-gnueabihf의 PATH에 넣어주었으므로 추가적인 링크는 필요 없음)

    $ wget http://www.leptonica.org/source/leptonica-1.73.tar.gz
    $ tar -zxvf leptonica-1.73.tar.gz
    $ cd leptonica-1.73
    $ CC="arm-linux-gnueabihf-gcc" CXX="arm-linux-gnueabihf-g++" \
      CFLAGS="--static" CXXFLAGS="--static" \
      ./configure \
      --prefix=/usr/local/arm/leptonica --target=arm-linux --host=arm-linux --enable-static --disable-shared
    $ sudo make -j8
    $ sudo make install

> 위의 configure을 시행하면 라이브러리의 유무를 확인하는데 -lpng -lz -ljpeg를 포함했는지 반드시 확인할 것

***
