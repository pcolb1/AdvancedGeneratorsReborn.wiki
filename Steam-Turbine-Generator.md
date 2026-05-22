The Steam Turbine is a freeform multiblock generator that produces Forge Energy from steam.

It is built from a Steam Turbine Controller and a number of connected machine modules. The final shape is flexible as long as the machine forms a valid connected multiblock and includes the required modules.

## Modules

A Steam Turbine Generator can contain:

* A single Steam Turbine Controller
* 1 to 50 [Turbines](Turbine-Modules)
* Up to 10 [Power Capacitors](Capacitor-Modules)
* Up to 5 [Fluid Intake Valves](Miscellaneous-Modules)
* Up to 6 [Power Output Ports](Energy-Output-Modules)
* Up to 1 [Charging Port](Miscellaneous-Modules)
* Up to 10 [Sensor Modules](Sensor-Module)
* Up to 10 [Control Modules](Redstone-Control-Module)

[Power Capacitors](Capacitor-Modules) increase the machine's internal FE storage. Higher capacitor tiers provide more storage.

These module limits are configurable where exposed in the config, so pack makers can adjust the defaults that are intended for pack-level tuning.

## Controller

![Steam Turbine Controller](images/original/steam_controller.png)

The Steam Turbine Controller is the main block of the machine. Right-clicking the controller opens the machine interface.

The controller validates the connected modules, tracks stored steam and energy, and controls steam consumption, turbine speed, and energy production.

Recipe:

![Steam Turbine Controller Recipe](images/original/rec_steam_ctl.png)

## Interface

The Steam Turbine interface shows the steam tank, internal energy storage, turbine speed, turbine statistics, and machine status.

![Steam Turbine GUI](images/original/steam_turbine_gui.png)

The wrench icon opens the [Output Configuration](Output-Configuration) screen, where output ports can be assigned to compatible machine outputs.

Mouse over the interface icons for more detailed tooltips.

## Steam Consumption

Steam consumption is based on the maximum production rate and the installed turbine tier's steam energy density.

```text
Steam Consumption (mB/t) = Maximum Production (FE/t) / Steam Energy Density (FE/mB)
```

Each turbine tier has its own base production value and steam energy density. The Steam Turbine output coefficient is then applied to determine the final maximum production value for each turbine module.

The current default Steam Turbine output coefficient is 3.0.

## Turbine Speed

The Steam Turbine has spin-up behaviour. Steam is consumed to accelerate the turbine, and actual production depends on the current turbine speed.

At low speed, the turbine produces less than its maximum output. Once running at full speed, it can reach its configured maximum production rate.

The default maximum turbine speed is 5,000 RPM.

If steam flow is reduced or stopped, the turbine slows down and output gradually decreases.

## Mechanics

The Steam Turbine generates FE from steam. Its maximum output is based on the installed turbine modules, the turbine tier values, and the configured Steam Turbine output coefficient.

Actual output depends on the current turbine speed. The turbine can reach full output at the maximum configured RPM.

Default behaviour values are:

| Value | Config field | Default |
|---|---|---:|
| Optional extended tiers | `steamTurbine.extendedTiersEnabled` | Disabled |
| Output coefficient | `steamTurbine.outputFECoefficient` | 3.0 |
| Maximum turbine speed | — | 5,000 RPM |
| Internal steam buffer | — | 16,000 mB |
| Internal energy buffer | — | 100,000 FE |
| Maximum turbines | `steamTurbine.maxTurbines` | 50 |
| Maximum power capacitors | `steamTurbine.maxPowerCapacitors` | 10 |
| Maximum fluid intake valves | — | 5 |
| Maximum power output ports | — | 6 |
| Maximum charging ports | — | 1 |
| Maximum sensor modules | — | 10 |
| Maximum control modules | — | 10 |

Steam energy density values are defined per turbine tier.

## Examples

A Tier 5 turbine has a default maximum output of 2,400 FE/t after the Steam Turbine output coefficient is applied, and a steam energy density of 9.75 FE/mB:

```text
2,400 / 9.75 = ~246.15 mB/t
```

A Steam Turbine with 50 Tier 5 turbines therefore has:

```text
Maximum Production: 120,000 FE/t
Steam Consumption: ~12,307.69 mB/t
```

The following table shows out-of-the-box maximum output for a 50-turbine machine at each turbine tier.

Assumptions:

* The turbine is running at full speed.
* Steam supply is sufficient to sustain full output.
* A maxed Heat Exchanger has 50 Heat Exchanger modules and can produce up to 13,750 mB/t of steam when supplied with enough heat and water.
* Tiers 6, 7, and 8 are optional extended tiers and are disabled by default.

| Turbine Tier | Output per Turbine | Max Machine Output | Steam Energy Density | Steam Required | Max Heat Exchangers Required |
|---|---:|---:|---:|---:|---:|
| Tier 1 Basic | 225 FE/t | 11,250 FE/t | 4 FE/mB | 2,812.5 mB/t | 1 |
| Tier 2 Enhanced | 375 FE/t | 18,750 FE/t | 4.25 FE/mB | 4,411.76 mB/t | 1 |
| Tier 3 Advanced | 600 FE/t | 30,000 FE/t | 4.5 FE/mB | 6,666.67 mB/t | 1 |
| Tier 4 Reinforced | 1,200 FE/t | 60,000 FE/t | 4.85 FE/mB | 12,371.13 mB/t | 1 |
| Tier 5 Composite | 2,400 FE/t | 120,000 FE/t | 9.75 FE/mB | 12,307.69 mB/t | 1 |
| Tier 6 Refined* | 5,100 FE/t | 255,000 FE/t | 10.5 FE/mB | 24,285.71 mB/t | 2 |
| Tier 7 Resonant* | 9,000 FE/t | 450,000 FE/t | 12 FE/mB | 37,500 mB/t | 3 |
| Tier 8 Ultimate* | 15,000 FE/t | 750,000 FE/t | 12.5 FE/mB | 60,000 mB/t | 5 |

\* Tiers 6, 7, and 8 are optional extended tiers. They are not enabled by default.

## Energy Storage Behaviour

The Steam Turbine only consumes steam when it can store or output the generated energy.

If the internal energy buffer is full and there is nowhere for energy to go, steam use pauses instead of wasting steam.

If output is limited by available storage space, actual production and steam usage are reduced to match the amount of energy the machine can accept that tick.

## Automation

The Steam Turbine supports Sensor Modules and Redstone Control Modules.

Sensors can monitor supported machine values such as stored steam, stored power, turbine speed, and generation rate.

Redstone Control Modules can enable or disable machine behaviour based on configured conditions, allowing the Steam Turbine to be integrated into larger automation systems.

## Notes for Pack Makers

The Steam Turbine is configurable. Module limits, turbine output scaling, optional extended tiers, steam energy density values, and turbine behaviour can be adjusted to fit a modpack's power curve.

Default turbine output is scaled by the Steam Turbine output coefficient. The current default coefficient is 3.0.
