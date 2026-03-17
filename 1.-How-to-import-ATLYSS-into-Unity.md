# Disclaimers ⚠️
- We're not building / creating our own ATLYSS version. These are decompiled scripts of atlyss that we will utilize in Map Making.
- Do note that AssetRipper and AssetBundle do not contain C# scripts inside them. These are only references.

## You will understand the following information:

1. How to install the correct Unity Version.
2. How to use Thunderkit to install ATLYSS current scripts.
3. How to utilize AssetRipper to obtain ATLYSS assets.
4. How to make sure ATLYSS works in Unity


## What you need:
- Git: https://git-scm.com/downloads (to download Thunderkit using the download link)

# 1. How to install Unity

- To start making maps, you would need to acquire **Unity Hub**, as well as the **Unity Game Engine**. Most specifically version `2022.3.62f2` as this is the version that ATLYSS uses.
    - You can get the unity installation in https://unity.com/releases/editor/whats-new/2022.3.62f2* (You must wait 2-5 business days for unity to load.)
- When inside Unity Hub, Click on `New Project`, ensure that the version is exactly `2022.3.62f2` as well as the core being `3D (Built-In Render Pipeline)`. Change the project from cloud to local (click on the Cloud icon) and make sure to set the location of the unity project. (I recommend to put the unity project in a drive that has sufficient space).
    
<img width="488" height="275" alt="image" src="https://github.com/user-attachments/assets/5e6de3ce-d084-4864-afab-3a253e71ff6e" />
    
<img width="342" height="67" alt="image" src="https://github.com/user-attachments/assets/ede93bb6-6519-472e-8c34-0474b0face51" />
    

When installed and created, open Unity.

# 2. How to install and use Thunderkit.

Thunderkit is important to grab the ATLYSS scripts to create maps. Without Thunderkit, you cannot create a map.

- To install Thunderkit in the Unity Editor, navigate to `Window > Package Manager`. Left of where it says `Packages: In Project` is the add icon. Press the icon and press `Add package from git URL...`
    - You will need to copy and paste this URL to the text window and click Add. -> https://github.com/PassivePicasso/ThunderKit.git
    
<img width="276" height="157" alt="image" src="https://github.com/user-attachments/assets/981782a2-09d8-46b2-aecc-761d5fbbb4f2" />

<img width="801" height="90" alt="image" src="https://github.com/user-attachments/assets/810785ee-2315-493b-8b04-2f73587cda85" />

    
- Once Thunderkit is installed, it will open up the settings window. From there, quickly navigate to `Import Configurations`, turn off `Import Addressable Catalog` (it does nothing anyways), and change `Import Project Settings` to `Everything`.
- 
<img width="1052" height="580" alt="image" src="https://github.com/user-attachments/assets/0dc4f0ff-d08f-4893-b848-00b24b633705" />

- Navigate to `Thunderkit Settings`, and enter the ATLYSS game path and executable (`.exe`) by using the `Browse` button. (You can find the executable and path by basically going into steam, right clicking ATLYSS and navigate to `Manage > Browse Local Files`). While you are there, check both `Generate Thunderkit Assets Project` and `Fix Local Disk Packages`
- Once you have done the previous step, press `Import`. Thunderkit will attempt to find and reference the ATLYSS scripts. When it tells you to restart project, restart it. (and if it tells you again, do it again). Once you have done restarting the project, you can check to see if the scripts have been installed by going into the Package Manager and seeing `ATLYSS 0.0.1 Custom`.

# 3. How to install and use AssetRipper

We're going to need the assets from ATLYSS into our Unity Project. In order to do this, we will use a tool called AssetRipper to obtain them.

- [Install AssetRipper 1.1.8](https://github.com/AssetRipper/AssetRipper/releases/tag/1.1.8) (`win_x64` if you are a windows user btw) as this version works the best. Extract it, and open up `AssetRipper.GUI.Free.exe` as this will open up on your browser with a command console. (Note this for later).
- Within AssetRipper, navigate to `File > Settings` and change `Script Export Format` to `Dll Export Without Remaining`, check `Save Settings to Disk` and then save.

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/3a0add13-acd5-4138-88dc-0e4c382940a5" />

- Next we would want to head to `File > Open Folder` to open the file explorer. In the file explorer, navigate to your ATLYSS Local Files (the main directory of ATLYSS) and click `Select Folder`. To make sure that it works, navigate to `View > Home` (or you can look at the command console).
- Once selected, navigate to `Export > Export All Files` and select a folder (Do not do this in the Atlyss directory. I recommend creating a new folder and naming it however you want), and once selected, press `Export Unity Project`. (watch the console go brrrrr. My take up to 2-5 minutes depending on your storage drive speed).

<img src="https://github.com/user-attachments/assets/64e90321-c46f-4dd9-b1c0-25007142857a" />

- When extracted, go to your file explorer and navigate to `[FolderName]\\ExportedProject` (basically where you put the ripped contents) and change `Assets` to `ATLYSS`. Inside the so-called "ATLYSS" folder, delete the `Editor` and `Plugins` folders (you can't do much with them, they're useless). And you are done. (Leave the file explorer open)

<img width="686" height="233" alt="image" src="https://github.com/user-attachments/assets/e792fc49-93f0-445f-b6bd-07ba13d967a8" />

<img width="879" height="538" alt="image" src="https://github.com/user-attachments/assets/d7376128-c3cb-49f1-aadf-fe0f5cec5aa7" />

# 4. How to put the ATLYSS assets in Unity.

This is pretty simple but will take a while to import.

- Once you are done with AssetRipper, go back to your Unity Project and navigate to `Assets` in the Project Tab.
- On your file explorer where you have the assets, navigate back to `ExportedProjects` and drag `ATLYSS` folder to the project tab on Unity. (This may take up to 5-10 minutes depending on storage device speed. Don't have a shit laptop, i'm serious.)

<img src="https://github.com/user-attachments/assets/153f4664-dcd6-440b-a1d0-1318967235c0" />

<img width="546" height="107" alt="image" src="https://github.com/user-attachments/assets/ae62a8bc-ca2f-4afc-8190-08b8bf5e7212" />

## (OPTIONAL) How to test if ATLYSS scripts work
- Once the ATLYSS folder is in unity, navigate to the `Scenes` folder in the `ATLYSS` folder. Go to `File > Build Settings` in unity, and drag all of the scenes into `Scenes in Build` and close the window. (do not Build or Build and Run)

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/c69e78df-615f-4de3-bc97-c3a0a13b83ac" />

- To test to make sure everything works, double click on `01_rootScene.unity` and press the play icon. If you see the main menu, good! (Ignore the black and blocky fire. That's because of the shaders that AssetRipper cannot decompile)

<img width="297" height="119" alt="image" src="https://github.com/user-attachments/assets/e87d8a08-e436-4fb0-9306-44d958b273ab" />


And there you go! You got Atlyss on Unity engine :3

# 5. Install Asset Bundle Browser (mapbundles)

Now that you have ATLYSS in Unity, we need to install Asset Bundle Browser for mapbundles and scriptable.

- Install Asset Bundle Browser by copying this link -> https://github.com/Unity-Technologies/AssetBundles-Browser.git and navigating to `Window > Package Manager` and adding a package from git URL.

<img width="826" height="90" alt="image" src="https://github.com/user-attachments/assets/d036e313-d731-4fc9-878e-c798af0c60a8" />

- Once installed, you want to keep in note of 2 file formats. `mapbundle` and `scriptable`.
  - `mapbundle`: basically what you need to load the map in Atlyss using MapLoader
  - `scriptable`: for creating custom quests, creeps, items, and skills.
- To use ABB, press a scene that you've created for a map and navigate to the `Inspector` on the right of Unity. Look at the bottom of the Inspector to see `Asset Labels`. On asset labels, the first box can be whatever the map name is, the second box will be for `mapbundle`. (If you are to create a `scriptable`, it should be named based on what you're trying to add as a custom entity or item or skill).

<img width="487" height="1032" alt="image" src="https://github.com/user-attachments/assets/e3e46fbd-623d-4a70-8be1-d91f4d015217" />


<img width="517" height="96" alt="image" src="https://github.com/user-attachments/assets/1f116b6d-69db-40a2-bbeb-0b5ca9f086bf" />

Note that Asset Bundle will produce random files as leftovers (example: `.manifest`). Please ignore these as they're insignificant. You should only put `[MapName].mapbundle` in your package.