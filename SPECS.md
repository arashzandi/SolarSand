# Technical and Conceptual Specification

## Project

**Solar-Sand Autarky Berlin** (status: 04/2026)

## 1. Core Objectives and Vision

The objective is to build a highly energy-autonomous residential house (75 m2 living area) in Berlin that operates with minimal external energy purchases for heating, electricity, and mobility.

The central component is a sector-coupling system that stores summer solar surpluses in a long-term thermal storage unit (sand battery) for winter use.

## 2. Building Specifications

- **Living area:** 75 m2 (new build, efficiency house standard 40/55)
- **Roof structure:** mono-pitch roof, 12 m x 8 m footprint, 15 degrees south-facing slope
  - **Mounting system:** penetration-free standing seam clamp system on aluminum roofing
- **Basement:** full basement (60 m2), white tank waterproofing, reinforced base slab for high point loads (65 t sand storage)
- **Garage:** solid construction, preconfigured for bidirectional charging (V2H)

## 3. Energy System Components

- **Photovoltaics:** 100 m2 (~21 kWp) with bifacial TOPCon glass-glass modules  
  - Expected annual yield in Berlin: ~18,500 kWh
- **Sand battery (long-term thermal storage):**
  - Volume: 30 m3 quartz sand (approx. 48-50 t)
  - Charging method: electric high-temperature heating rods (power-to-heat)
  - Operating temperature: core up to 500-600 degrees C
  - Heat extraction: air-water heat exchanger (closed air loop in the sand)
- **Heat pump (HP):** air-water heat pump for recovering basement waste heat (buffer zone)  
  - Expected winter COP: 5.0+ due to warm basement air (~25 degrees C)
- **Electrical storage:** 15 kWh LFP home battery for short-term buffering
- **V2H (Vehicle-to-Home):** EV (for example VW ID series or Renault 5, ISO 15118-20) as a mobile 70 kWh storage unit

## 4. Efficiency and Recycling Loops

- **Wastewater heat recovery:** installation of a shower drain pipe heat exchanger (efficiency ~60%) and greywater recycling
- **Appliance integration:** washing machine and dishwasher with hot water connection (avoiding direct electric heating)
- **Thermal recycling:** basement acts as a thermal buffer zone for waste heat from sand tank, sauna, laundry room, and heat-recovery systems

## 5. Assumptions and Economics (Calculation Basis)

- **Space heating demand:** approx. 3,500-4,000 kWh thermal per year (reduced through heat recovery)
- **Total investment:** approx. EUR 445,000 (including house, basement, garage, EV, and technology)
- **Subsidies:** SolarPLUS Berlin (special bonuses for storage/special systems), BEG subsidy for heat pump
- **Payback period:** estimated at approx. 15 years by avoiding electricity, heating, and fuel costs (~EUR 470 savings per month)

## Action Items for the Next Planning Agent

1. Verify required setback distances for the 4.44 m high mono-pitch roof edge under Berlin building regulations.
2. Create the detailed design of the air-water cascade for thermal extraction from the sand core.
3. Configure the energy management system (EMS) with this priority order:  
   house load > home battery > V2H vehicle > sand battery > pool.
4. Obtain structural approval for the base slab at 4 t/m2 point load in the sand tank area.
