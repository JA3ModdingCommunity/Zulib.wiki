# Notes

## Upload mods to Steam with "illegal" properties

Some very specific entries in a Mod can occassionaly get deleted in the upload process to steam workshop.

In such a case the Mod will work localy but wont work after subscribing to it in the workshop and running it from the workshop HPK.
This can be avoided/circumvented by setting the file that contains the data to read only. by doing so the data will not be deleted when uploading to workshop


## Run Game below lowest/above highest possible Graphic settings

To run the game below the lowest or above the highest preset options you need to create a mod that contains a code asset.
This code asset will contain the whole content of [options.lua](https://github.com/audaki/ja3-lua-and-data/blob/main/Packs/_Lua/CommonLua/Core/options.lua)

In your mod´s code asset you can now edit and finetune all the settings and their values. Be aware that  TR_ChunkSize and  TR_MaxChunks are known to be the cause of crashes on game startup when there is invalid settings(too high or too low or the numbers match badly)