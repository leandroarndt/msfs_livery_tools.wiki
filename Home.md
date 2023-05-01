[![Header image](https://github.com/leandroarndt/msfs_livery_tools/raw/main/resources/header.jpg)](https://github.com/leandroarndt/msfs_livery_tools)
# MSFS Livery Tools

MSFS Livery Tools is a windows application to help creating livery for existing aircrafts
on Microsoft Flight Simulator 2020. It deals with all bureaucratic steps of livery creation,
so that you can focus on your creative work:

* Extract images from glTF JSON files and compress them again to DDS format.
* Package your livery.
* Creating the directory structure of a package.
* Creating an "aircraft.cfg" file based on the original aircraft and variation information.
* Creating a "manifest.json" file (optionally based on the original manifest).
* Creating a "panel.cfg" file and changing:
  * variation override;
  * external registration font color and stroke.
* Creating descriptive JSON files for DDS textures (.DDS.json).
* Creating flag file for textures (.FLAGS) – not on the graphical user interface
* Creating and updating package layout files ("layout.json")

## Instalation and usage

Download latest [release](https://github.com/leandroarndt/msfs_livery_tools/releases) and use the provided tools or the GUI in a Python 3 interpreter.
The command `python livery_tools.py` opens the Graphical User Interface.
