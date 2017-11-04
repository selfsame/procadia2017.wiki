# Game Ideas

## Twin Stick Dungeon Shooter

inspiration
* Nuclear Throne
* Enter the Gungeon

Player descends into a 'dungeon' of generated levels. The player can move with WASD keys. Player weapons are directional, controlled by the mouse.

### Monsters are randomly generated from component body parts

Body parts are connected at attachment points.  There's a basic body plan of head, torso, limbs, and feet.  Parts are declared with code that describes their assets, attachment points, and behaviour.  A monster generator assembles them based on a point budget coresponding to the current levels difficulty.

### You become what you kill

Killing a monster turns you into that monster.

# Systems

* Level generator
  * uses [WFC](https://selfsame.itch.io/unitywfc) with a range of level styles
  * contains `spawn points` which are used to place the player, monsters, exits, etc.

* [Monster/Player](Player-Monsters) system
  * uses a set of parts to construct an entity, that can be controlled by player input or the `head` component
  * library for describing part components (possibly just a data map for each part?)

* Parts

* Graphical assets
  * level tile sets
  * monster parts/animations
  * projectiles and particle effects

* UI/HUD/Menus


![proc](https://user-images.githubusercontent.com/2467644/32150844-e49ede82-bced-11e7-84c5-54bf47cc6371.png)