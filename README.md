# snspd-recovery-aware-estimation
Code and simulated data for recovery-aware estimation of photon flux and detection time from SNSPD time tags, with bias-drift and calibration-error tests.
Overview

A superconducting nanowire single-photon detector (SNSPD) recovers gradually after each detection, because its bias current recharges through the kinetic inductance. At high count rates, this lowers the detected rate and shifts the recorded arrival times.

This code estimates two quantities from a single stream of time tags:

a photon flux that changes with time
the corrected detection times

The estimator combines a calibrated recovery law, a latency correction with memory of all earlier pulses, and an adaptive Gamma update of the flux.

Main results

Step illumination, mean of 60 simulated records, 500 ns windows:


The proposed method does not have the lowest flux error in every case. Soft recovery is better for rapid bursts and for windows of 1 µs or longer. A fixed discount is better for a slow ramp.

Installation

Tested with Python 3.13.

bash
git clone https://github.com/YOUR-USERNAME/snspd-recovery-aware-estimation.git
cd snspd-recovery-aware-estimation
pip install -r requirements.txt
Usage

To redraw all figures from the supplied data:

bash
python make_figures.py

To reproduce everything from the start, run the scripts in this order from the repository folder:

bash
python simulate.py
python extension.py
python exposure_bounds.py
python device_recovery.py
python make_figures.py
python stats.py

The full sequence takes about 2 minutes on a standard computer. The scripts overwrite the supplied CSV and JSON files. Random seeds are fixed, so the results are the same apart from floating-point rounding.

Scripts
File	Purpose
simulate.py	Detector model, estimators, calibration, benchmark, parameter sweeps, constant-flux check
extension.py	Interval expansion factors, coverage test, grid of illumination and calibration error
exposure_bounds.py	Numerical check of the exposure and flux bounds
device_recovery.py	Current-dependent recovery, bias-current drift, plateau errors, step response
make_figures.py	Draws Figures 1–17 and S1–S3 as PNG and PDF in figures/
stats.py	Prints the statistics quoted in the manuscript
Data files
File	Content	Used in
calibration.json	Fitted detector and latency parameters	Table 4
calibration_recovery.csv	Simulated pump–probe data	Fig. 5(a)
calibration_timing.csv	Timing calibration, 65,721 tags	Figs. 5(b), 5(c), 6
gap_hazard.csv	Recovery law from gap statistics	Fig. 6(b)
stationary.csv, stationary_mc.csv	Renewal prediction and simulation at constant flux	Fig. 7
trace.csv, event_trace.csv	One example record	Figs. 3, 8, 11(a), 11(b)
main.csv	Benchmark: 150 records and 9 methods	Figs. 9, 12; Tables 5, 6
plateau.csv, step_response.csv	Steady-state error and response to steps	Fig. 10
sweeps.csv	58 one-parameter settings	Figs. 11(c), 13, 15, S2, S3
device_law.csv, device_bias.csv	Recovery from the current model	Fig. 2
device_records.csv	Bias-current drift test	Fig. 14; Table 7
interaction.csv	Grid of illumination and calibration error	Fig. 16
interval_calibration.json, interval_test.csv	Interval factors and coverage	Fig. 17; Table 8
bounds.csv	Check of the exposure and flux bounds	Fig. S1

Units: in the benchmark and sweep files, flux errors are in Mphotons/s, timing errors are in ps, and normalized values and coverage are fractions. Inside the scripts, time is in ns and flux is in photons/ns.

Limitations
The parameter values are representative and are not fitted to a specific device.
The comparison methods are simplified implementations and do not reproduce published procedures in full.
The current model is a lumped circuit. It does not include latching, hot-spot dynamics, or temperature changes.
Citation

If you use this code or data, please cite the manuscript. The journal reference and DOI will be added after publication.


}
License

Released under the MIT License. See LICENSE.

