This guide serves to explain how to extract content from MLD Archives from both Skies of Arcadia (Dreamcast) and Skies of Arcadia: Legends (Gamecube).

This guide will not go over how to extract game image contents. It is strictly for going over the use of the ArchiveTool (from the **SA Tools**, using the **Helper Tools**, and how to import the extracted content into Blender.

- Sections
    - [Downloads](#downloads)
    - [Chapter 1: Using the Archive Tool](#chapter-1)
    - [Chapter 2: Using the Helper Tools](#chapter-2)
        - [Batch Script](#batch-extractor)
        - [AMLD Addon](#amld-importer)
    - [Chapter 3: Import Assets into Blender](#chapter-3)
        - [Importing Content](#importing-archive-contents)
            - [Texture Import](#texture-import)
            - [Model Import](#model-import)
            - [Animation Import](#animation-import)
    - [Closing Remarks](#closing-remarks)

## Downloads
Below are links to download all of the requirements for this guide. If you have issues running anything in the SA Tools or the Blender Addon, please refer to their respective documentation for assistance.

- [Download the Helper Tools](images/soaguide/SoAHelperTools.zip)
    - Contents:
        - BatchExtractor.bat
            - Batch tool to help automate MLD Archive extraction.
        - AMLDImporter.zip
            - Supplemental Blender Addon
- Download the SA Tools
    - [x64 Version](https://mm.reimuhakurei.net/SA%20Tools%20x64.7z)
    - [x86 Version](https://mm.reimuhakurei.net/SA%20Tools%20x86.7z)
    - [.NET Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/7.0)
        - The above is required for these tools to run, also impacts the BlenderSAIO addon.
    - [SA Tools Wiki](https://github.com/X-Hax/sa_tools/wiki)

- [Download the BlenderSAIO Addon](https://github.com/X-Hax/SonicAdventureBlenderIO/releases/)
    - [BlenderSAIO Manual](https://x-hax.github.io/SonicAdventureBlenderIO/)
    - [Installation Guide](https://x-hax.github.io/SonicAdventureBlenderIO/guides/installation/)

___

## Chapter 1
We'll begin with setting up the SA Tools. Once you've downloaded the tools, pick a location on your computer where you want to place them. The tools are portable, so you can place them anywhere. I recommend an easy to remember and access location, this will come in handy in Chapter 2.

Once you've settled on a location, the most important tool to find is the ArchiveTool. It's located in the SA Tools `bin` folder. This is a Command Line program with some drag/drop functionality.

ArchiveTool's ability to extract MLD files is very straight forward. The quickest way to use it is to simply drag an MLD file onto the executable. This will extract the contents of the archive to the same folder the archive is in. Alternatively, you can open a Command Prompt instance to run the program. In this case the command would simply be `ArchiveTool "your\path\to\file"`.

The ArchiveTool natively supports both SoA and SoA:Legends MLD files and will automatically process both without needing additional commands. SoA:Legends MLD files are `AKLZ` compressed. The ArchiveTool now makes use of the [Aurora Library](https://github.com/Venomalia/AuroraLib.Compression) to automatically decompress these files. If it does decompress a file, it will save the decompressed file with a `_dec` in the filename.

___
## Chapter 2
Now that you're familiar with the actual tool used for getting the contents from MLD archives, let's get setup with the Helper Tools I've provided. This consists of a single batch file that will run the ArchiveTool on a directory. It supports recursive processing as well, but be warned this may be a lengthy process. It also contains a zip file which is just an addon for Blender. This is to make use of the `.amld` files the ArchiveTool creates on extraction.

### Batch Extractor
This batch script will help make things easier to do mass archive extraction. First you'll need to make a single modification to the batch script before you can run it, so open it in any Text Editor. On line 2, you'll fine the line `set tool="ArchiveTool.exe"`. You'll need to update the Path to ArchiveTool.exe. Keeping the quotation marks around the path, simply copy and paste the path to your SA Tools' `bin` folder before ArchiveTool and add a `\`.

An example would look like this: `set tool="D:\Modding\SA Tools\bin\ArchiveTool.exe`

You will also be prompted to provide a folder. Be sure to have your folder in quotation marks to ensure the path is read correctly. It would look like this: `Folder: "D:\Games\SoA\Dreamcast\field"`

There will be one last prompt asking if this is a recursive search. You must provide `Y` if you want to perform a recursive search. Any other input will be disregarded and only a single folder scan will be performed.

### AMLD Importer
This is very straight forward. Simply open up Blender, go to Edit>Preferences. Go to your Addons and press the Install Addon. Select this zip archive, and then enable the addon and save your preferences.

Usage for this addon is in Chapter 3.

___
## Chapter 3
Once you have both the BlenderSAIO Addon and the AMLD Importer installed in Blender and have extracted the contents from any MLD archives, you can import the assets into Blender. 

This is going to go over the general setup to import items and how to use the AMLD Importer to adjust their positions. It will not fully cover importing animations for models.

### Importing Archive Contents
So to start, we need to import the extracted contents from an MLD Archive. 

#### Texture Import
First, it's ideal to import a Texture Archive file into Blender first. You can find the relevant portions of this in the BlenderSAIO Manual [Here](https://x-hax.github.io/SonicAdventureBlenderIO/ui/textures/). To keep it brief, pressing the N Key with the cursor in the viewport will open the Side Panel menu, from here you need to navigate to the SAIO Scene tab. Open the `Textures` panel and press New. 

Once you have this opened up, press the black square with the down arrow. Then press `Import Texture Archive`. Select the PVM or GVM file found in the MLD Archive's folder. This may take a minute to load and Blender may freeze during this time. Just be patient until the data has been processed and imported.

#### Model Import
Now, with all of the textures for the scene imported, it's time to import the model files. Back in the Side Panel in Blender, navigate to the `SAIO Tools` tab. Open the `Import Panel` and press the `Import Model` button. Back in the MLD Archive's folder, you can select all of the `.nj` files and import them directly into the current Blender scene. This process may also take a moment depending on how many files are being opened.

Once you have everything imported, you can switch to Material view to see that everything is loaded in with their proper textures. The only problem is that, at least for levels and likely other types of archives, a lot of elements will appear out of place. This is where the AMLD Importer comes in.

Go to File>Import and click on the `Skies of Arcadia AMLD Files` option, and select the `FileInfo.amld` file from the same MLD Archive folder. Upon importing, this will automatically adjust the placement of all applicable objects in the scene to their appropriate "Scene Start" positions.

#### Animation Import
Animations can also be imported. All Skies of Arcadia Node Animations will be have an `.njm` extension. Any animated model should have an armature, but some models may not have an armature. If they do not, you'll need to use the `Convert to Armature` tool in the `SAIO Tools` tab in the `Utilities` panel. 

Under the `Import` tab you can find the `Import Node Animation` button which will be active when selecting an armature. Animation names will match their model name, but it will have numbers at the end of it indicating which animation in the list it is. Imported animations can be found in the NLA Editor in Blender. 

With all of that, you can find the BlenderSAIO Manual's brief documentation on animations [here](https://x-hax.github.io/SonicAdventureBlenderIO/ui/toolbar/tools/import/#import-node-animation).

A side note, at this time the BlenderSAIO addon does not import Shape Motions with the extension of `.njs` which is what the ArchiveTool will export Shape Motions to. It will be fixed in a future update, but if you need to import them, simply rename their extension to `.njm`. 

___
## Closing Remarks
I have done as much testing as I'm able to at this time. All archives I've tested have extracted correctly. The ArchiveTool does not support rebuilding MLD Archives at this time, so unfortunately extraction is all that's possible at this time.

Additionally, if exporting to anything outside of Blender, you will need to go to the `SAIO Scene` tab, open the `Settings` panel, and tick `Use Principled BSDF` before exporting. Blender currently is either bugged or there's some other issues going on that prevent FBX exports from properly retaining textures. GLTF does not have this issue.