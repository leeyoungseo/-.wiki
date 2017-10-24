## Kernel Build

**구글 공식 사이트에서 Kernel Download**

    $ git clone https://android.googlesource.com/kernel/msm.git
    $ cd msm
    $ git branch -a | grep bullhead
    $ git branch -d android-msm-bullhead-3.10-marshmallow-mr1 origin/android-msm-bullhead-3.10-marshmallow-mr1
> Google Nexus 5X 기종은 bullhead 기반의 ROM을 사용, msm 기반의 kernel을 사용하므로 기종에 맞게 다운로드

**Cross Compile을 위한 Tool Download**

    $ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9
> Google Nexus 5X 기종이 arm 64bit 운영체제 기반이므로 맞게 다운로드

**Environment Variable Setting**

    $ export ARCH=arm64
    $ export SUBARCH=arm64
    $ export CROSS_COMPILE=/cross_compile_path/aarch64-linux-android-4.9/bin/aarch-linux-android-

**Kernel build**

    $ make bullhead_defconfig
    $ make -j8

---

## ROM 만들기

**순정 ROM 다운로드**

    $ wget https://dl.google.com/dl/android/aosp/bullhead-mmb29k-factory-c3b91ce3.zip
    $ unzip bullhead-mmb29k-factory-c3b91ce3.zip
    $ cd bullhead-mmb29k
    $ mkdir images
    $ mv image-bullhead-mmb29k.zip
    $ cd images
    $ unzip image-bullhead-mmb29k.zip
> Google Nexus 5X 전용인 bullhead 기반의 순정 ROM을 다운로드 (6.0.1 version)

**여기서 boot.img 파일을 수정하기 위해서 Custom tool 이용**

    $ wget https://github.com/pbatard/bootimg-tools/archive/master.zip
    $ unzip master.zip
    $ cd bootimg-tools-master
    $ make
    $ cd mkbootimg
    $ cp mkbootimg /user/local/bin/
    $ cp unmkbootimg /user/local/bin/
> 명령어를 바로 사용하기 위해서 /user/local/bin에 복사해줌

**새로운 kernel을 적용한 ROM을 zip파일로 만들기 위해서 아래의 과정을 거침**

    $ mkdir repack
    $ cd repack
    $ cp ../bullhead-mmb29k/images/boot.img boot.img
    $ unmkbootimg -i boot.img
    $ cp ../msm/arch/arm64/boot/Image.gz-dtb kernel
    $ mkbootimg --base 0 --pagesize 4096 --kernel_offset 0x00008000 --ramdisk_offset 0x02000000 --second_offset 0x00f00000 --tags_offset 0x01e00000 --cmdline 'console=ttyHSL0,115200,n8 androidboot.hardware=bullhead boot_cpus=0-5 lpm_levels.sleep_disabled=1 msm_poweroff.download_mode=0' --kernel kernel --ramdisk ramdisk.cpio.gz -o newboot.img

## 커널 모바일 기기에 올리기

**ROM을 새로 제작해서 모바일 기기에 올리지 않고도 fastboot를 통해서 일회성으로 커널을 적용할 수 있으므로 그 방법을 사용**

**window로 부팅하고자 하는 img파일을 옮겨온 후에 아래의 명령어를 cmd에서 실행**
> android-sdk-manager를 통해 Google-USB-manager (ADB, fastboot) 가 설치되어 있어야 함

    $ adb reboot bootloader
    $ fastboot devices // fastboot가 모바일 기기를 제대로 인식하는지 확인
    $ fastboot boot newboot.img

이 후, 모바일 기기가 자동으로 재부팅 되고 설정에서 커널을 확인하면 빌드 정보를 확인할 수 있음