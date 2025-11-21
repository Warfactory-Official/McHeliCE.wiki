Welcome to the McHeliCE wiki!
This wiki will go over the functionalities of the mcheli content system.

## How do I add my own content? 

Content can be added by putting your content in the `mcheli_addons` folder.

Folder structure is needs to be specific: `<pack name>/assets/mcheli/` is the root of your content pack, in which you will put the rest of the content. The reason behind this stems from how the content is accessed in the mod, essentially combining the content under a single URI. When adding your own content, avoid using the default `generated/` folder. Ensure all folders and file names **do not use uppercase letters, non-ascii characters or spaces**.

From there the structure is as follows:
* `helicopters/`, `planes/`, `tanks/`, `vehicles/`, `thowables/`, `/hud` – contains all helicopter, plane, tank, vehicle throwable and hud weapon config files. Mod supports TXT and YAML format of configuration. **YAML** is the new format introduced in MCHELI CE, and it is recommended, **as any non-vanilla config settings will likely not be supported in the legacy TXT.** The legacy TXT system will remain for compatibility with the old 1.7 content packs, but will not be updated alongside YAML.

* Textures are stored under the /textures/ directory, and models are stored under /models/.
To ensure that a specific vehicle loads correctly, its model and texture files must be placed in the matching subfolder and must share the same base name as the vehicle’s .yaml or .txt config.

* `sounds/` audio files, ogg format only.

* `lang/` the translation i18n files.

* `shaders/` screenspace shaders. Currently unusable.
 

For example:
`planes/f15.yaml` (configuration)

`textures/planes/f15.png` (texture)

`models/planes/f15.obj` or `models/planes/f15.mqo` (model)
Currently, supported model formats are: OBJ (wavefront), MQO (Metasequoia). Metasequoia model format is discouraged due to slow load times. **Models cannot contain n-gons or quads, only triangles.**

Using the correct subdirectory and matching filename is mandatory for the asset to load.

## How do I convert the legacy TXT pack to the new YAML standard?

Users can retrieve all currently loaded vehicles by typing `/mcheli dumpyaml` into the chat while in single-player world. This will create a new folder in their game directory – `mcheli_yaml_dump` containing all configuration files, converted to yaml. If the conversion fails, it likely means the txt vehicle configuration is malformed (original txt parser is extremely permissive) and should be fixed.

## How does model rigging work? 
For animations to work, model needs to be properly grouped. Each movable part  **must** be prefixed with `$`. Yaml part system allows for user to specify names of each part by themselves, however it is recommended to follow the convention set by the TXT version.
* $body – vehicle body
* $weapon<num> – weapon 
* $wing<num> – wing 
* $blade<num> – helicopter blade 
* $lg<num> – landing gears 
* $canopy<num> – plane cockpit canopy 
* $wheel<num> – wheel 
* $wb<num> – weapon bay
* $nozzle<num> – fighter engine nozzle
* $wing<num> – wings
* $track_roller<num> – tank wheels
* $crawler_track<num> – tank treads (segmented)
* $steering_wheel – vehicle steering wheel
* $wing<num>_pylon<num> – wing pylon
* $part<num> – generic moving part for vehicles
* $light_hatch<num> – searchlight hatch
* $camera<num> – camera nodes
* $hatch<num> – hatches and access doors
* $throttle – throttle lever
* $rotpart<num> – always-rotating part
* $rotor<num> – helicopter rotor
* $blade<num> – rotor blade
* $weapon<num>_<child> – weapon child part 
Note: part indexes start from 0
