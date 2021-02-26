**How to compile the SWIG module for Python:**

```/bin/bash
swig -python -c++ nfdrs.i
g++ -fPIC -I /usr/include/python3.8 -c deadfuelmoisture.cpp \ 
   livefuelmoisture.cpp DFMCalcState.cpp LFMCalcState.cpp \
   NFDR2016CalcState.cpp nfdrs2016.cpp nfdrs_wrap.cxx
g++ -fPIC -I /usr/include/python3.8 -c deadfuelmoisture.cpp nfdrs_wrap.cxx
g++ -shared *.o -o _nfdrs.so -lgomp
```

**Example usage to test functions:**

```/bin/bash
python3
>>> import nfdrs
>>> nf= nfdrs.DeadFuelMoisture_createDeadFuelMoisture1()
>>> nf.update(1,1,1,1,1)
True
>>> nf.medianRadialMoisture()
0.5606049792805294
>>> nf.setAdsorptionRate(0.4)
>>> nf.diffusivitySteps()
25
>>> nf.deriveStickNodes(0.3)
11
```