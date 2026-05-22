The Gas Turbine is a freeform multiblock generator that produces Forge Energy from supported fluid fuels.

It is built from a Gas Turbine Controller and a number of connected machine modules. The final shape is flexible as long as the machine forms a valid connected multiblock and includes the required modules.

## Modules

A Gas Turbine Generator can contain:

* A single Gas Turbine Controller
* 1 to 50 [Turbines](Turbine-Modules)
* Up to 10 [Fuel Tanks](Miscellaneous-Modules)
* Up to 10 [Power Capacitors](Capacitor-Modules)
* Up to 5 [Fluid Intake Valves](Miscellaneous-Modules)
* Up to 6 [Power Output Ports](Energy-Output-Modules)
* Up to 1 [Charging Port](Miscellaneous-Modules)
* Up to 10 [Sensor Modules](Sensor-Module)
* Up to 10 [Control Modules](Redstone-Control-Module)
* Up to 1 [Tier 1 Efficiency Upgrade Module](Efficiency-Upgrades)
* Up to 1 [Tier 2 Efficiency Upgrade Module](Efficiency-Upgrades)

[Fuel Tanks](Miscellaneous-Modules) increase fuel storage by 16,000 mB each. The controller also has a small internal fuel buffer.

[Power Capacitors](Capacitor-Modules) increase the machine's internal FE storage. Higher capacitor tiers provide more storage.

These module limits are configurable where exposed in the config, so pack makers can adjust the defaults that are intended for pack-level tuning.

## Controller

![Gas Turbine Controller](images/machines/gas-turbine/controller.png)

The Gas Turbine Controller is the main block of the machine. Right-clicking the controller opens the machine interface.

The controller validates the connected modules, tracks stored fuel and energy, and controls fuel consumption and energy production.

Recipe:

![Gas Turbine Controller recipe](images/machines/gas-turbine/turbine_controller.png)

## Interface

The Gas Turbine interface shows the fuel tank, internal energy storage, turbine statistics, and machine status.

![Gas Turbine interface](images/machines/gas-turbine/gas_turbine_gui.png)

The wrench icon opens the [Output Configuration](Output-Configuration) screen, where output ports can be assigned to compatible machine outputs.

Mouse over the interface icons for more detailed tooltips.

## Fuels

Gas Turbine fuels are data-driven liquid fuel recipes. Fuel values are measured in FE per mB.

Default fuels include:

| Fuel | Value |
|---|---:|
| Syngas | 1,000 FE/mB |
| Immersive Engineering Biodiesel | 1,024 FE/mB |

Additional fuels can be added by datapack or modpack configuration using liquid fuel recipes.

## Fuel Consumption

Fuel consumption is based on the current production rate, the fuel value, and installed [Efficiency Upgrades](Efficiency-Upgrades).

```text
Fuel Consumption (mB/t) = Production (FE/t) / Fuel Value (FE/mB) / Fuel Efficiency
```

Fuel efficiency defaults to 100%.

| Upgrade State | Fuel Efficiency |
|---|---:|
| No Efficiency Upgrade | 100% |
| Tier 1 Efficiency Upgrade | 140% |
| Tier 1 + Tier 2 Efficiency Upgrades | 200% |

The Tier 2 Efficiency Upgrade requires the Tier 1 Efficiency Upgrade to be installed as well.

## Mechanics

The Gas Turbine generates FE from liquid fuel recipes. Its maximum output is based on the installed turbine modules, the turbine tier values, and the configured Gas Turbine output coefficient.

Default behaviour values are:

| Value | Config field | Default |
|---|---|---:|
| Optional extended tiers | `gasTurbine.extendedTiersEnabled` | Disabled |
| Output coefficient | `gasTurbine.outputFECoefficient` | 3.0 |
| Base fuel efficiency | — | 100% |
| Tier 1 fuel efficiency | `gasTurbine.fuelEfficiencyTier1` | 140% |
| Tier 1 + Tier 2 fuel efficiency | `gasTurbine.fuelEfficiencyTier2` | 200% |
| Fuel tank capacity | `gasTurbine.fuelTankCapacity` | 16,000 mB |
| Internal fuel buffer | — | 1,000 mB |
| Internal energy buffer | — | 100,000 FE |
| Maximum turbines | `gasTurbine.maxTurbines` | 50 |
| Maximum fuel tanks | `gasTurbine.maxFuelTanks` | 10 |
| Maximum power capacitors | `gasTurbine.maxPowerCapacitors` | 10 |
| Maximum fluid intake valves | — | 5 |
| Maximum power output ports | — | 6 |
| Maximum charging ports | — | 1 |
| Maximum sensor modules | — | 10 |
| Maximum control modules | — | 10 |

Liquid fuel values are data-driven recipes rather than hard-coded machine values.

## Examples

A Gas Turbine producing 150,000 FE/t from Syngas with both efficiency upgrades installed consumes:

```text
150,000 / 1,000 / 2.0 = 75 mB/t
```

So the machine would consume 75 mB/t of Syngas while producing 150,000 FE/t.

The following table shows out-of-the-box maximum output for a 50-turbine machine at each turbine tier.

Assumptions:

* Syngas is used as the fuel.
* Both Efficiency Upgrade Modules are installed.
* A maxed Syngas Producer has 25 Mixing Chambers and produces 85 mB/t of Syngas.
* Tiers 6, 7, and 8 are optional extended tiers and are disabled by default.

| Turbine Tier | Output per Turbine | Max Machine Output | Syngas Required | Max Syngas Producers Required |
|---|---:|---:|---:|---:|
| Tier 1 Basic | 300 FE/t | 15,000 FE/t | 7.5 mB/t | 1 |
| Tier 2 Enhanced | 450 FE/t | 22,500 FE/t | 11.25 mB/t | 1 |
| Tier 3 Advanced | 750 FE/t | 37,500 FE/t | 18.75 mB/t | 1 |
| Tier 4 Reinforced | 1,500 FE/t | 75,000 FE/t | 37.5 mB/t | 1 |
| Tier 5 Composite | 3,000 FE/t | 150,000 FE/t | 75 mB/t | 1 |
| Tier 6 Refined* | 5,100 FE/t | 255,000 FE/t | 127.5 mB/t | 2 |
| Tier 7 Resonant* | 10,050 FE/t | 502,500 FE/t | 251.25 mB/t | 3 |
| Tier 8 Ultimate* | 20,010 FE/t | 1,000,500 FE/t | 500.25 mB/t | 6 |

\* Tiers 6, 7, and 8 are optional extended tiers. They are not enabled by default.

## Energy Storage Behaviour

The Gas Turbine only burns fuel when it can store or output the generated energy.

If the internal energy buffer is full and there is nowhere for energy to go, fuel use pauses instead of wasting fuel.

If output is limited by available storage space, actual production and fuel usage are reduced to match the amount of energy the machine can accept that tick.

## Automation

The Gas Turbine supports Sensor Modules and Redstone Control Modules.

Sensors can monitor supported machine values such as stored fuel, stored power, and generation rate.

Redstone Control Modules can enable or disable machine behaviour based on configured conditions, allowing the Gas Turbine to be integrated into larger automation systems.

## Notes for Pack Makers

The Gas Turbine is configurable. Module limits, turbine output scaling, fuel efficiency values, optional extended tiers, and liquid fuel recipes can be adjusted to fit a modpack's power curve.

Default turbine output is scaled by the Gas Turbine output coefficient. The current default coefficient is 3.0.
