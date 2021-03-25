### Dependencies
* sbt
* chisel3 (uploaded by sbt automatically)

Run the following commands to clone the repository and get started:

```
git clone git@github.com:anabutko/open2c.git
cd open2c  
```

How to compile the code:

```
sbt compile
```

### Test and Debug
Open2C contains three levels of testers: 
1. Modules (`package modules`): testers for individual modules from the building block library.
2. Protocols (`package protocols`): testers for protocols in the form of coherency controllers.
3. Systems (`package systems`): testers for systems that contains multiple controllers connected together.

#### Modules

Existing module testers: data array, directory memory, directory table, stall table, tag array, TBE, TreeLRU replacement policy.

```
sbt -mem 8192 "testOnly modules.TestDataArray"
```

```
sbt -mem 8192 "testOnly modules.LoadMemoryFromFileSpec"
```

```
sbt -mem 8192 "testOnly modules.TestDirTable"
```

```
sbt -mem 8192 "testOnly modules.TestStallTable"
```

```
sbt -mem 8192 "testOnly modules.TestTagArrayWrap"
```

```
sbt -mem 8192 "testOnly modules.TestTBE"
```

```
sbt -mem 8192 "testOnly modules.TestTreeLRU"
```

#### Protocols

Existing protocol testers: L1 controller, L2 controller, Directory controller.

```
sbt -mem 8192 "testOnly protocols.TestL1Cntrl"
```

```
sbt -mem 8192 "testOnly protocols.TestL2Cntrl"
```

```
sbt -mem 8192 "testOnly protocols.TestDirCntrl"
```