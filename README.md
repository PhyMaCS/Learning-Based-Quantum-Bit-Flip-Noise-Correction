# Learning-Based Quantum Bit-Flip Noise Correction

First-year exploration of a 3-qubit bit-flip repetition/correction circuit and parameter fitting in `Quantum_Bit_Flip_Noise_Correction.ipynb`.

## What This Is
- A beginner notebook exploring bit-flip errors, syndrome measurement on ancilla qubits, conditional `X` recovery (`if_test`), and a PyTorch parameter fit (`pr_est`) in Qiskit Aer
- Used `AerSimulator` rather than `StatevectorSampler` because mid-circuit syndrome measurements and conditional recovery are needed here, which `StatevectorSampler` does not support
- Less AI-reliant on the fitting/ML part than the earlier Ising notebook—most of the fitting setup was written by me, with only light syntax/edge-case checks

![Bit-flip survival fit](c.png)
*Survival rate across the sweep and fitted parameter curve from `Quantum_Bit_Flip_Noise_Correction.ipynb`
## Limitations and Caveats
-Treat the fitted pr value and survival curves as rough prototypes, not fault-tolerant error-correction results

-Shot/trial conventions in the notebook (e.g., shots=1 per transpiled circuit across n Monte Carlo samples) still need careful verification

## Future Work
-Scale the code from a 3-qubit logical block to a 5-qubit code with its corresponding ancilla qubits, syndrome parity checks, and updated decoding/recovery logic

-Test realistic qiskit_aer noise models (depolarizing, readout error, and phase damping) instead of only manual bit-flip checks

-Clean up shot-sampling/transpilation overhead and run multi-seed checks on the parameter fit
