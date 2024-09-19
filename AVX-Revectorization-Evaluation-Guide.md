## Overview

Latest update is tracked in issue [#12716](https://issues.chromium.org/issues/42202660).
The revectorization pass has been ported from V8’s turbofan compiler to the new turboshaft pipeline. The turboshaft wasm pipeline is in fintch trial and should be enabled by default soon. Before that we need to additional flag to enable turboshaft firstly to evaluate the revectorization performance.

The command line flags are as listed below:
1. Baseline turboshaft:
   _"--turboshaft-wasm --turboshaft-wasm-instruction-selection-staged"_

2. Enable revectorization:
   _"--experimental-wasm-revectorize"_

3. Trace revectorization: 
   _"--trace-wasm-revectorize"_

## Node
To enable wasm revectorization with node, please make sure to include below PR to update the build config files: 
https://github.com/nodejs/node/pull/54896
(This PR is approved and should be merged in a couple of days)

### Default mode
* Baseline
> $ node --turboshaft-wasm --turboshaft-wasm-instruction-selection-staged
* Revec
> $ node --turboshaft-wasm --turboshaft-wasm-instruction-selection-staged --experimental-wasm-revectorize

### Test with turboshaft compiler only
By default v8 enables lazy compilation and liftoff baseline compilation before tiering up to turbofan/turboshaft for advanced optimization. The AVX revectorization phase is enabled in Turboshaft. If the test only runs a few times, it may not get the chance to enter Turboshaft phase and get optimized to AVX-256.

* Baseline
> $ node --turboshaft-wasm --turboshaft-wasm-instruction-selection-staged --no-liftoff --no-wasm_lazy_compilation
* Revec
> $ node --turboshaft-wasm --turboshaft-wasm-instruction-selection-staged --no-liftoff --no-wasm_lazy_compilation --experimental-wasm-revectorize

### Trace revec
By default concurrent compilation is enabled which will make the output message mixed for different function units. It is recommended to disable concurrent compilation when trace for revectorization.
> $ node --turboshaft-wasm --turboshaft-wasm-instruction-selection-staged --experimental-wasm-revectorize --wasm-num-compilation-tasks=1

## Chrome
