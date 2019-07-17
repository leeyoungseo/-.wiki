# GEM5-GPU + DRAMSIM2 INSTALLATION
[Gem5-gpu 공식 gihtub](https://github.com/gem5-gpu/)
<br>
위의 자료에서 gem5-gpu 최신 정보를 확인할 수 있음

### 1. Install gem5-gpu
[Gem5-gpu Install](https://gem5-gpu.cs.wisc.edu/wiki/start)
<br>
위의 gem5-gpu 공식 링크에서 gem5-gpu를 설치할 수 있음

### 2. Integration with DRAMSim2
gem5-gpu/gem5/ext/dramsim2/DRAMSim2 폴더에 DRAMSim2를 넣고 컴파일
<br>
> HBM을 반영하거나 수정된 DRAMSim2를 통합할 때에는 gem5-gpu/gem5/ext/dramsim2 경로에 SConscript 파일도 수정해야 함에 주의

### 3. Exploiting DRAMSim2
**For CPU**
<br>
shell script 파일에 아래와 같은 옵션 추가<br>
`--mem-type=DRAMSim2`
<br><br>
**For GPU**
<br>
`vi gem5-gpu/gem5-gpu/configs/gpu_protocol/VI_hammer_split.py`

     303                 MemConfig.get("DRAMSim2"), system.gpu.gpu_memory_range,
     304                 i, options.num_dev_dirs, int(math.log(options.num_dev_dirs, 2)),
     305                 options.cacheline_size)

> dev_mem_ctrl이 gem5-gpu에서 GPU만을 담당하는 memory controller이므로 이를 DRAMSim2로 변경해주면 됨<br>
> 위와 같이 수정하고 컴파일 하면 shell script 수정 없이 사용할 수 있음<br>
> CPU와 GPU를 동시에 DRAMSim2로 활용하기 위해서는 별도의 수정이 필요해 보임 (불가능)<br>