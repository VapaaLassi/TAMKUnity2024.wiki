Let’s start programming. This will be lots of “copy some code, then modify it slightly”. But the good thing is that it is already “real” programming, that’s what I do all the time. You don’t have to understand all of it, but try to understand some of it.

So, to massively simplify programming, it's like working with a trained dog. There's specific commands the dog knows and when you say them correctly the dog will do what you expect. The problem is that you don't speak the language the commands are in. So you will have to be way too precise with every letter to make sure the computer understands what you are trying to say. The smallest error means that the computer won't do anything or throws out a red error message. So that means all capital letters, ()- and {}-symbols and so forth need to be exactly correct for anything to work.


First up, let’s make it so that pressing a button makes a sound, already very useful for games like Untitled Goose Game. Let's start a new project and [install this unity package](https://github.com/VapaaLassi/TAMKUnity2022/raw/main/PlayerController.unitypackage) to it.

There's no ready-made scene for this exercise, you can just add a floor to the scene and drag the HeroCube-object from the project window into the scene. HeroCube is the Player object, it was just given a silly, confusing name for no reason. (Which is often the case in many game projects)

1. You should add a new script from the New Component-button to the Player object. You can call it PlayerSounds. Also, add an Audio Source to the object and add any AudioClip sound effect to it.

![image](https://user-images.githubusercontent.com/117110618/199428979-2efcec38-f44f-45e7-ad33-92a457988a36.png)

2. Modify this code so that instead of Space, a sound is played when the player presses some letter on the keyboard.
3. Then make it so there’s two different sounds you can make. For this we will need a parameter. So between PlayerSounds and Start, we should add a slot for an AudioClip.
 

    <img width="428" alt="Screenshot 2023-11-23 at 11 45 31" src="https://github.com/VapaaLassi/TAMKUnity2023/assets/117110618/73be39bd-19fd-486e-b932-a019a623ae3a">

4. Now if you open the editor, you should see a slot for an Audio Clip in the PlayerSounds component, which is called otherSound. Having the word 'public' before AudioSource is critical, it makes it so that it can be modified from outside the script. Add a sound to there. 
5. Then copy the code for playing a sound when pressing a button, but instead of using just `Play()`, change it to `PlayOneShot(otherSound)`, also change which key makes the sound play. Now you should be able to play two different sounds when you press different buttons.

Next up let's learn how to use Unity's existing functions to play sounds. Let’s make a sound when something hits something else. 

The following function will make the attached AudioSource play a sound. And it will make sound when it collides _with anything._ Which isn't usually that useful, but works fine right now.

![image](https://user-images.githubusercontent.com/117110618/199465817-45d72be6-4de7-4a42-9c06-2a43828b2d2b.png)

7. So, add that function to the PlayerSounds script and test it out. You should hear a sound when the game starts as the cube drops down.
8. Create an object you can move into and make sure you hear a sound when you bump into it.
9. Then create a new object (with a distinct shape) and add a new script object to it (for example, MakeSoundOnHit) and make it work so that whenever anything hits that object, it makes a different sound than the player object. Test that it works.

Often sounds are not just associated with physical objects, so for that we have triggers. Triggers are essentially invisible zones that know when something enters them. There's a similar event as `OnCollisionEnter `for Triggers, it's called `OnTriggerEnter`. 

![image](https://user-images.githubusercontent.com/117110618/200488682-aaee9e82-12c9-4fde-b7a0-e9d2974bc592.png)

Note that unlike in OnCollisionEnter, the type of object in the brackets is **_Collider_**, instead of `Collision`, this is very important to get right as it's the difference between something happening and nothing happening.

10. Create a new cube object (MusicTrigger), increase it scale a bit, and click the `IsTrigger` toggle button on the Box Collider component. This makes it so the player can go right through the object and also makes it so the `OnTriggerEnter`-function happens.

![image](https://user-images.githubusercontent.com/117110618/200489202-7409d088-272c-4596-8cf1-0955a9de9e14.png)

11. Now, let’s make a thing where a song starts playing when you enter a trigger, so add a piece of music to an AudioSource in the new MusicTrigger cube and then add the `OnTriggerEnter`-function in a new script called PlayMusicOnTrigger, for example. Remember to turn off **Play on Awake** on the new audio source and instead, play the music from the script. Try it out.

12. Then let's make it so the music pauses when you exit the cube. For this we will need a new function called `OnTriggerExit`. So in your new object add an AudioSource with any piece of music attached to it. There is function called `Pause()` for AudioSources, use that and `OnTriggerExit` to make it so that the music starts playing when you move inside the new cube and pauses when you go out of it. 

Finally let’s make the audio change based on something changing in the game. There's a few things are needed to make this happen. This far we've always done `GetComponent<AudioSource>().Play();` to play a sound. This is not very elegant, every time we want to play a sound, we ask the game object for an AudioSource and tell it to play. We can make this better and also make a few new things possible. When we added a second sound to a button at the beginning of the exercise, we added an AudioClip as a parameter and added a new audioclip in the Unity Editor. We can do the same with an AudioSource. 

13. Add `public AudioSource collisionSound` to the PlayerSounds script and save it, we should see in the editor that an AudioSource parameter has been added.

![image](https://user-images.githubusercontent.com/117110618/200545962-f07e573f-467c-445b-bb1a-aea2e489db50.png)

14. We can add the AudioSource by hand by just dragging the AudioSource from right under it or we can do that automatically to save us the trouble. In the `Start()`-function we already set a Rigidbody to a parameter, so we can do the same for an AudioSource, by adding `collisionSound = GetComponent<AudioSource>();` to the `Start()` script. After this we no longer need to ask for the AudioSource every time, we can just use `collisionSound.Play()` instead.


### TODO: Replace this with a floor area that changes the player's movement sound

The next section is a bit unintuitive and should be considered an extra task, we'll go through it in class on the second week's Wednesday:
We can also modify the AudioSource from a different script. So, the PlayerSounds logic keeps playing the assigned AudioClip everytime we collide with anything. So, what happens if we change the audioclip that is played from somewhere else? 

The PlayerController-script is counting collisions so we could for example change the collision sound after 5 collisions.

15. This time we will be editing a different script. Which is the PlayerController, you can find it from the HeroCube-object. It is currently missing a way to access the AudioSource. You can add it as a public parameter (or do the trick from step 14 and set it by doing `audioSource = GetComponent<AudioSource>();` within the brackets of the `Start()`-function.

16. We can use an `if`-statement to change the sound after 5 collisions. So, for this example add `if(collisions > 4)` to the `Update()`-function of the PlayerController-script.

![image](https://user-images.githubusercontent.com/117110618/200494416-9a5fd93b-88ae-4d22-9555-5efb5de2e8c6.png)

17. Then within the {}-brackets of that `if`-statement, change the clip of the collisionSound-AudioSource, with `audioSource.clip = yourClip`. (yourClip is just a placeholder for some new clip you add to the script)
18. Now, after 4 collisions the collision sound should change to your new sound. 


