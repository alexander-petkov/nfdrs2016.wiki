**How to compile the SWIG module for Python:**

SWIG 4 or newer is required.  

```bash
swig -python -py3 -c++ nfdrs.i
g++ -fPIC -I /usr/include/python3.8 \
   -c deadfuelmoisture.cpp livefuelmoisture.cpp \
   DFMCalcState.cpp LFMCalcState.cpp \
   NFDR2016CalcState.cpp nfdrs2016.cpp \
   station.cpp utctime.cpp nfdrs_wrap.cxx
g++ -shared *.o -o _nfdrs.so -lgomp
```

**Example usage to test functions:**

```python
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