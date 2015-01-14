## GeNN comments and discussion

### Profiling with nvprof


### 14 Jan 2015: Using the timing profile function in GeNN

This is demonstrated in the MBody1 project. Changes need to be made to both the model definition in MBody1.cc (model.setTiming(TRUE);) and the classol_sim.h header file (#define TIMING) to switch this on.

The GeNN provided part of timing is that the variables neuron_tme etc. are at all times filled with the accurate cumulative time spent in the neuron kernel etc. What is done with it (e.g. it's written to a file in the MBody1 example) is user choice.
At the moment (14-01-2014) the timing only works correctly in the development branch.