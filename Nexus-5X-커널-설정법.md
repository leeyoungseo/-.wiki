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
> Google Nexus 5X 전용인 bullhead 기반의 순정 ROM을 다운로드 (6.0.1 version)

