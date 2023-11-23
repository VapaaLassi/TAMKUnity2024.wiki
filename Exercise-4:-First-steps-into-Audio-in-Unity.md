## Before you start
If you press spacebar and the animals just fly through the tractors, instead of colliding, go to the top options bar to Edit->Project Settings-> Physics and set Simulation Mode to **Fixed Update**!

For some reason on TAMK machines, it defaults to "Script"

<img width="283" alt="Screenshot 2023-11-22 at 14 51 01" src="https://github.com/VapaaLassi/TAMKUnity2023/assets/117110618/72714c2f-efc9-4f78-b02c-a3126a21fd03">

<img width="953" alt="Screenshot 2023-11-22 at 14 48 05" src="https://github.com/VapaaLassi/TAMKUnity2023/assets/117110618/67770046-7e7a-4080-a596-68d18d1b1480">


# The actual Exercise
So when that is working as it should, we can move on to a ready-made tutorial:

https://www.kodeco.com/3713986-unity-audio-tutorial-getting-started

You should already have the project setup from Exercise 3, so you can start following the instructions right away.

Notes:
* Setting Spatial Blend higher could be necessary to hear the effects of changes to the sound of the tractors.
* You might encounter a very typical bug in the barn game object when adding a victory sound. Check closely the components of the object and the name of the function in the barn script that you add the sound playing code to. You might need to find the isTrigger-toggle on the barn collider, and turn it on.