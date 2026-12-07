# Capacitor Size Calculator

Worked examples for sizing capacitors: power-factor correction (kVAR) and motor-run capacitors (µF). All figures use the formulas from the free tool below.

Free tool: https://theyieldgrid.com/capacitor-size-calculator/

## 1. Power-factor correction (kVAR to µF)

Formula: C = P × [tan(arccos(PF1)) − tan(arccos(PF2))]

Worked example — a 10 kW load, power factor 0.75 corrected to 0.95:

- tan(arccos 0.75) = 0.8819
- tan(arccos 0.95) = 0.3287
- C = 10 × (0.8819 − 0.3287) = 5.53 kVAR

At 230 V / 50 Hz, single phase: C = 5530 / (2π × 50 × 230²) ≈ 333 µF.

## 2. Motor-run capacitor (µF)

Formula: C = (I × 10⁶) / (2πfV), where I is the measured auxiliary-winding current.

Worked example — auxiliary current 2.5 A at 230 V / 50 Hz:

- C = 2,500,000 / (2π × 50 × 230) ≈ 34.6 µF

## Try it

Run your own values through the calculator for the exact figure:

https://theyieldgrid.com/capacitor-size-calculator/
