# enum struct FDroneComponents
Associated components with a drone's core entity. This includes model names and sounds.

## Properties
* `FObject Camera` - Camera entity used by players piloting this drone.
* `FObject Model` - Core entity used by this drone.
* `char ModelName` - Directory of the model this drone uses.
* `char DestroyedModel` - Directory of the destroyed model this drone uses, if applicable.
* `char ExplodeSound` - Directory of the sound used by this drone when it explodes.
* `char ExplodeParticle` - Particle to use when this drone explodes.

## Methods
* [GetModel](https://github.com/Ivory42/Drones/wiki/FDroneComponents.GetModel)