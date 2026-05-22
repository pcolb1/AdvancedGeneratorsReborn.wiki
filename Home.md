Freeform multiblock generators that produce FE power.

**Downloads**
- CurseForge: TODO
- Modrinth: TODO

![Advanced Generators legacy multiblock example](images/home/title.png)

AdvancedGeneratorsReborn is an unofficial modern-day port of the classic [Advanced Generators](https://www.curseforge.com/minecraft/mc-mods/advanced-generators)
mod by [bdew](https://www.curseforge.com/members/bdew/projects), bringing its modular multiblock power generation systems to newer Minecraft versions.

This port focuses on preserving the original look, feel, and behaviour as much as possible while using modern Minecraft systems.
No external core libraries are required.

## Features

* Freeform multiblock generator construction
* Modular machine layouts using controllers, turbines, capacitors, input/output ports, sensors, and control modules
* Gas Turbine for producing Forge Energy from liquid fuels
* Syngas Producer for converting solid carbon sources into Syngas
* Heat Exchanger for transferring heat and producing steam
* Steam Turbine for producing Forge Energy from steam
* Tiered turbine and capacitor modules for scaling machine output
* Efficiency upgrades for improving fuel usage and generator performance
* Sensor and redstone control modules for automation
* JEI integration for supported fuels, carbon sources, and machine recipes
* Configurable balance values for pack makers

### How Multiblock Machines Work

AdvancedGeneratorsReborn machines are built as freeform multiblocks. Instead of using one fixed structure shape, each machine is assembled from a controller and a set of connected machine modules.

A valid machine requires the correct controller and at least the minimum required modules for that machine type. Additional modules can then be added to increase capacity, improve output, provide automation, or change how the machine interacts with the world for example.

Typical modules include:

- Controllers, which define the machine type
- Intake valves, which accept fluids
- Output valves or ports, which export fluids, items, or energy
- Turbines, which generate power
- Capacitors, which store generated energy
- Sensor modules, which monitor machine state
- Control modules, which enable machine automation

Machines will automatically update their status when modules are added, removed, upgraded, or reconnected.

### JEI Integration

AdvancedGeneratorsReborn includes JEI integration for supported machine recipes and fuel values.

JEI pages are used to show useful information such as:

- Supported Gas Turbine fuels
- Syngas carbon sources
- Syngas production values
- Heat Exchanger recipes
- Steam-related machine inputs and outputs where applicable

This should make it easier to understand machine chains without needing to inspect config files directly.

### Pack Configuration

AdvancedGeneratorsReborn includes configurable balance values for modpack authors.

Where appropriate, machine limits, production rates, fuel values, and recipe behaviour can be adjusted to better fit the power curve of a modpack.

The default values are intended to provide a balanced starting point, but larger modpacks may choose to adjust output, fuel cost, or machine scaling.

### Credits

* Original Mod: [Advanced Generators](https://www.curseforge.com/minecraft/mc-mods/advanced-generators) by [bdew](https://www.curseforge.com/members/bdew/projects)
* AdvancedGeneratorsReborn is an unofficial port and is not affiliated with the original author.

### Reporting Issues

If you encounter a compatibility issue with another mod, or find a machine setup that behaves incorrectly, please report 
it via the [project issue tracker](https://github.com/pcolb1/AdvancedGeneratorsReborn/issues) so it can be investigated.
