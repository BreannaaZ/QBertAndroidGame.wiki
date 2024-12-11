# Recorded Tutorial Video (Overview, Demo, Code Tutorial):  
https://youtu.be/3K3GtdHFqYo?si=SAowsqECHBNN2S8c

My video includes a full tutorial as well after the overview and demo, covering everything written here and some additional details.

# Overview  
The platform focus of my app is Android Game Development. My app includes two main parts: 
* Android Studio Jetpack Compose with Kotlin for the app screens and firebase functionality (launching screen, statistics/leaderboard, and login).
* Unity with C# for the game itself.

### Game Details
For the game itself, I developed a retro arcade style game inspired by the arcade game Q*Bert. This game includes a map that is a pyramid of isometric cubes, that the player can move between. There is a life count for the player, giving the player 3 lives. The enemies are meteors that fly down the pyramid; if the player and meteor collide, the player loses a life. The player also loses a life from jumping off the map/going out of bounds. The objective of the game is to jump on every cube in the map; stepping on the cube will flip its color. One every map cube is stepped on, the player progresses to the next level. On subsequent levels, the meteor enemies spawn more frequently and move faster. If the player loses, the game resets. A score is tracked along with the level to save to statistics once the player loses.

### Other Screen Details
On the Android Studio Jetpack Compose end, I have multiple screens. The main screen includes a button to launch the Unity game. There is also a button and screen to sign out or login, create an account, and a screen to view statistics, which shows a global leaderboard of the top 10 games/players and the user's own game history. 

### Main Point
One of the main points of this app that extends/differs from what was covered in class was to learn about Unity mobile development and how to integrate it into an existing Android Studio app. This also included using intents. Here I used an intent to launch the built Unity app, but it can also be included as a library in your Android Studio App to package it all together and build at once.

# Getting started  
Describe the software development environment, the reader will need on his/her machine to complete your tutorial, including things like IDE version, dependencies, and jump off links on where to download, install tutorials, etc.
### Required Software
* Unity Hub and Unity 6: https://unity.com/download
You can download the newest Unity Hub version, I used Unity Hub 3.10.0, and through the Unity Hub you can download the Unity editor to start your project, which I used version 6000.0.25f1.  
Create the project and name it whatever you want, and for the project, select the one that best matches your goals; there are multiple presets. I used 2D Mobile. Also, go into your editor version on the UnityHub, click add modules, and add Android Build Support as a module.
![image](https://github.com/user-attachments/assets/caa2a4c3-d3cf-4a04-95a1-218fc2a15252)
![image](https://github.com/user-attachments/assets/fc49cbee-7c54-4674-9c9b-9748bbd2687d)


* VSCode for C# Development  
You can use an alternative for C# development as well, but VSCode was included in the Unity editor download and was the most convenient. You will use this to write scripts for your game objects in Unity.

* Android Studio Ladybug: https://developer.android.com/studio?gad_source=1&gclid=CKqG6dKNnooDFaKvxQIddv4KLg&gclsrc=ds  
Set up a simple empty project in Android Studio and use Jetpack Compose, let it build in Gradle.
![image](https://github.com/user-attachments/assets/d922f21a-d4a9-4648-95fd-75bafc516351)
It is important to take note of the API version you select here, so you can set the one in Unity to be the same. 

* Firebase: https://firebase.google.com/  
Set up a firebase project for authentication and firestore, and add both an android and unity part to it. Follow the instructions to integrate it into both, by writing the package name, adding the google_services json, etc. I added Firebase to Android Studio directly through Android Studio itself rather than manually adding everything as that was easier.

# Step-by-step coding instructions.  

## Android Studio
The android studio portion of the app will follow much of what we did in class. Once you create your project and have the main activity, you can create the main screen composable and other screen composables, for the login page, create account page, and statistics page. Pictured below is my setup for my different Kotlin files:  
![image](https://github.com/user-attachments/assets/6b3ba9de-63b0-4ec9-8e9b-6ffc38d3d3df)  
Note: I didn't end up actually using the UnityHandlerActivity here so that can be omitted. 
Here are my different composables for the screens. I passed the authViewModel to them: 
![image](https://github.com/user-attachments/assets/c574b771-5e4e-45e6-a57a-220643d0bc5b)
![image](https://github.com/user-attachments/assets/e4204cd9-ac6f-43e5-bf9c-703adf92d522)
![image](https://github.com/user-attachments/assets/02b8c3e6-434a-4ba7-b7f9-82ae44de5378)
![image](https://github.com/user-attachments/assets/84fa279e-a840-4eba-8a78-a4f2f27d5eda)
![image](https://github.com/user-attachments/assets/a019a9f5-e4a6-4b22-8638-0c41c9ec4bba)

The code for the composable functions themselves isn't really anything new from what we covered in class, so I will not go into detail in this tutorial; to see the code in more detail for them, view my recorded video or my GitHub repository. 

In my MainActivity, I initialize Firebase and my view model, and call my AppNavigation composable, which has the main composable as the landing screen.
![image](https://github.com/user-attachments/assets/5f9921ae-cfd6-484b-abee-631689b0873d)

The main new thing I added here from what was covered in class was using an intent to launch my Unity game from the Android Studio app. Here is my function to do that, which takes the package name of the Unity app, which you could find in your Unity project in player settings. The flags here are used to track the unity activity.   
![image](https://github.com/user-attachments/assets/551d4ce5-fe20-47f6-b046-85e8bc973119)  
You can then call intent this to launch the game from a button press like so:  
![image](https://github.com/user-attachments/assets/fe8bbeea-b88b-4a79-aefd-1e7944f77aa9)  
Make sure to declare the context before this with something like: val context = LocalContext.current as? MainActivity

My AuthViewModel includes all the functions to handle authetication and firestore statistics handling. For example here is the function to add a new user to the firestore database:
![image](https://github.com/user-attachments/assets/02c7dd67-8258-4d07-90f3-f9a957658eab)
And here are the variables I set in my AuthViewModel, which I observe in my main composable and statistics screen.   
![image](https://github.com/user-attachments/assets/3cb27459-ff54-405c-9dce-a2b0de546091)  

Once all your composables, navigation, unity integration, etc., are all prepared, you can simply build the app to your phone and run it! Make sure the Unity game is built first so you can actually start it from the main screen.

## Unity
There are numerous tutorials online for developing simple games in Unity. There are a few main things to know for developing in Unity. Once you have the project created, first configure the settings to be correct. Go into file > build profiles > and change the platform from the default Windows to Android. Then go into edit > project settings > player and customize the company name and product name. Find the package name here as well and take note of it; this will be important to be able to launch the Unity game from the Android Studio built app. Also scroll down and set the API version to the same as the Android Studio project. In configuration, change scripting backend to ILC2PP, and make sure ARM64 is checked. Change the input manager to old, since it cannot be both for building on mobile (unless you want to use the new one, but my game uses the old system).
![image](https://github.com/user-attachments/assets/4e1df2e3-2d77-48ae-a96a-5093edebe06a)  

Now you are ready to actually build the game. Firstly name the scene you are working in. Then I recommend going into the assets and creating a folder for scripts and sprites. Plan out your game and add any assets you will be using to the sprites folder, you can find free game assets online through sites like OpenGameArt.org or Itch.io. Add things here such as sound bytes, player or enemy sprites, game textures, background images, animations, etc. 
Once you have all these resources prepared, you can start adding things to the scene and positioning everything. Drag in a background, your player sprite, etc. Dragging in sprite sheets will automatically create an animation for you. Make sure to position everything in view of the camera, and you can open the game tab view to see how it looks like on the player's screen. In the scene you can also right click to create empty objects to just hold scripts like your game controller and also add a UI with the TextMeshPro package that will install. The inspector on the right will let you further customize and modify game objects that you create/drag in.  
![image](https://github.com/user-attachments/assets/80301785-a090-444f-a98f-55c11bc19446)  
![image](https://github.com/user-attachments/assets/713d34ef-2b20-48ac-9795-081176d11146)

There are a few important notes for some game objects. If you want to add functionality for objects to collide, like the player and enemy, in the inspector add a component to them to add a collider. You can resize the collider in the scene window to fit the object best. Make sure to check the enemy for "isTrigger" and add a rigidbody component to your player as well- disable gravity on this so the player does not fall through the scene. Now you are ready to start adding scripts to your game object!
![image](https://github.com/user-attachments/assets/c609849d-d2da-4037-be00-5bf4bde76354)

In the scripts folder you create in assets, right click and create a MonoBehavior script. You can create different ones for the different game functions and objects. The two main scripts in my game are the GameController, which I attatched to an empty object, and the Player script which I added as a component to the Player. The GameController has a reference to the Player. The player script mainly handles player movement, animation, and collisions, and the GameController handles resetting/progressing the game, spawning enemies, tracking score and lives, etc. Shown is my VSCode editor with the GameController open: 
![image](https://github.com/user-attachments/assets/b3b8a743-7ba1-4dbe-a091-1a264f297f61)

In the game scripts, there are a few key things to know. The Awake() function is called only once at initialization, and Start() is called when the script is enabled, and Update() is called continuously; Update() is your main game loop that you will want to add actions that will constantly be occurring (ex. checking and handling input). Firstly in your scripts make sure to initialize all your variables and other components the script will depend on. You can then assign/set them in the Awake() or Start() function using variable_name = GetComponent<ComponentName>(); or variable_name = FindObjectsOfType<>(ObjectName); to set variables to other objects in the scene or set variables to components on the object (ex. in player you want to get the player's renderer component to handle enabling/disabling it, flipping it, etc.).  
![image](https://github.com/user-attachments/assets/1c443d09-a860-4c76-bee0-4a1ddeb5eb42)  

Now, just add functions as you need to handle your game, such as checking for a win/loss, checking for input, etc., and call these in Update(). This is how I get swipe input:  
![image](https://github.com/user-attachments/assets/cc1df90f-2f97-43d6-92c9-a0db39908361)  

Another important function Unity provides is checking for a collision trigger, which I have here to check if the player collides with an enemy:  
![image](https://github.com/user-attachments/assets/c744f4a6-399b-4a40-8794-fcdcf8f22bbd)  

You can also use coroutines to do things like wait a certain amount of time before performing some actions; this is explained more in my video linked at the top. I used this to add delays to the player respawning to show the explosion animation, and to add a delay to show the game over/next level screen before resetting/starting a new level.

Since most of the rest of my code here is just specific game controller functions for my own game, I will not include it all in this tutorial, since I assume you would be making your own customized/personal game rather than an exact copy of this one. To view all of this Unity game code however, you can see my linked video at the top which goes into more detail, and my GitHub repository in the unityProject folder where my scripts are held.

You can test your game through the game view / editor by pressing play at the top. If you only have it setup for mobile input and you want to test it through the editor, you can download Unity Remote 5 on your phone and connect it to your desktop with a USB, and it will run it on your phone to take input when you press play. The console will show all print statements, debug statements, errors, etc.

When you are finally ready to build your app, you can build it directly to your phone by going to file > build profiles > build and run. The initial build will take pretty long (mine took 20 minutes!) but subsequent builds will be faster. Make sure your phone is connected to your desktop for this. Then, the game will be built on your phone as an app that you can play, and Unity will display the logcat output for it. 

To integrate it into your Android Studio app, you want to check off Export project and export it to some folder. You can then import this into Android studio from that folder. It will include two main parts, launcher and unityLibrary. You can use launcher to directly build and run the app from android studio, or use unityLibrary to use it as a library in an existing native android app and add onto it your own features, screens, etc in Android Studio. 
There are many problems and bugs that can pop up when trying to integrate the Unity game as a library into an existing android app, so I ended up having to just build it directly to my phone separately.   
![image](https://github.com/user-attachments/assets/c7af6d73-b11a-4fba-98a7-08ced498db0b)  

# Further Discussion/Conclusions.  

### GitHub Repository: https://github.com/BreannaaZ/QBertAndroidGame 

### Unity Android Integration
To learn more and achieve Unity integration as a library to your existing native android studio app, there are many different resources. However, this can be difficult and come with many bugs; mine had too many bugs with gradle and resources not being found so I had to build both separately rather than achieving this integration properly. But when the bugs are fully fixed you can read this documentation and follow these tutorials:  
https://discussions.unity.com/t/integration-unity-as-a-library-in-native-android-app/744894  
https://developer.android.com/games/engines/unity/build-in-unity  
https://docs.unity3d.com/6000.0/Documentation/Manual/UnityasaLibrary-Android.html  
https://medium.com/xrpractices/embedding-unity-app-inside-native-android-application-c7b82245f8af

### Data Passing
There are multiple ways you can pass data between your Android Studio app and the Unity activity if you implement Unity as a library to the Android Studio app. You can use intents and broadcasts, which are explained in some of the tutorials, as well as here: https://discussions.unity.com/t/send-data-from-android-to-unity/207176  
One thing I also tried, but didn't end up using (I used firestore to communicate data instead), is saving data to a file in one part of the app that you can then read from in the other.  

### Bug Fixes
There is one major bug right now with using Unity and Firebase, that will cause it to not work once built to your phone (although it will work in the editor). It will cause errors stating that Firebase could not be initialized. The solution to this is to make sure you add iOS build support as a module to your Unity editor version (even if you are only using Android!). This will ensure the files are built and named properly, otherwise your Android file for firebase will be empty...
![image](https://github.com/user-attachments/assets/a6a7c412-1f78-4bc3-bdca-e978b0d70e7f)

Another bug that may cause your Unity app to fail on your phone but not in the editor is improper initialization of game objects, if you have a dependency loop, so make sure multiple objects do not require an instance of each other before they can be initialized. I would also recommend building and testing your game to your phone multiple times during development, not just at the end, or it will be a lot harder to find and fix issues like these, since your game may run fine in the editor but not when built to your phone (they are completely different environments after all!).

# See Also Section:  
* Unity Development Documentation / Guide 
  *     https://developer.android.com/games/engines/unity/start-in-unity 
* Unity and Android Studio Integration Tutorial  
  *      https://discussions.unity.com/t/integration-unity-as-a-library-in-native-android-app/744894
  *      https://developer.android.com/training/basics/intents/sending  
* Firebase and Android Studio + Unity
  *      https://firebase.google.com/docs/unity/setup 
  *      https://developer.android.com/studio/write/firebase 
* Android Studio Jetpack Compose/Kotlin
  *      https://developer.android.com/jetpack?gad_source=1&gclid=CKXC6aWLnooDFcW8xQIdNHMBdw&gclsrc=ds 
* Assets credits are included in my GitHub repositories’ read me. 


