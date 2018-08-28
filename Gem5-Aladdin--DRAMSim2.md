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

경로 문제로, 아래와 같은 수정이 추가적으로 필요함

`vi src/mem/dramsim2_wrapper.cc`

    86     string working_dir_str;
    87     working_dir_str = "/your/gem5/aladdin/path/" + working_dir;
    88     _clockPeriod = extractConfig<double>("tCK=",
    89                                          working_dir_str + '/' + config_file);
    90     
    91     if (!_clockPeriod)
    92         fatal("DRAMSim2 wrapper failed to get clock\n");
    93     
    94     // we also need to know what transaction queue size DRAMSim2 is
    95     // using so we can stall when responses are blocked
    96    _queueSize = extractConfig<unsigned int>("TRANS_QUEUE_DEPTH=",
    97                                             working_dir_str + '/' + system_file);
    98     
    99     if (!_queueSize)
    100         fatal("DRAMSim2 wrapper failed to get queue size\n");
    101    
    102    
    103    // finally, get the data bus bits and burst length so we can add a
    104    // sanity check for the burst size
    105     unsigned int dataBusBits = 
    106         extractConfig<unsigned int>("JEDEC_DATA_BUS_BITS=",
    107                                     working_dir_str + '/' + system_file);
    108    unsigned int burstLength =
    109        extractConfig<unsigned int>("BL=", working_dir_str + '/' + config_file);

`vi ext/dramsim2/DRAMSim2/IniReader.cpp`

    362         filename = "/your/gem5/aladdin/path/" + filename;

> ReadIni 함수 아래에 있는 경로를 수정

`vi ext/dramsim2/DRAMSim2/MultiChannelMemorySystem.cpp`

    239                         path = "/your/gem5/aladdin/path/" + path;

> MultiChannelMemorySystem::InitOutputFiles 함수 아래에 있는 경로를 수정

`scons -j8 build/X86/gem5.opt`
> -j8 option은 8개의 thread에서 compile을 진행한다는 뜻으로, 빨리 진행하기 위함임
***

### 4. Example
    export ALADDIN_HOME=/your/gem5/aladdin/path/
    cd src/aladdin/integration-test/with-cpu/test_load_store
    sh run.sh
integration-test에 example들이 있으며, test_load_store (with-cpu) 에 대해서 설명하겠음

위와 같이 run.sh를 수행하면 configuration에 맞게 gem5-aladdin simulator가 동작함

DRAMSim2와 같이 동작하기 위해서 shell script file인 run.sh을 아래와 같이 수정

`14   --mem-type=DRAMSim2  \`

> gem5-aladdin에 대한 output 파일은 동일 경로의 outputs/ 폴더에,

> dramsim2에 대한 output 파일은 /ext/dramsim2/DRAMSim2/results/에 vis 파일로 존재함
