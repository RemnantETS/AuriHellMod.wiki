# Basic Modding
To start modding Remnant you need [Kai Helios Asset Editor](https://github.com/kaiheilos/Utilities) this tool will be used very frequently during modding. For Remnant make sure the versioning is set to **4.22**, although if read errors occur (garbled data) you can try dropping down to **4.19**.<br/>
![image](https://user-images.githubusercontent.com/71680981/194941786-985a7210-3003-4697-9eaa-7337ca2b0c13.png)


## Extracting
Inside of Kai Helios select Extract Pak File.<br/>
![image](https://user-images.githubusercontent.com/71680981/194912987-c5d5e367-1d85-4177-9a7a-fd75cbdbff7d.png)<br/><br/>
Navigate to install directory for Steam/Epic and follow path down to Paks folder.
![image](https://user-images.githubusercontent.com/71680981/194913158-5ee0a6ab-784a-4675-b257-54588e4b62ad.png)<br/>
Extract each file separately into a **Base Files** directory starting with pakchunk0 first and then **pakchunk1 inside the content folder created by pakchunk0**.

It is preferred you do not extract inside of the Paks folder itself as this will be messy, use Documents or Desktop inside a Modding Folder, this folder should be treated as **Read Only** and used as a reference to copy paste files over to your current working mod directory.

## Organizing
For any new Mod "Projects" created the development process should involve recreating the folder pathing to all editted .uasset .uexp, starting at the top level `Remnant` folder, these folders are vital in order to get the mod properly mounted and able to load in the game.
So if editting Braided Thorns you will create the path to `ModName\Remnant\Content\World_City\Items\Trinkets\BraidedThorns` and copy over `Trinket_BraidedThorns.uasset` and `Trinket_BraidedThorns.uexp` to that folder.

## Editting


## Re-Packaging
Inside of Kai Helios select Package Folder.<br/>
![image](https://user-images.githubusercontent.com/71680981/194923292-f72fc8e8-97a8-4d21-896b-9695c51c8b15.png)<br/><br/>
Select the top `Remnant` folder where your mod files are located.
![image](https://user-images.githubusercontent.com/71680981/194923636-4821d743-f7cf-4828-9977-b553c40b8d78.png)<br/>
Next to this folder you will see `500-ModName_P.pak`, this is your packed mod. If all is well with your changes placing the pak inside `Paks/~mods/` and booting the game will load the changes provided your changes are noticeable.





