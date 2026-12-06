# NHSPICE educational model catalog 1.0.1

This profile retains the seven educational models from 1.0.0 and adds a
logic-level XSPICE AND model with a 6 ns gate propagation delay. The two ADC
inputs translate 0 V and 5 V source waveforms to digital events. The DAC
translates the gate output to 0 V, 2.5 V or 5 V. Bridge timing and intermediate
unknowns remain observable in native event output.

The profile is selected by its exact catalog and binding SHA-256 digests.
The original seven CSEP slots stay stable. The additional AND uses slot 9.
Slot 8 remains reserved for the separately selected CIDER numerical profile.
