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
* UsePlayerAngles (bool) - If true, this drone will turn towards the pilot's view angles.
* Team (TFTeam) - Team this drone is associated with. This will generally be the team of the pilot.
* MoveType ([EMoveType](https://github.com/Ivory42/Drones/wiki/EMoveType)) - The movement type of this drone. Determines how the drone will behave when piloted.

### Helo Properties
* HeloChangePitch (bool) - If true and a helo drone, this drone will match the player's pitch angles.
* HeloChangeRoll (bool) - If true and a helo drone, this drone will update roll angles while moving side to side.
* HeloVerticalAxis (bool) - If true and a helo drone, this drone will move vertically based on the world vertical axis, rather than the drone's up vector.

### Components
* Pilot ([ADronePlayer](https://github.com/Ivory42/Drones/wiki/ADronePlayer)) - Player currently piloting this drone. (Note: Once multi-seat functionality is implemented, this will return the occupier of the pilot seat rather than be a modifiable property).
* Weapons ([FComponentArray](https://github.com/Ivory42/Drones/wiki/FComponentArray)) - Array of weapons associated with this drone. Wraps an ArrayList
* Seats (ArrayList) - Array of seats associated with this drone. As of now this only supports a single pilot seat.

## Methods
* [GetComponents](https://github.com/Ivory42/Drones/wiki/ADrone.GetComponents)
* [SetComponents](https://github.com/Ivory42/Drones/wiki/ADrone.SetComponents)
* [GetDisplayName](https://github.com/Ivory42/Drones/wiki/ADrone.GetDisplayName)
* [GetInternalName](https://github.com/Ivory42/Drones/wiki/ADrone.GetInternalName)
* [GetConfig](https://github.com/Ivory42/Drones/wiki/ADrone.GetConfig)
* [GetCamera](https://github.com/Ivory42/Drones/wiki/ADrone.GetCamera)
* [Occupied](https://github.com/Ivory42/Drones/wiki/ADrone.Occupied)
* [Destroy](https://github.com/Ivory42/Drones/wiki/ADrone.Destroy)