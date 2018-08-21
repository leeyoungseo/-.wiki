# GEM5-ALADDIN + DRAMSIM2 INSTALLATION

[gem5-aladdin 공식 github](https://github.com/harvard-acc/gem5-aladdin)
<br>
위의 자료에서 requirement 등을 확인할 수 있으니, 먼저 requirement를 설치하고 아래 과정을 진행해야 함

### 1. Install Gem5-Aladdin
    git clone https://github.com/harvard-acc/gem5-aladdin
    git submodule update --init --recursive
***

### 2. Install DRAMSim2 in Gem5-Aladdin
    cd ext/dramsim2
    git clone git://github.com/dramninjasUMD/DRAMSim2.git
***

### 3. Build Gem5-Aladdin + DRAMSim2
    scons -j8 build/X86/gem5.opt
> -j8 option은 8개의 thread에서 compile을 진행한다는 뜻으로, 빨리 진행하기 위함임
