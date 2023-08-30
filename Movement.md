# Movement
There are 2 movement options in the game:

## Click/Tap Movement
The click/tap movement is using the Movement Arrows located in the scene. If the mobile option is selected in the Player Controller script on the player object, the rotation joystick will still appear to allow for camera movement, however the movement joystick will be hidden.

## Free Movement
The Free movement is used with 2 Joysticks on screen in mobile mode. These are in the canvas under Joysticks parent. Mobile option must be selected in the Player Controller script.

## Other Notes

### Camera Rotation
If the range of motion is not enough on the camera you can adjust the min and max values on the Mouse Look script on the player object

### Stair Movement
The player moves up and down the stairs using a Character Controller object which acts as a Rigid Body. This has stair movement built into it. No values have been adjusted from the default