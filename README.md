# Solar-PV-Partial-Shading-
Standard solar systems fail when a single leaf or cloud covers a panel. This project simulates a multi-string PV array under Partial Shading Conditions (PSC). It explores the complex P-V and I-V characteristics that arise when different modules receive unequal solar irradiance.

🛠️ Detailed System Configuration 
PV Array Architecture: Configured with parallel strings and series-connected modules per string.
Environmental Inputs: Dual-input Constant Blocks for dynamic Irradiation (1000, 300, 600 W/m^2) and Temperature (25'c)
Bypass Diodes: Critical protection circuitry used to prevent "hotspot" damage during shading.Power Conversion: 
Boost Converter: Utilizes an IGBT/MOSFET switching device to regulate output.Gate Driver: Controlled via a GoTo/From tag system for clean, non-linear pulse delivery.
Solver Settings: Optimized using Powergui with a discrete solver at 10e-5 for high precision.

📈 What the Scopes Are Showing
The scope images reveal the Multiple Local Maxima problem:
Top Trace: Increasing voltage ramp.
Middle Trace: Step-down current behavior as different modules reach their limits.
Bottom Trace (The "Aha!" Moment): A Power curve with multiple peaks. This proves why standard MPPT fails—it gets stuck on a small peak instead of finding the highest one.
