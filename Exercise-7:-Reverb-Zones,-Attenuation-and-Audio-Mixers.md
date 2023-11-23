You can continue from Exercise 5 or start a new project with this PlayerController package installed.

1. Add a sound to the FootStep function in the PlayerController.
2. Add a Reverb Zone or two, play around with the Reverb Zone distances and settings, as well as the player Audio Source Reverb Zone Mix settings.
3. Add a new mixer for sound effects and music. Set that mixer to all the relevant audio sources.
4. Add some attenuations to the mixers and see how they work.
5. Try out changing mixer group parameters from a script. This requires adding a new parameter to the group, setting the parameter as exposed and giving it a reasonable name. Then you can get the MixerGroup from the AudioSource and use the mixerGroups [SetFloat-function](https://docs.unity3d.com/ScriptReference/Audio.AudioMixer.SetFloat.html) to change it. 