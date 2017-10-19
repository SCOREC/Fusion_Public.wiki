
## Problem

Most SimModSuite errors will show in terminal below.
```
terminate called after throwing an instance of 'SimError*'
```

Then, please find `xgc_sim.log` and see the last error messages.
```
Warning: Communications error with license server (-17)
Connection refused at server (-111): geomsim_core
```

## Solution

**rlmutil**
Under /usr/pppl/Simmetrix directory, there is a file 'rlmutil', which is a tool to examine the SimModSuite license server.