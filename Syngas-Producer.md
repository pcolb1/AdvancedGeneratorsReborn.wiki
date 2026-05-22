The Syngas Producer is a freeform multiblock machine that converts solid carbon sources and steam into [Syngas](Syngas).

It is built from a Syngas Producer Controller and a number of connected machine modules. The final shape is flexible as long as the machine forms a valid connected multiblock and includes all required modules.

Syngas can be used as a fluid fuel for the [Gas Turbine Generator](Gas-Turbine-Generator).

## Modules

A Syngas Producer can contain:

* A single Syngas Producer Controller
* 1 to 25 Mixing Chambers
* Up to 10 Heating Chambers
* Up to 5 [Item Input Ports](Miscellaneous-Modules)
* Up to 5 [Fluid Intake Valves](Miscellaneous-Modules)
* Up to 6 [Fluid Output Valves](Miscellaneous-Output-Modules)
* Up to 10 [Sensor Modules](Sensor-Module)
* Up to 10 [Control Modules](Redstone-Control-Module)
* Up to 1 [Tier 1 Efficiency Upgrade Module](Efficiency-Upgrades)
* Up to 1 [Tier 2 Efficiency Upgrade Module](Efficiency-Upgrades)

A Syngas Producer requires a Controller and at least one Mixing Chamber.

Heating Chambers are required when the machine is producing its own steam from water. They are not required if steam is supplied via another source such as the [Heat Exchanger](Heat-Exchanger).

These module limits are configurable where exposed in the config, so pack makers can adjust the defaults that are intended for pack-level tuning.

## Controller

![Syngas Producer Controller](images/machines/syngas-producer/syngas_controller.png)

The Syngas Producer Controller is the main block of the machine. Right-clicking the controller opens the machine interface.

The controller validates the connected modules, tracks stored water, steam, carbon, heat, and Syngas, and controls production.

Recipe:

![Syngas Producer Controller Recipe](images/machines/syngas-producer/recipe_syngas_controller.png)

## Mixing Chamber

![Mixing Chamber](images/machines/syngas-producer/mixing_chamber.png)

Mixing Chambers consume carbon and steam to produce Syngas.

Each Mixing Chamber produces up to 3.4 mB/t of Syngas.

Recipe:

![Mixing Chamber Recipe](images/machines/syngas-producer/recipe_mixing_chamber.png)

## Heating Chamber

![Heating Chamber](images/machines/syngas-producer/heating_chamber.png)

Heating Chambers allow the machine to produce steam internally from water.

Each Heating Chamber can produce up to 50 mB/t of steam once the Syngas Producer reaches a minimum internal heat of 150 HU.

Recipe:

![Heating Chamber Recipe](images/machines/syngas-producer/recipe_heating_chamber.png)

## Interface

The Syngas Producer interface shows the water tank (1), Syngas tank (2), heat level (3), steam and carbon buffers (4), input slots (5), and machine statistics (6).

Mouse over the interface elements for more detailed tooltips.

![Syngas GUI](images/machines/syngas-producer/syngas_gui.png)

The ![Output Configuration Button](images/machines/output_config.png) button opens the [Output Configuration](Output-Configuration) screen, where machine output can be viewed and redstone behaviour configured.

The ![Clear All Buffers Button](images/machines/clear.png) button removes the contents of the internal tanks/buffers.

## Mechanics

Syngas production is based on the number of Mixing Chambers, available carbon, available steam, and available output space.

Default configurable production values are:

| Value | Configuration Field | Default |
|---|---|---:|
| Syngas per Mixing Chamber | `syngasProducer.mixingChamberThroughput` | 3.4 mB/t |
| Steam required | `syngasProducer.steamPerMBSyngas` | 5 mB per 1 mB Syngas |
| Carbon required before efficiency modifiers | `syngasProducer.carbonPerMBSyngas` | 15 Carbon per 1 mB Syngas |
| Maximum Mixing Chambers | `syngasProducer.maxMixingChambers` | 25 |
| Maximum Heating Chambers | `syngasProducer.maxHeatingChambers` | 10 |

Carbon efficiency defaults to 100%.

| Upgrade State | Configuration Field | Default |
|---|---|---:|
| Tier 1 Efficiency Upgrade | `syngasProducer.carbonEfficiencyTier1` | 140% |
| Tier 1 + Tier 2 Efficiency Upgrades | `syngasProducer.carbonEfficiencyTier2` | 200% |

Note: Tier 2 Efficiency Upgrade requires the Tier 1 Efficiency Upgrade to also be installed.

## Carbon Sources

Syngas Producer carbon sources are derrived via configurable data-driven recipes. The default sources are:

| Carbon Source | Carbon Value |
|---|---:|
| Coal | 1,600 Carbon |
| Charcoal | 1,600 Carbon |
| Coal Dust | 1,600 Carbon |
| Charcoal Dust | 1,600 Carbon |
| Logs | 1,600 Carbon |
| Planks | 400 Carbon |
| Coal Block | 14,400 Carbon |
| Charcoal Block | 14,400 Carbon |

Additional carbon sources can be added by datapack or modpack configuration.

## Examples

The following table shows Syngas Producer output at common Mixing Chamber counts.

Assumptions:

* Enough carbon is available.
* Enough steam is available, either from internal water heating or external steam input.
* Heating Chamber count assumes internal steam production at full heat.
* Carbon/t values show mixing carbon only. When producing steam internally, the machine also uses a small amount of carbon to maintain heat and reserve steam production.

| Mixing Chambers | Syngas Output | Steam Required | Carbon/t Base | Carbon/t Tier 1 | Carbon/t Tier 2 | Heating Chambers for Internal Steam |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 3.4 mB/t | 17 mB/t | 51 C/t | 36.43 C/t | 25.5 C/t | 1 |
| 5 | 17 mB/t | 85 mB/t | 255 C/t | 182.14 C/t | 127.5 C/t | 2 |
| 10 | 34 mB/t | 170 mB/t | 510 C/t | 364.29 C/t | 255 C/t | 4 |
| 15 | 51 mB/t | 255 mB/t | 765 C/t | 546.43 C/t | 382.5 C/t | 6 |
| 20 | 68 mB/t | 340 mB/t | 1,020 C/t | 728.57 C/t | 510 C/t | 7 |
| 25 | 85 mB/t | 425 mB/t | 1,275 C/t | 910.71 C/t | 637.5 C/t | 9 |

A maxed Syngas Producer with 25 Mixing Chambers produces 85 mB/t of Syngas.

With both Efficiency Upgrade Modules installed, the mixing carbon cost is:

```text
85 * 15 / 2.0 = 637.5 Carbon/t
```

## Automation

The Syngas Producer supports Sensor Modules and Control Modules.

Sensors can monitor supported machine values such as stored water, stored steam, stored carbon, stored Syngas, heat, and production rate.

Control Modules can enable or disable machine behaviour based on redstone configurable conditions, allowing the Syngas Producer to be integrated into larger automation systems.

## Notes for Pack Makers

The Syngas Producer is configurable. Module limits, Syngas production rate, steam cost, carbon cost, efficiency values, and carbon source recipes can be adjusted to fit a modpack's resource economy.
