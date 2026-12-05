# NHSPICE educational model package 1.0.0

This first-party catalog provides functional teaching models for a DIP-14
74HC08-compatible AND package, a generic LED, a clock, a logic switch and
passive R, L and C. The package uses the native ngspice diode, voltage source,
switch, RLC and XSPICE ADC, AND and DAC model types. The HC08 delay and diode
parameters are illustrative. This package carries no vendor model data.

The package identity is the SHA-256 of the exact `catalog.json` bytes. Supply
that hash and a separate SHA-256 for `bindings.json` through trusted selection.
Each catalog entry pins the component revision, variant, subcircuit, file digest
and port mapping. Capacitor and inductor entries are available to the native
engine and await Hardware compiler support.

Native subcircuit order follows the declared `.subckt` line. The HC08 uses
standard pin numbers in physical order. LED order is anode and cathode.
Clock and switch order is output and reference, with the reference supplied
by the compiler. Passives use first and second. The shipped defaults are
for synthetic education fixtures. The HC08 model uses finite ADC, AND and DAC
delays and an illustrative power threshold. Logic unknown maps to midrail
while powered. An unpowered output is disconnected by a finite off-state
resistance. The surrounding circuit determines its voltage.

The future runtime must bind the verified bytes to a trusted compiled deck,
allow only required model types, and load the selected XSPICE artifact by exact
identity. Keep arbitrary netlist paths and code model kinds outside that
boundary. The package does not itself confer redistribution or cutover approval.