### Part 1: Downloading a complete project from the Asset Store
You might need to make an Unity account to be able to download anything from the Asset Store
1. Either click the Asset Store tab or go directly to
2. Find the Roll-a-ball project from the Asset Store (https://assetstore.unity.com/packages/essentials/tutorial-projects/roll-a-ball-tutorial-complete-77198)
3. Click the big button to add it to your assets.
4. Create a new Unity project
5. Open up up Package manager from `Window - Package Manager`
6. Choose `My Assets` from the dropdown menu
7. Find Roll-a-ball from the list and download/import it.
8. Press play and make sure that you can control the game with arrow keys.

If you can't control the game, you might need to go to the top options bar and choose Edit->Project Settings-> Physics and set Simulation Mode to Fixed Update.
For some reason on TAMK machines, it defaults to "Script"

<img width="283" alt="Screenshot 2023-11-22 at 14 51 01" src="https://github.com/VapaaLassi/TAMKUnity2023/assets/117110618/72714c2f-efc9-4f78-b02c-a3126a21fd03">

<img width="953" alt="Screenshot 2023-11-22 at 14 48 05" src="https://github.com/VapaaLassi/TAMKUnity2023/assets/117110618/67770046-7e7a-4080-a596-68d18d1b1480">

### Part 2: Downloading assets to an existing project
1. Don't make a new project, keep the roll-a-ball scene open.
2. Download new sound assets from the Asset Store and listen to them through the Project window to see what you got.

Examples:

https://assetstore.unity.com/packages/audio/music/8bit-music-062022-225623

https://assetstore.unity.com/packages/audio/music/orchestral/free-fantasy-adventure-music-pack-118684

https://assetstore.unity.com/packages/audio/ambient/sci-fi/sci-fi-ambiances-234344

https://assetstore.unity.com/packages/audio/sound-fx/free-sound-effects-pack-155776

https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708

https://assetstore.unity.com/packages/audio/sound-fx/shooting-sound-177096

https://assetstore.unity.com/packages/audio/sound-fx/free-casual-game-sfx-pack-54116#content

### Part 3: Setting up the farm scene in Unity.
Before you start this part, make sure to close any Unity windows/projects you have open. Having Unity Hub open is fine.

For exercise 4, we need to download a project and patch it with a Unity package. The project download is a bit out of date, but that is often the case with tutorials or even some actual projects.

We can download the base of the project from here: https://github.com/gordon2012/tut-unity-barnblaster 

![image](https://user-images.githubusercontent.com/117110618/199089824-e7514a6b-a7d2-4ee7-8eb2-35eb29c3f748.png)

1. Click on the green Code-button and click "download ZIP". 
2. Extract the ZIP on your computer
3. Then click `File -> Open Project` in the Unity toolbar.
4. Add the new project by navigating to the folder where you extracted the ZIP-file. Go into the folder until you see folders called Assets, Library, Packages etc. 

![image](https://user-images.githubusercontent.com/117110618/199090713-1d9bf360-63c6-49ef-bba9-100cd97669e0.png)

5. When you click Select Folder, it should start loading the project, and ask about updating it to a newer Unity version. Usually this would be a very dangerous thing do, and you should definitely make backups before proceeding, but this time we will just say yes.
6. Find the scenes folder in the Project tab and open the Main scene. You should see a grassy ground, but everything else is missing. The project is broken, but no worry, we can download a package to fix that.
7. Download the package from [here](https://drive.google.com/file/d/1mcmceiI-6QDxrMRtFi4-jC7PAexpKObk/view?usp=sharing)
8. Then find the package from your downloads folder and double-click it. It should automatically open up Unity and show a popup that has all the changes that will happen. Press OK.
9. You should now see tractors and the barn appear. And if you press play, the scene should start moving and pressing Space will launch an animal. All of this will make a bit more sense when we move on to Exercise 4.
