### Adding a custom plugin/addon
Currently you must create a separate plugin that registers itself and its config files with Mobzy to add custom entities. A custom plugin may add its own component types or systems to be used in config by any other plugin, but it may also provide its own entities. 

If you only wish to use existing components, there will be a method to simply add mob configuration files into the main plugin soon. In the meantime:

- Implement `MobzyAddon` in your main plugin
- Set the mob config directory and mob spawn config file
- Call `registerAddonWithMobzy()` within your plugin's onEnable.

### Mob config directory
The mob config directory allows you to place mob config files under any number of subdirectories (if you wish to organize your file structure).
Currently only yaml is supported, but since kotlinx.serialization is used for serializing entities, more formats, or even custom ones, could easily be added in the future.