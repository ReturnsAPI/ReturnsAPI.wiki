This guide assumes that you already have a Thunderstore-based mod manager for *Risk of Rain Returns* installed and working.  
If not, follow [this guide](https://return-of-modding.github.io/ModdingWiki/Playing/Getting-Started/).  

**Disclaimer**  
This is not a full tutorial for how to add a certain piece of content; you will have to figure out some things on your own.  
Feel free to reference existing mods; they are a good resource!  
Additionally, you should download and import the tools [listed here](https://github.com/ReturnsAPI/ReturnsAPI/wiki#for-new-modders).  
- If you are unsure how to import mods, see the [**Importing the SampleMod**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Creating-a-mod#importing-the-sample-mod) section below.  

<br>

---

### Preliminary

If you don't already have some kind of code editor installed, you should do so.  
(Notepad is *not* a viable editor.)  

<br>

### Importing the SampleMod

The SampleMod shows basic usage of some key functionality, and can be found [here (TODO)]().  

In [r2modman](https://thunderstore.io/package/ebkr/r2modman/), the import button can be found in Settings, under Profile.  
(If you are using a different mod manager, you will have to look for the import button yourself.)  

<img width="512" height="514" alt="image" src="https://github.com/user-attachments/assets/e813a290-d1bc-4c11-9bf3-07e4698b4d8f" />

Select the `SampleMod.zip` file, fill in the list of information (namely `Mod name` and `Author`), and hit "Import local mod".  

<br>

At this point you should start looking through the SampleMod, and perhaps poking around with it.  
The mod loader supports hot reloading, allowing your changes to take effect in-game immediately when you save the file, without having to relaunch.  