# ThermoProcessCalc

Thermodynamic process calculator for ideal gases (desktop program for Windows, macOS and Linux).

Part of the **ThermoCalc** family of thermodynamic calculators by Josip Labetic: process calculator, ideal-gas cycles ([ThermoCycleCalc](../../../ThermoCycleCalc)), Rankine ([ThermoRankineCalc](../../../ThermoRankineCalc)) and refrigeration ([ThermoRefrigCalc](../../../ThermoRefrigCalc)). A browser version of this calculator is in the ThermoCalc web app: https://YOUR-APP-NAME.streamlit.app (replace with your address).

## Download

Windows users do not need Python: download `ThermoProcessCalc_v2.5.exe` from the [latest release](../../releases/latest) and run it. The file is not signed, so Windows may show a warning on the first start (More info, then Run anyway).

## Features

- Processes: **adiabatic** (reversible and non-reversible), **polytropic**, **isothermal**, **isobaric** and **isochoric**.
- Any ideal gas of the PYroMat database (air, N2, O2, H2, He, CO2, CH4, ... hundreds of species), with temperature-dependent cp and cv. A gas list with search is under Gas > Gas names.
- Gas data after "Load gas properties": R, molar mass M, cp, cv, gamma at 300 K and the exponent n of the process.
- Initial state from any values that fix p V = m R T: p1, T1, V1, the mass m or the specific volume v1. If only p1 and T1 are given, the results are per 1 kg.
- Final state from exactly one of p2, T2, V2, the specific volume v2 or the **compression ratio** V1/V2.
- Results: work, heat, internal energy, enthalpy and entropy change, compression and pressure ratio, specific energies, and the **steady-flow (shaft) work** w_s = -integral(v dp).
- **Power output** from a mass flow (steady-flow machine or piston) or from a process time.
- Small simplified p-V and T-s diagrams after loading the gas; full-size p-V, T-V, p-T and T-s diagrams with overlay of other polytropic exponents. Save as PNG, JPEG, PDF or SVG.
- Unit converter and export of all results to CSV.

## Example

Air (`ig.air`), adiabatic, reversible. Enter p1 = 1 bar, T1 = 300 K, compression ratio 8 and a mass flow of 1 kg/s, everything else empty. The final temperature is about 690 K, and the compressor needs about 390 kW (negative power output).

## Run from source

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python ThermoProcessCalc_v2.5.py
```

On macOS and Linux activate with `source .venv/bin/activate`. Tkinter must be available (it is part of the standard Python installer for Windows and macOS).

## Build the Windows executable

Locally:

```
pip install -r requirements-dev.txt
python build_exe.py
```

The file `dist/ThermoProcessCalc_v2.5.exe` is created.

With GitHub Actions: open the **Actions** tab and run **Build Windows executable**, or push a tag. The executable is attached to the release of that tag:

```
git tag v2.5
git push origin v2.5
```

When the program file is renamed (new version number), change `PROGRAM` and `EXE_NAME` in `build_exe.py`.

## Tests

```
pip install -r requirements-dev.txt
pytest
```

Most tests use a simple stand-in gas, so they check the logic of the solver, the diagrams and the exports. The tests in `tests/test_real_pyromat.py` use the real PYroMat library.

## Limits

- Ideal gases only: no real-gas effects, no mixtures of different species.
- Energy changes use the average cp and cv of the two states.
- For a non-reversible adiabatic process the heat is set to zero and the work is calculated from the polytropic exponent entered by the user.
- Kinetic and potential energy are neglected in the steady-flow work.

The results are engineering estimates. Check important results against another source.

## Credits and licence

Author: Josip Labetic. Developed with the assistance of Perplexity AI.

Gas properties: [PYroMat](http://pyromat.org). Diagrams: Matplotlib. Interface: Tkinter.

PYroMat is released under the GNU GPL version 3, and the executable contains it. This program is therefore released under the **GNU General Public License v3.0**, see `LICENSE`.

## Changelog

## v2.5
- Mass, specific volume and compression ratio as inputs; missing initial values are calculated.
- Steady-flow shaft work and power output (mass flow or process time).
- cp and cv shown after loading the gas.

## v2.4
- Small simplified p-V and T-s diagrams after "Load gas properties".

## v2.3
- Previous version of the process calculator (repository then named ThermoCalc).
