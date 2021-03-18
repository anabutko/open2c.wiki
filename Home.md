# Open Cache Coherency (Open2C)

### Abstract

Coherent cache memory has been indispensable in multi-core architectures for many decades. Being managed by hardware, the cache subsystem facilitates multi-core system programming and allows developers to focus on other crucial aspects of parallel system performance. However, due to the extensive protocol-related traffic and lack of explicit data movement management, cache memory scalability is a big concern. Moreover, the complexity of coherence protocols makes it very hard to evaluate cache memory hierarchy using the existing tools, and inhibits our ability to make significant advances in the future. In response to the challenges, Open Cache Coherence (Open2C) generator demonstrates a novel methodology for architecture exploration of cache coherence mechanisms. 

Open2C is written in chisel. It includes a modular library of the basic building blocks, such as coherency controllers, miss registers, TAG arrays, replacement policy unit, etc. The generated memory system can be simulated using existing Chisel-based simulation tools or be compiled into the RTL and placed on FPGA for much faster cycle-accurate emulation of the model, and can be run through hardware synthesis to create accurate timing and area models for real ASIC designs. 

The baseline system is a 2-level MESI with shared L2 cache. The implementation is based on the [MESI Two Level](https://www.gem5.org/documentation/general_docs/ruby/MESI_Two_Level/) model from gem5 Ruby Memory sub-system.

### Workflow structure

<img src="https://github.com/anabutko/open2c/blob/main/images/open2c-flow.png" width="833" height="270">

### Authors

[Anastasiia Butko](https://crd.lbl.gov/departments/computer-science/computer-architecture-group/staff/anastasiia-butko/) (Lawrence Berkeley National Laboratory), Albert Chen (University of Berkeley, CA), [Farzad Fatollahi-Fard](http://lbl.neofarz.com), David Donofrio, John Shalf (Lawrence Berkeley National Laboratory)

### License
TODO

