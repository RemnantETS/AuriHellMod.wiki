# Preface
Before you begin, you will need to either clone the [Kai Helios Asset Editor](https://github.com/kaiheilos/Utilities) project.

You can do this in the AuriHellMod project root via `git clone https://github.com/kaiheilos/Utilities.git` or download the [.zip](https://github.com/kaiheilos/Utilities/archive/refs/heads/master.zip), extracting the file in the **AuriHellMod** project root.<br/></br>

The **Kai Helios Asset Editor** will be used very frequently during modding. For Remnant, make sure the versioning is set to **4.22**, although if read errors occur (garbled data), you can try dropping down to **4.19**.<br/><br/>
![image](https://user-images.githubusercontent.com/71680981/194941786-985a7210-3003-4697-9eaa-7337ca2b0c13.png)

## Extracting
1. Outside of the **AuriHellMod** project directory, create a `/Base Files` directory.  This directory should be treated as **Read Only** and used as a reference to copy and paste files over to your current working mod directory.<br/><br/>
![base-files-directory](https://user-images.githubusercontent.com/99824748/199831544-cf0830e4-7ca2-4d69-8c32-e1910878fb8d.png)

1. Inside of **Kai Helios Asset Editor**, select **Extract Pak File**.<br/><br/>
![image](https://user-images.githubusercontent.com/71680981/194912987-c5d5e367-1d85-4177-9a7a-fd75cbdbff7d.png)

1. Navigate to `/Remnant` install directory for Steam or Epic, respectively, and navigate to `/Remnant/Content/Paks` directory.<br/><br/>
![image](https://user-images.githubusercontent.com/71680981/194913158-5ee0a6ab-784a-4675-b257-54588e4b62ad.png)

1. In the `Select Pak files` prompt, select the `pakchunk0-WindowsNoEditor.pak`.

1. In the `Select the game folder to package` prompt, select the `/Base Files` directory you created in **Step #1**.

1. Standby while the extraction takes place.  You will know when the process is complete when the terminal window completes as follows below.  Press any key to close the window.<br/><br/>
![pakchunk0-WindowsNoEditor](https://user-images.githubusercontent.com/99824748/199833953-50727124-ebc2-4f81-ae2d-c3e112d0d74e.png)

1. Follow **Step #2 through #4** to extract the `pakchunk1-WindowsNoEditor.pak` within the `/Base Files/Remnant/Content` directory.

1. Standby while the extraction takes place.  You will know when the process is complete when the terminal window completes as follows below.  Press any key to close the window.<br/><br/>
![pakchunk1-WindowsNoEditor](https://user-images.githubusercontent.com/99824748/199837067-b511d8f9-0b11-46aa-b31e-5c343750a2e0.png)

**IMPORTANT**: Do not extract these .pak files inside of the `/Paks` directory in your Remnant install folder!  The result will be **highly** unoptimized and messy.

## Organizing
For any new Mod "Projects" created the development process should involve recreating the folder pathing to all editted .uasset .uexp, starting at the top level `Remnant` folder, these folders are vital in order to get the mod properly mounted and able to load in the game.
So if editting Braided Thorns you will create the path to `ModName\Remnant\Content\World_City\Items\Trinkets\BraidedThorns` and copy over `Trinket_BraidedThorns.uasset` and `Trinket_BraidedThorns.uexp` to that folder.

## Editting
If you want to edit a trinkets stat type or value, you will need to view the "None" Block.
<br/>![image](https://user-images.githubusercontent.com/71680981/195316761-ec68d293-ba62-4c21-bb61-75f1e84b672e.png)
<br/>This section holds most if not all of the relevant data you will edit in the **Basic** Modding section.
Keep in mind the most you will be able to do is change header names and edit float values, and you **CANNOT** change function data, so most of what you do will feel sort of like working on preexisting templates that you slightly tweak to suit your own purpose.

<br/>![image](https://user-images.githubusercontent.com/71680981/195317709-c16943b1-c5b4-4da8-87f8-80d9371e3be5.png)<br/>
### Property Names
These are the blue/light blue cells, these are located inside "Header List" and are referenced by their index number in necessary cells, by default the typical organization pattern is alphabetical although previously edited files may be out of order.
### Linked Class
These are the neon green cells (hovering over gives the negative index of the blueprint row), these are located inside "Linked Classes" and these are slightly more complicated in that they are made up of usually 2 or 3 rows aka "linkages", a Package, a BlueprintGeneratedClass, and sometimes a Default, when editing the names/paths you must match all 2 or 3 rows or you will get "Waiting for construction" crashes.
![LinkedClasses](https://user-images.githubusercontent.com/71680981/195339233-205de125-c240-40e2-be66-e737c0ae6e30.png)


## Re-Packaging
Inside of Kai Helios select Package Folder.<br/>
![image](https://user-images.githubusercontent.com/71680981/194923292-f72fc8e8-97a8-4d21-896b-9695c51c8b15.png)<br/><br/>
Select the top `Remnant` folder where your mod files are located.
![image](https://user-images.githubusercontent.com/71680981/194923636-4821d743-f7cf-4828-9977-b553c40b8d78.png)<br/>
Next to this folder you will see `500-ModName_P.pak`, this is your packed mod. If all is well with your changes placing the pak inside `Paks/~mods/` and booting the game will load the changes provided your changes are noticeable.