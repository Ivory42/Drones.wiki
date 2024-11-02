# ADrone Methodmap
The drone methodmap wraps around the core entity that handles the drone. Drones hold seats and weapons that determine their functionality, each having their own sub properties that can be modified.

## Properties
### General Properties
* CanMove (bool) - If true, allows this drone to move from player input. Drone cannot move from player input when set to false.
* CameraHeight (float) - Determines the height offset for the attached camera on this drone.
* NoHud (bool) - If true, the default drone hud will not render for the pilot of this drone.
* Alive (bool) - Determines whether or not this drone is alive. This is handled by the core plugin and generally does not need to be modified.
* MaxSpeed (float) - Maximum speed for this drone when moving from player input.
* Acceleration (float) - Rate at which the drone's speed changes by when moving.
* Deceleration (float) - Rate at which this drone's speed changes by when not moving.
* TurnRate (float) - Rate, in degrees per second, that this drone turns towards the player's view angles.
### Components
* Pilot (ADronePlayer) - Player currently piloting this drone. (Note: Once multi-seat functionality is implemented, this will return the occupier of the pilot seat rather than be a modifiable property).
* Weapons (FComponentArray) - Array of weapons associated with this drone. Wraps an ArrayList

## Methods