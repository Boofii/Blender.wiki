# **Important**
Blender has a new and a better wiki located [here](https://boofii.github.io/blender-docs/).

# **Introduction**
Welcome to the Blender wiki!
Blender is a modding library for Cuphead, it adds the ability to add things like custom charms, weapons, supers, dialogues, audio and more. It's built to make modding easier and much more friendly for beginners. When using it things like custom charms are reduced from hundreds of lines of code to only a couple of them.

**If you need assistance with your development journey, you are welcome to join [this discord server](https://discord.gg/py9mWsShcf)
It is recommended to be familiar with Unity, although you don't need much experience, it will help you a lot when adding weapons or supers.
And of course C# knowledge is very important too.**

# **Requirements**
1. [Unity Editor v2017.4.9](https://unity.com/releases/editor/archive): Optional, only if your mod adds new assets to the game.
2. [Latest version of BepInEx](https://github.com/BepInEx/BepInEx/releases): Required, the thing that loads all of your mods.
3. [Latest version of Blender](https://github.com/Boofii/Blender/releases/tag/v1.0.0), Put it in the BepInEx/plugins directory.

# **Installation**
1. [Follow the tutorial here to set up a basic BepInEx plugin](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/2_plugin_start.html), when asked for the unity version, use 2017.4.9, and when asked for the .NET target framework, use net35.
2. Once you have a basic plugin in the BepInEx/plugins directory, make sure that the plugin's dll is located inside of a directory named after your mod. This will be important for adding new assets later.
3. You also have to add Blender as a reference to your BepInEx project.
4. In your plugin initializer class, make sure that you use the `BepInDependency` attribute, the class's top should look like this:

```
[BepInPlugin(PluginInfo.PLUGIN_GUID, PluginInfo.PLUGIN_NAME, PluginInfo.PLUGIN_VERSION)]
[BepInDependency("Blender")]
public class Initializer : BaseUnityPlugin
```

4. Verify that your plugin is working by logging a message to the console and seeing if it shows in the log output.