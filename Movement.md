# Movement
There are 2 movement options in the game:

## Click/Tap Movement
The click/tap movement is using the Movement Arrows located in the scene. If the mobile option is selected in the Player Controller script on the player object, the rotation joystick will still appear to allow for camera movement, however the movement joystick will be hidden.

## Free Movement
The Free movement is used with 2 Joysticks on screen in mobile mode. These are in the canvas under Joysticks parent. Mobile option must be selected in the Player Controller script.

## Code Editor Vs Live Code

If we are in the unity editor, it will always return PC. Therefore there is now code for the unity editor vs the live version. both pieces of code are the same, except 1 is checking the unityeditor and one is checking the system its on. 

Here is what it looks like in the code:

![image](https://github.com/JadenCooper/BogBuddiesToilets/assets/78123942/722cdd14-a231-4fe1-bf82-4665684c72f8)

There is currently 3 instances of this...
1. MouseLook.cs script

![image](https://github.com/JadenCooper/BogBuddiesToilets/assets/78123942/69a455bd-15c8-4353-90c1-d72ae90f73d9)

2. MouseLook.cs script

![image](https://github.com/JadenCooper/BogBuddiesToilets/assets/78123942/8ef46418-87c9-4ff8-b001-f4c4c78cb7f5)

3. PlayerController.cs script

![image](https://github.com/JadenCooper/BogBuddiesToilets/assets/78123942/32fbf32e-b7d6-4ce8-a552-b7301e28c0d4)

## Other Notes

### Camera Rotation
If the range of motion is not enough on the camera you can adjust the min and max values on the Mouse Look script on the player object

### Stair Movement
The player moves up and down the stairs using a Character Controller object which acts as a Rigid Body. This has stair movement built into it. No values have been adjusted from the default