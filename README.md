# Solar PV sizing calculator

A single-file web calculator for sizing an off-grid solar PV system. Enter the load, the sun and the losses, and it returns the array size, the number of panels, the inverter and the battery bank, with every formula shown on the page.

Live: https://mokamelelzayat9-cmyk.github.io/solar-pv-sizing-calculator/

Open `index.html` in any browser, or use the live link. No build step, no dependencies, nothing is sent anywhere: all the arithmetic runs in the page.

## Inputs

**Load**
- Appliance list: name, watts, quantity and hours per day for each appliance, added and removed as rows. The page totals them into kWh/day and connected kW.
- Daily kWh: the daily consumption directly, for example monthly kWh from an electricity bill divided by 30.
- Simultaneous use (%): the share of the connected load that runs at the same time. It sets the peak load when there is no override.
- Peak load override (optional, kW): a measured or known peak that replaces the calculated one.

**Sun and losses**
- Peak sun hours (h/day): typically about 5 to 6.5 in Egypt; use the worst-month value for an off-grid system.
- System losses (%): dust, heat, wiring, MPPT, inverter and battery losses, commonly 20 to 30%.
- Panel size (Wp): the rated power of one module.

**Inverter and battery**
- Inverter safety margin (%): added on top of the peak load.
- Load used without sun (%): the share of the daily kWh the battery has to supply.
- Days of autonomy.
- Depth of discharge (%): about 80 to 90 for LiFePO4, about 50 for lead-acid.
- Battery round-trip efficiency (%): about 95 for LiFePO4, 80 to 85 for lead-acid.
- Battery bank voltage (V).
- One battery module (kWh): the nominal energy of a single module, for example 5.12 kWh for a 48 V 100 Ah unit.

## Outputs

- **Solar array**: the installed kWp after rounding up to whole panels, and the kWp actually needed before rounding.
- **Panels**: the panel count and the PV charge current in amps at the bank voltage, which is the number to size the MPPT against.
- **Inverter**: the next standard size above the peak load plus the safety margin.
- **Battery**: the nominal battery energy in kWh, the capacity in Ah at the bank voltage, the number of modules, and the usable energy.

The page also prints a plain-text summary of the result that can be copied into a quote or a message.

## Formulas

```
Array kWp   = daily kWh ÷ (sun hours × (1 − losses))
Panels      = array kWp × 1000 ÷ panel Wp, rounded up
Inverter    = peak load × (1 + margin), next standard size
Battery kWh = daily kWh × share without sun × days ÷ efficiency ÷ depth of discharge
Battery Ah  = battery kWh × 1000 ÷ bank voltage
```

Peak load in the appliance-list mode is `connected kW × simultaneous use %`, or the override when one is entered. In the daily-kWh mode it is `daily kWh ÷ 4`, or the override.

Standard inverter sizes the calculator rounds up to, in kW: 0.5, 1, 1.5, 2, 3, 3.5, 4, 5, 6, 8, 10, 12, 15, 20, 30, 50.

The PV charge current is `installed kWp × 1000 ÷ bank voltage`, a first approximation that ignores MPPT input limits and temperature derating.

## Scope and limits

This is a first-pass sizing tool. It does not check panel voltage and current against the MPPT window, cable sizing and voltage drop, roof area, tilt and shading, or local code. Check those before quoting a system.

The defaults are typical assumptions, not site measurements.

## Author

Mohamed Kamel Elzayat — renewable energy engineer, solar PV design.
