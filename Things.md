The basic game entity in the Elation Engine is the Thing.  Everything in your game world is a Thing, and all Things inherit from elation.engine.things.generic which handles much of the underlying object initialization, event management, etc.  The core engine includes some basic Thing types, and your game can augment these with any additional Thing types specific to your game.


## Core Thing Types ##
* [generic](Things_Generic)
    * [sector](Things_Sector)
    * [terrain](Things_Terrain)
    * [controllable](Things.Controllable)


## Example game-specific types ##

* celestial
    * [star](Things_Star)
    * [planet](Things_Planet)
    * [blackhole](Things_Blackhole)
* [road](Things_Road)
* [building](Things_Building)
* [vehicle](Things_Vehicle)
   * [airplane](Things_VehicleAirplane)
    * [car](Things_VehicleCar)
    * [spaceship](Things_VehicleSpaceship)
    * [turret](Things_VehicleTurret)


## Example Thing ##
```javascript
elation.component.add("engine.things.turret", function() {
  this.init = function() {
    this.defineProperties({
      'turret.firedelay':       { type: 'integer', default: 2000 },
      'turret.pitch':           { type: 'angle', default: 0 },
      'turret.yaw':             { type: 'angle', default: 0 },
      'turret.maxpitchdegrees': { type: 'angle', default: 90 },
      'turret.minpitchdegrees': { type: 'angle', default: -44 }
    });
    this.defineActions({
      'pitch': this.pitch,
      'turn': this.turn,
      'fire': this.fire
    });
    this.defineEvents({
      'fire', 
    });
  }
});
```