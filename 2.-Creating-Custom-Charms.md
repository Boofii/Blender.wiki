# **Optional: Creating the icons for your charms**
1. In your favorite drawing software, make the icons for your charms, Cuphead's icons are 80x80 pixels and use 3 frames of animation that switch every 0.07 seconds.
2. **You only need to do it once**, Create a unity project for version 2017.4.9, inside of the project's Assets directory, create a "Scripts" directory and inside of that create an "Editor" directory. In the Editor directory put a script called BundleGen that contains the following code:
```
using UnityEngine;
using UnityEditor;
using System.IO;
public class BundleGen
{
    [MenuItem("Assets/Generate Bundles")]
    private static void GenerateBundles()
    {
        string dirPath = "Assets/StreamingAssets";
        if (!Directory.Exists(Application.streamingAssetsPath))
            Directory.CreateDirectory(dirPath);
        BuildPipeline.BuildAssetBundles(dirPath, BuildAssetBundleOptions.None, BuildTarget.StandaloneWindows64);
    }
}
```
This script will be responsible for generating the asset bundles, files that contain unity assets your mod can load.

3. Import your icons to unity, then right click in the project viewer and create a new sprite atlas:
![](https://github.com/Boofii/BlenderWiki/blob/main/atlas_creation.png?raw=true)

Drag and drop your icons to the sprite atlas, and create a new asset label for your atlas.

![](https://github.com/Boofii/BlenderWiki/blob/main/asset_label.PNG?raw=true)

In the top left menu, click on Assets/Generate Bundles, in the Assets/StreamingAssets directory you should see a new asset bundle file, it may take a few seconds until it will appear.
In your mod's directory, create an Assets directory and put your asset bundle there.

# **Programming the actual charm**
4. Now let's program the actual charm, in your plugin initializer's `Awake` method, use the following code:
```
        string atlasPath = "ModName:BundleName\\AtlasName"; //Replace with the actual path to your sprite atlas.
        EquipRegistries.Charms.Register("charm_id", new EquipInfo() //Replace charm_id with the id your charm will be registered in the enum with.
            .SetAtlasPath(atlasPath) //Optional, only if your 
            .SetNormalIcons(["icon0", "icon1", "icon2"]) //An array of your icon names as shown in the sprite atlas.
            .SetCost(5) //The cost of your charm in the shop.
            .SetShopInfo(new ShopInfo("ModName:AnotherBundleName") //Optional: Only if you want the charm to be available in the shop.
                .SetCharm("charm_id"))); //Again replace charm_id with the id of your charm.
```
That's it! Your charm should be shown in the equip menu now, but it doesn't do anything yet, you can check if the player currently has the charm equipped by using:
`if(PlayerData.Data.Loadouts.GetPlayerLoadout(player_id).charm == (Charm)Enum.Parse(typeof(Charm), "charm_id"))`
You can combine it using [Harmony Patches](https://harmony.pardeike.net/articles/patching.html) to check if the player has the charm in specific game points, and if it does create the custom functionality for your charm!