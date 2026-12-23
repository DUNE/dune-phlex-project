# Units (CLHEP)

Status: **adopted**. DUNE CRAB ratified version 2 of the units policy, by Brett Viren (BNL) and Gavin S. Davies (University of Mississippi), on 19 November 2026.

The rules are on the [DUNE Software Policies site](https://dune.github.io/software-policies/units/), which also links to the full text. This page is a short introduction.

## The idea in brief

All DUNE code and configuration written for Phlex uses the CLHEP system of units, as Geant4, Gaudi and the Wire-Cell Toolkit already do. Multiply by a unit when a number a person wrote enters the code, and divide by one when a number leaves for a person:

```cpp
double energy = 1*units::GeV;
```

```python
drift_speed = 1.6*units.mm/units.us
```

This removes ambiguity about what a stored number means. It also creates a "units firewall" between DUNE code and external packages, LArSoft first of all, that use other base units.

Phlex itself says nothing about units, so the convention comes from DUNE. The supported implementation is Brett Viren's three packages, which the policy moves to [NuSoftHEP](https://github.com/NuSoftHEP):

- [hep-units](https://github.com/brettviren/hep-units): the CLHEP system of units for C++, Python and Jsonnet;
- [boost-config](https://github.com/brettviren/boost-config): configuration loading;
- [hep-config](https://github.com/brettviren/hep-config): configuration that accepts unit strings such as `"100 * MeV"`, so JSON, YAML and FHiCL files can carry units too.

Last verified: 2026-12-23.
