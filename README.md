# SteelCalc Pro — AISC 360-22 Structural Steel Member Designer

A 100% self-contained, zero-dependency, offline-ready structural engineering design tool implementing **AISC 360-22** (LRFD & ASD) in both **US Customary** and **SI Metric** units.

## Features
- **10 Shape Families** (standard AISC catalog + Custom dimensions): W, WT, C/MC, L (Single Angle), HSS Rectangular/Square, HSS Round/Pipe, Plate/Flat Bar, S-Beam, 2L (Double Angle), and Built-Up Welded Plate Girders.
- **4 Member Modes**: Beam (flexure, shear, built-in span load analysis with V/M/Δ diagrams & auto $C_b$), Column (E3/E4 flexural/torsional/flexural-torsional buckling + E7 slender area reduction), Beam-Column (H1-1a/b interaction + $B_1$ amplification + P-M curve), and Tension Member (D2 yielding & net section rupture).
- **Auto-Size Optimizer**: Ranks lightest passing sections in the selected family or across all 10 families.
- **Built-in Light & Dark Mode**, printable/copyable Calculation Sheet, and **zero external dependencies**.

## Usage

### Option 1: Run Offline (Single File)
Double-click `steelcalc_pro_offline.html` (or `index.html`) in any modern browser on Windows, macOS, or Linux. No internet connection or server required.

### Option 2: Host on GitHub Pages / Netlify (Installable PWA)
1. Push this folder to a GitHub repository (or drag-and-drop it into Netlify Drop).
2. In GitHub, go to **Settings → Pages** and deploy from the `main` branch (`/ (root)`).
3. Open your live URL and click **Install App** (desktop Chrome/Edge) or **Add to Home Screen** (iOS/Android) to install it as an offline-capable app.
