## Overview

Latest update is tracked in issue [#12716](https://issues.chromium.org/issues/42202660).
The revectorization pass has been ported from V8’s turbofan compiler to the new turboshaft pipeline. The turboshaft wasm pipeline is in fintch trial and should be enabled by default soon. Before that we need to additional flag to enable turboshaft firstly to evaluate the revectorization performance.

The command line flags are as listed below:
1. Baseline turboshaft:
   _"--turboshaft-wasm --_

2. Enable revectorization:
--experimental-wasm-revectorize

3.	Trace revectorization: 
--trace-wasm-revectorize

## Node


## Chrome