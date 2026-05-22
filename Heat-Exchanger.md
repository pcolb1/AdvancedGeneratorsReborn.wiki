The Heat Exchanger is a freeform multiblock machine that transfers heat between supported inputs and outputs.

It is built from a Heat Exchanger Controller and a number of connected machine modules. The final shape is flexible as long as the machine forms a valid connected multiblock and includes the required modules.

The Heat Exchanger can be used to produce steam for the [Steam Turbine Generator](Steam-Turbine-Generator) or other compatible steam consumers.

## Modules

A Heat Exchanger can contain:

* A single Heat Exchanger Controller
* 1 to 50 Heat Exchanger modules
* Up to 5 [Item Input Ports](Miscellaneous-Modules)
* Up to 5 [Fluid Intake Valves](Miscellaneous-Modules)
* Up to 6 [Item Output Ports](Miscellaneous-Output-Modules)
* Up to 6 [Fluid Output Valves](Miscellaneous-Output-Modules)
* Up to 10 [Sensor Modules](Sensor-Module)
* Up to 10 [Control Modules](Redstone-Control-Module)

A Heat Exchanger requires at least one Heat Exchanger module.

These module limits are configurable where exposed in the config, so pack makers can adjust the defaults that are intended for pack-level tuning.

## Controller

![Heat Exchanger Controller](images/original/exchanger_ctl.png)

The Heat Exchanger Controller is the main block of the machine. Right-clicking the controller opens the machine interface.

The controller validates the connected modules, tracks stored heat and internal buffers, and controls heat transfer.

Recipe:

![Heat Exchanger Controller Recipe](images/original/rec_exchanger_ctl.png)

## Heat Exchanger Module

![Exchanger](images/original/exchanger.png)

Heat Exchanger modules increase the maximum heat transfer rate of the machine.

Each Heat Exchanger module transfers up to 55 HU/t.

Recipe:

![Exchanger Recipe](images/original/rec_exchanger.png)

## Interface

The Heat Exchanger interface shows the hot-side input/output, cold-side input/output, heat level, output buffers, machine statistics, and machine status.

![Heat Exchanger GUI](images/original/exchanger_gui.png)

The wrench icon opens the [Output Configuration](Output-Configuration) screen, where output ports and output valves can be assigned to compatible machine outputs.

Mouse over the interface icons for more detailed tooltips.

## Mechanics

The Heat Exchanger has an internal temperature measured in Heat Units (HU).

Hot inputs can transfer heat into the machine. Cold inputs can consume stored heat to produce heated outputs.

Default behaviour values are:

| Value | Config field | Default |
|---|---|---:|
| Start heating threshold | `heatExchanger.startHeating` | 150 HU |
| Maximum heat | `heatExchanger.maxHeat` | 3,000 HU |
| Heat loss | `heatExchanger.heatDecay` | 5% per tick |
| Heat transfer per Heat Exchanger module | `heatExchanger.heatTransferPerModule` | 55 HU/t |
| Internal fluid buffer | `heatExchanger.internalTankCapacity` | 16,000 mB |
| Internal item buffer | `heatExchanger.internalItemCapacity` | 64 items |

## Supported Recipes

Heat Exchanger recipes are data-driven.

Default recipes include:

| Recipe | Input | Output | Heat |
|---|---:|---:|---:|
| Lava cooling | 1 mB Lava | 0.001 Obsidian | Produces 30 HU |
| Water heating | 5 mB Water | 15 mB Steam | Consumes 3 HU |

The lava recipe means that one bucket of lava can produce one obsidian item and 30,000 HU.

The water recipe means that each 1 HU can produce 5 mB of steam.

## Examples

The following table shows out-of-the-box Heat Exchanger throughput at common module counts.

Assumptions:

* Enough hot input is available.
* Enough water is available.
* Output space is available.
* The machine is hot enough to process water into steam.

| Heat Exchanger Modules | Max Heat Transfer | Max Steam Output | Water Required | Lava Required for Heat | Obsidian Output from Lava |
|---:|---:|---:|---:|---:|---:|
| 1 | 55 HU/t | 275 mB/t | 91.67 mB/t | 1.83 mB/t | 0 items/t |
| 5 | 275 HU/t | 1,375 mB/t | 458.33 mB/t | 9.17 mB/t | 0.01 items/t |
| 10 | 550 HU/t | 2,750 mB/t | 916.67 mB/t | 18.33 mB/t | 0.02 items/t |
| 25 | 1,375 HU/t | 6,875 mB/t | 2,291.67 mB/t | 45.83 mB/t | 0.05 items/t |
| 50 | 2,750 HU/t | 13,750 mB/t | 4,583.33 mB/t | 91.67 mB/t | 0.09 items/t |

A maxed Heat Exchanger with 50 Heat Exchanger modules can transfer up to 2,750 HU/t.

Since the default water recipe produces 5 mB of steam per HU, this gives:

```text
2,750 * 5 = 13,750 mB/t Steam
```

## Automation

The Heat Exchanger supports Sensor Modules and Redstone Control Modules.

Sensors can monitor supported machine values such as stored heat, hot-side buffers, cold-side buffers, and output buffers.

Redstone Control Modules can enable or disable machine behaviour based on configured conditions, allowing the Heat Exchanger to be integrated into larger automation systems.

## Notes for Pack Makers

The Heat Exchanger is configurable. Module limits, heat storage, heat loss, heat transfer rate, and exchanger recipes can be adjusted to fit a modpack's resource economy.
