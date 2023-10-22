# Notes

## Upload mods to Steam with "illegal" properties

Some very specific entries in a Mod can occassionaly get deleted in the upload process to steam workshop.

In such a case the Mod will work localy but wont work after subscribing to it in the workshop and running it from the workshop HPK.
This can be avoided/circumvented by setting the file that contains the data to read only. by doing so the data will not be deleted when uploading to workshop

***

## Font Definitions
For customization of your mods you can use Font definitions in brakets like <style xy> Hello im a description! </style xy>
The possible Font/Color combinations can be found in in [TextStyle.lua](https://github.com/audaki/ja3-lua-and-data/blob/main/Packs/_Data/TextStyle.lua)

Comparision of unmodified vs modified description:
![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/7830aa65-c92a-4569-8fe4-152d99704a81)



## Run Game below lowest/above highest possible Graphic settings

To run the game below the lowest or above the highest preset options you need to create a mod that contains a code asset.
This code asset will contain the whole content of [options.lua](https://github.com/audaki/ja3-lua-and-data/blob/main/Packs/_Lua/CommonLua/Core/options.lua)

In your mod´s code asset you can now edit and finetune all the settings and their values. Be aware that  TR_ChunkSize and  TR_MaxChunks are known to be the cause of crashes on game startup when there is invalid settings(too high or too low or the numbers match badly)

***


## Add Graphical Assets to your Mod

Some graphical assets require a specific path in your mod! Otherwise, your mod will appear to be 100% functional and working localy, but once packed into a .hpk and send to workshop the graphic assets will be broken and not appear to people that not have the mod extracted to %appdata%

A good example is all Nationalities lib, this mod requires the flag graphics in %MODFOLDER%/icons/Flags

Another good example is Remine, wich adds a sector operation and a icon for the operation. It required the sector operation icon in %MODFOLDER%/icons otherwise it would not show up in the packed mod.

Here are some infos regarding Image format:

    ¦------------------------------¦
    ¦MercsPortraits (Head Portrait)¦
    ¦------------------------------¦

        width = 300
       height = 300
        depth = 1
    mipLevels = 9
    arraySize = 1
       format = BC7_UNORM_SRGB
    dimension = 2D
    alpha mode = Unknown
       images = 9
    pixel size = 118 (KB)

    ¦------------------------------¦
    ¦    Mercs (Body Portrait)     ¦
    ¦------------------------------¦

        width = 2000
       height = 2000
        depth = 1
    mipLevels = 11
    arraySize = 1
       format = BC7_UNORM_SRGB
    dimension = 2D
    alpha mode = Unknown
       images = 11
    pixel size = 5210 (KB)

    ¦------------------------------¦
    ¦        Icons (Items)         ¦
    ¦------------------------------¦

        width = 108
       height = 110
        depth = 1
    mipLevels = 7
    arraySize = 1
       format = BC7_UNORM_SRGB
    dimension = 2D
    alpha mode = Unknown
       images = 7
    pixel size = 15 (KB)

    ¦------------------------------¦
    ¦        Icons (Perks)         ¦
    ¦------------------------------¦

        width = 68
       height = 68
        depth = 1
    mipLevels = 7
    arraySize = 1
       format = BC7_UNORM_SRGB
    dimension = 2D
    alpha mode = Unknown
       images = 7
    pixel size = 6 (KB)

***


## Re-using existing maps for new sectors

When creating new maps, keep in mind that there is a large variety of oversized maps in JA3 that only have about 15% accessible terrain (limited by invisible/visible borders). These oversized maps oftentimes offer the space to host up to 9 sector maps. Given the fact the edges of these oversized maps show part of the terrain of the surrounding sectors, sectors on the edge and border of the map offer the space for up to 6 additional sectors

![](https://media.discordapp.net/attachments/1129068732992458792/1140954766466359296/image.png?width=600&height=338)
![](https://media.discordapp.net/attachments/1129068732992458792/1140954950650843257/image.png?width=55&height=52)

![](https://media.discordapp.net/attachments/1129068732992458792/1140963860522745896/image.png?width=500&height=290)
![](https://media.discordapp.net/attachments/1129068732992458792/1140964961187790868/image.png?width=500&height=290)

***


## Importing new 3d models into the game

Blender is required to import the 3d models into a Ja3 compatible format:

[Blender](https://www.blender.org/download/)

/// Outdated Section

### Setting up the mod tools

Unzipp the content of the modified mod tools to your Ja3 installation folder, for steam this will be "steamapps\common\Jagged Alliance 3\ModTools"

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/1e1e221b-cc61-4507-bf4f-dac2f8637067)

The path is very important! 

Next create a folder "ExportedEntities" in your %appdata% Jagged Alliance 3 folder (AppData\Roaming\Jagged Alliance 3\ExportedEntities)

/// outdated section end

Open Blender - navigate to Edit -> Preferences -> Add-ons

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/131af437-64dd-4736-acd7-7737a78148d2)

Click Install -> navigate to your Modtools folder (Jagged Alliance 3\ModTools) -> select "HG Blender Exporter.zip" and install. Repeat for Blender Exporter.py

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/776eced9-23e3-415a-b615-2ad1c47fa0e6)

Make sure the Plugin is installed and activated!

Now your Blender and HG Blender Exporter Plugin is set up and you are ready to create your first Asset



### Creating your first Asset

Make sure your Project is empty

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/32c2a7e5-1b01-42be-8c4b-e442264799cf)

First your Asset will need an empty object called "Plain Axes"

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/d33848a1-71a0-4293-a8ba-246c545d201c)

We rename this object to "Origin" in the previously empty Scene Collection. Then we either create or import a new mesh

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/ad930a5e-43a9-4f2f-a089-1a7ab4da21a0)


![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/cc700f84-45e1-4885-989f-57648674bef8)
![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/7a56f340-db14-4047-b381-92f270f562f5)


Rename this Mesh to "Base". Hold Ctrl and click on your new mesh called "Base" - then while still holding Ctrl click on "Origin"
Let go Ctrl.

Click on Object -> Parent -> Object. This will move the "Base" into the "Origin"


![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/0da13b12-9663-40d9-9fff-dc31622ab524)

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/ff7d6c18-d94b-4798-920d-e0605e3106b8)


Depending on the kind of Asset you want to import or create you will need a Collision box. This can be a duplicate of your "Base" mesh renamed to "Collision", or just a simple cube/box adjusted for the exact size of your model. Weapons do not seem to need a Collision box!

"Collision" gets then added to the "Base" in the same manner we added "Base" to the "Origin"

Hold Ctrl and click on "Collision" - then while still holding Ctrl click on "Base"
Let go Ctrl.

Click on Object -> Parent -> Object. This will move the "Collision" into the "Base"


![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/baf82240-0c6b-4f4b-9a3f-c511a9d27797)

### Textures

Now that we have prepared our first Asset it is time for the texturing.
A lot of game ready 3d-models will come with proper texture packs, we just need to allocate them in Blender.

Navigate to Materials -> Haemimont Material -> Maps
Here you can allocate the textures to the correct texture Channels. If your Asset later appears completely white in Game i suggest to limit the textures to: 

Albedo for Base Color

Normal for Normal Maps

Roughness for the Roughness/Metallic. Using the Metallic texture for Roughness also works and makes items shiny.

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/ffb7fd76-2d4c-463c-a2af-19327065261d)

You can use "Texture Paint" to verify the textures are working 

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/ef59a550-1e6b-48c0-9f91-a8fc79971665)


### Adding Spots for Hands

Weapons will need at least one "Spot" so the model can be held correctly.
For this we create a new empty "Plain Axes" and rename it to "Trigger", then we move it into the "Base" by parenting it to the object like in the previous steps. Name the spot "Trigger" in HGE Tools as well. Adjust the position of "Trigger" spot close to where the trigger finger needs to be. The Weapon grip should be aligned so that the scene origin is in the middle with a 1 finger wide height difference to the "Trigger" spot

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/726516de-66ba-4c21-8ce4-6bb7ccaac110)

Assault Rifles and Rifles in general will need an additional spot called "Hand_l_grip", wich should be placed where the left hand support should be when the weapon is aimed with both hands.

Here are more valid spots :


--   { annotation = , id = 0, spot_name = Barrel, spot_type = 1048693 }

--   { annotation = , id = 1, spot_name = Center, spot_type = 1048682 }

--   { annotation = , id = 2, spot_name = Magazine, spot_type = 1048685 }

--   { annotation = , id = 3, spot_name = Mount, spot_type = 1048686 }

--   { annotation = , id = 4, spot_name = Scope, spot_type = 1048689 }

--   { annotation = , id = 5, spot_name = Side, spot_type = 1048690 }

--   { annotation = , id = 6, spot_name = Trigger, spot_type = 1048692 }

--   { annotation = , id = 7, spot_name = Origin, spot_type = 1048576 }



### Exporting your Asset

With your Asset fully textured and the spots mapped out the time has come to export your model into a Ja3 compatible format.
We do this with the HGE Tools in the right toolbar that can be brought up with the hotkey "N"

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/d41484b7-2a25-4144-a616-bb26e48407be)

Remember to have your entities, meshes and spots named in HGE Tools before you export.
Make sure there is no material or texture in "Collision".
Now you can click on export - beaware - this makes Blender seemingly lock up, but it will just take a little while and remain unresponsive while that.
Ignore windows warnings and just let it do its thing

The finished export will be in "AppData\Roaming\Jagged Alliance 3\ExportedEntities"

![image](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/11a971c8-5a45-4986-9486-47b5cdd44177)

### Importing your Asset to Ja3

Now we can import the newly created Asset into Ja3. To do so we navigate to the mode editor and create a new Asset->Entity
The entity is the 3d model of our new weapon/object. we now import the new entity by selecting it in the modeditor in the Entity-Asset.
Select your File from "AppData\Roaming\Jagged Alliance 3\ExportedEntities" and after that hit "Import".
You can allocate the Entity to a new Inventory Item now and add the Item to a Unit

### Adjusting Color, Roughness, Metallic

Some 3D-models appear broken and with maximum roughness after import to the JA3 Engine.

Here is an Example:


![image (9)](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/0fb0791f-ce09-4227-813e-6ee4ae566d79)


To "fix" the rough and immersion breaking appearance of these objects it is necessary to make use of the ColorModifier in the following way:
First add an code asset to your mod and open it with a texteditor

The following function contains everything necessary and can be extended:

    function SetupWeaponCustomColorMod(invItem, color, roughness, metallic)
       invItem.UpdateColorMod = function(self, vis)
        vis = vis or self.visual_obj
        if not IsValid(vis) or vis.weapon ~= self then return end

        vis["SetColorModifier"](vis, RGBRM(color, roughness, metallic))
        local attachments = vis:GetAttaches()
        for i, attach in pairs(vis.parts) do
            attach["SetColorModifier"](attach, RGBRM(color, roughness, metallic))
        end
       end
    end
    function OnMsg.ClassesBuilt()
	SetupWeaponCustomColorMod(Taurus38, RGBA(127, 127, 127, 255), -90, 65)		
    end



Now save your code asset in the texteditor and save the mod in JA3 Modeditor. After restarting JA3 the result is this:

![image (10)](https://github.com/JA3ModdingCommunity/Zulib/assets/36302281/4ca5e41b-9048-437b-96a1-b924473290e6)


you can extend the list by adding and adjusting a new line to the second function like this

    function OnMsg.ClassesBuilt()
	SetupWeaponCustomColorMod(Taurus38, RGBA(127, 127, 127, 255), -90, 65)
        SetupWeaponCustomColorMod(Your_Weapon_ID, RGBA(127, 127, 127, 255), 0, 0)			
    end




















