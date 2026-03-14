This guide assumes that you already have a Thunderstore-based mod manager for *Risk of Rain Returns* installed and working.  
If not, follow [this guide](https://return-of-modding.github.io/ModdingWiki/Playing/Getting-Started/).  

**Notes**
- This is *not* a full tutorial for how to add a certain piece of content; you will have to figure out some things on your own.  
  - It is heavily recommended that you also have at the very least some basic programming experience from elsewhere, and are capable of searching for solutions to problems you come across.  
- Feel free to reference existing mods; they are a good resource!  
- Additionally, you should download and import the tools [listed here](https://github.com/ReturnsAPI/ReturnsAPI/wiki#for-new-modders).  
  - If you are unsure how to import mods, see the [**Importing the SampleMod**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Creating-a-mod#importing-the-samplemod) section below.  

<br>

---

### Preliminary

If you don't already have some kind of code editor installed, you should do so.  
(Notepad is *not* a viable editor.)  

<br>

### Mod folder location

In [r2modman](https://thunderstore.io/package/ebkr/r2modman/), the "Browse profile folder" button can be found in Settings.  
(If you are using a different mod manager, you will have to look for the button yourself.)  

<img width="512" height="280" alt="image" src="https://github.com/user-attachments/assets/4f04ea89-e0ba-4f55-820b-cf4b1b0f7825" />

<br>
<br>

You should open this folder in your code editor.  

<br>

### Importing the SampleMod

The SampleMod shows basic usage of some key functionality, and can be downloaded from [here](https://github.com/ReturnsAPI/ReturnsAPI/blob/main/SampleMod.zip).  

In r2modman, the "Import local mod" button can be found in Settings, under Profile.  
(Again, if you are using a different mod manager, you will have to look for the button yourself.)  

<img width="512" height="514" src="https://github.com/user-attachments/assets/e813a290-d1bc-4c11-9bf3-07e4698b4d8f">

<br>
<br>

Select the `SampleMod.zip` file and fill in the list of information (namely `Mod name` and `Author`).  

The mod should now be enabled and will run when you hit "Start modded".  

At this point you should start looking through the SampleMod code, and perhaps playing around with it.  
- `manifest-v2.json` can be safely deleted (if it exists).
- The mod loader supports hot reloading, allowing your changes to take effect in-game immediately when you save the file, without having to relaunch.
- If you're stuck, try dropping by the `#development` channel on the Discord server.  