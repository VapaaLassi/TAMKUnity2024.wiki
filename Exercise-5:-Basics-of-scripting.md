Let’s start programming. This will be lots of “copy some code, then modify it slightly”. But the good thing is that it is already “real” programming, that’s what I do all the time. You don’t have to understand all of it, but try to understand some of it.

So, to massively simplify programming, it's like working with a trained dog. There's specific commands the dog knows and when you say them correctly the dog will do what you expect. The problem is that you don't speak the language the commands are in. So you will have to be way too precise with everything to make sure the dog understands what you are trying to say. The smallest error means that the dog won't do anything.

You can also teach the dogs new commands, but thankfully that's a lot faster with computers.



First up, let’s make it so that pressing a button makes a sound, already very useful for games like Untitled Goose Game. Let's expand on the Roll-A-Ball base project from before, you can try to find it and open it up again, or create a new project and import it again.

1. You should add a new script from the New Component-button to the Player object. You can call it PlayerSounds. Also, add a Audio Source to it and add any AudioClip sound effect to it.

![image](https://user-images.githubusercontent.com/117110618/199428979-2efcec38-f44f-45e7-ad33-92a457988a36.png)

2. Modify this code so that instead of Space, a sound is played when the player presses some letter on the keyboard.
3. Then make it so there’s two different sounds you can make. For this we will need a parameter. So between PlayerSounds and Start, we should add a slot for an AudioClip.
 
![image](https://user-images.githubusercontent.com/117110618/199431159-aac37a0d-4813-4118-ba36-3764ef8de0c6.png)

4. Now if you open the editor, you should see a slot for an Audio Clip in the PlayerSounds component. Add something there. 
5. Then copy the code for playing a sound when pressing space, but instead of using just `Play()`, change it to `PlayOneShot(otherclip)`, also change which key makes the sound play. Now you should be able to play different sounds when you press different buttons.

6. Next up let's learn how to use Unity's existing functions to play sounds. Let’s make a sound when something hits something else. 

The following function will make the attached AudioSource play a sound. And it will make sound when it collides _with anything new._ Which is probably not exactly what we usually want.
![image](https://user-images.githubusercontent.com/117110618/199465817-45d72be6-4de7-4a42-9c06-2a43828b2d2b.png)

There's three different versions of OnCollision. They are OnCollisionEnter, OnCollisionStay and OnCollisionExit.

If we want the sound only to happen when it hits a specific type of object, we can use tags to make that happen. 

Let’s learn about the difference between triggers and colliders and make sounds for both.

Let’s make a thing where a song starts playing when you enter a trigger and stops when you exit it.

Finally let’s make audio play based on some criteria in the game, like how many points you have.
