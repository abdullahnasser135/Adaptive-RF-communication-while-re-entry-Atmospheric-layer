# Adaptive RF Communication Through Plasma

Python simulation of an adaptive RF carrier during atmospheric re-entry, with a cold collisional-plasma (Drude) propagation model.

## Presentation-aligned scenario

The supplied presentation is retained unchanged. The notebook was updated to use its scenario values:

- Simulation window: 0-120 s
- Target peak electron density: 8.8e18 m^-3
- Fixed carrier: 12 GHz
- Adaptive transmitter range: 2-30 GHz
- Adaptive safety margin: 1 GHz above the modeled plasma cutoff

`Adaptive RF Communication During Re-entry.pdf` is the original presentation, included unchanged as the project reference.

`TARGET_PEAK_NE` is a calibration target, not a measured value. The notebook solves the trajectory/electron-density ODE repeatedly to calibrate the representative ionization-source coefficient (`Q0`) to that target. It then evaluates cutoff frequency, collisional attenuation, fixed-carrier blackout, and adaptive tracking.

## Run

```bash
python -m pip install -r requirements.txt
jupyter notebook "Adaptive RF Communication Through Plasma.ipynb"
```

Run all cells from top to bottom. The notebook intentionally ships without stored outputs, so every figure and reported result is generated from the calibrated scenario at execution time.

## Model note

This is an engineering demonstration model. Its vehicle parameters, collision frequency, sheath thickness, and ionization/recombination inputs are representative assumptions and should be replaced with validated mission data before operational use.

