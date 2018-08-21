# GEM5-ALADDIN + DRAMSIM2 INSTALLATION

### 1. Clone Gem5-Aladdin
    git clone https://github.com/harvard-acc/gem5-aladdin
    git submodule update --init --recursive
    scons -j8 build/X86/gem5.opt
> -j8 option은 thread 8개로 compile을 진행하겠다는 의미임

***

