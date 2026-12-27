# References — LAB 36 HVAC & Refrigeration Engineering Lab

- Magnus formula for saturation vapour pressure over water, pws ≈ 0.61094·exp(17.625T/(T+243.04)) kPa (over ice below 0 °C: 21.875/265.5 coefficients), and its inverse for dew point. Labelled approximation, not exact psychrometric tables.
- Stull, R. (2011). "Wet-Bulb Temperature from Relative Humidity and Air Temperature." *Journal of Applied Meteorology and Climatology* 50(11). — Empirical wet-bulb fit, approximately valid −20..50 °C and RH 5–99%; labelled approximate on the page.
- ASHRAE concepts used in labelled simplified form only: humidity ratio W = 0.621945·pw/(P−pw), enthalpy h = 1.006T + W(2501+1.86T), SHGC solar gain, steady-state U·A·ΔT load, and counterflow LMTD. This lab is **not** ASHRAE- or code-compliant; the load model is not CLTD/RTS and there is no hourly simulation.
- Carnot refrigeration COP = Tevap,K/(Tcond,K−Tevap,K) with actual COP = ηII × Carnot COP (second-law efficiency entered by the user) — a generic cycle model with no refrigerant properties, pressures or compressor maps; superheat/subcooling are display-only.
- Haaland, S.E. (1983). "Simple and Explicit Formulas for the Friction Factor in Turbulent Pipe Flow." *Journal of Fluids Engineering* 105. — Darcy–Weisbach friction factor for duct and pipe pressure drops (laminar f=64/Re below Re 2300).
- Fan affinity laws: flow ∝ speed, pressure ∝ speed², power ∝ speed³, at constant density and system curve.
- Annual energy = load × hours × load factor; electricity = thermal/COP; simple payback without discounting. CO₂ factor and tariff are user inputs; the default CO₂ factor is an editable educational value, not an official grid factor.

Developer: MURTAZA — المطور مرتضى / Developer Mortada.
