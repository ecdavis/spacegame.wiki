# Environment

## Solar Systems
 * Created at server start based on Solar System definition.
 * Solar Systems contain a number of Celestials.
 * Solar Systems connected by Links.
 * Solar Systems have an internal coordinate system.

## Links
 * Created at server start based on Link definition.
 * Bi-directional connection between two Solar Systems.

## Celestials
 * Physical location within a Solar System.
 * Celestials have a coordinate within the Solar System (x, y, z) - units are 0.01 AU.
   * Example: Sol has coordinate (0, 0, 0), Earth has coordinate (100, 0, 0), Mars has coordinate (0, 152, 0)
 * Celestials have an internal coordinate system.
 * Celestials have a physical radius.
 * Celestials have a physical mass.
 * Celestials have a warp radius.

### Static Celestials
 * Created at server start based on Celestial definition.
 * Discrete astronomical bodies: stars, planets, moons, etc.

### Dynamic Celestials
 * Created dynamically during runtime based on rules in Solar System definition and Dynamic Celestial definition.
 * Dynamic Celestials can collapse when a particular condition is met.
   * Expiry Collapse Condition: the Dynamic Celestial will collapse a certain amount of time after it was created.
     * Example: wormholes.
   * Exhaustion Collapse Condition: the Dynamic Celestial will collapse when it no longer contains any Entities.
     * Example: resource sources.
   * At the time of collapse, any Dynamic Entity inside the Dynamic Celestial will be destroyed.
 * Wormholes.
   * Maximum one wormhole per Link in Solar System at any given time.
   * Minimum one wormhole per Solar System at any given time.
   * Bi-directional - a wormhole celestial in one Solar System has a corresponding wormhole celestial in the connected Solar System.
 * Resources sources: asteroid clusters, ice fields, gas clouds, etc.


# Entities
 * Physical, interactable object within a Celestial.
 * Entities have a coordinate within their Celestial (x, y, z) - units are 1 KM.
 * Entities have a physical radius.
 * Entities have a physical mass.

## Dynamic Entities
 * Created dynamically during gameplay based on Dynamic Entity definition.
 * Dynamic Entities can be destroyed but cannot be harvested.
 * Dynamic Entities have a physical velocity.
 * Dynamic Entities can contain items in a cargo hold or in a fittable slot.
 * Examples: ships, beacons, towers.

### Fittable
 * Dynamic Entities have a number of slots which Modules and/or Subsystems can be installed in to modify stats and/or behavior.
 * Some dynamic entities may have zero fittable slots.
   * Example: beacons.

### Pilotable
 * Some Dynamic Entities are marked as Pilotable.
   * Example: ships.
 * Pilotable Dynamic Entities may be entered by a pilot and controlled through direct commands.

### Anchorable
 * Some Dynamic Entities are marked as Anchorable.
   * Example: beacons, towers.
 * Anchorable Dynamic Entities may be anchored in space by a pilot.
   * Anchored Dynamic Entities are immovable (i.e. cannot jump, warp, or thrust).
   * Anchored Dynamic Entities are permanent until destroyed (i.e. permanent over server reboot)

## Static Entities
 * Created at start based on Static Entity definition **or** created dynamically during runtime based on rules in Dynamic Celestial definition and Static Entity definition.
 * Static Entities can be harvested but cannot be destroyed.
 * Examples: asteroids, ice chunks, gas pockets.
 * Note: stars, planets, moons, etc. are not interactable and therefore not Static Entities.


# Items
 * Physical, interactable object contained within a Dynamic Entity.
 * Created dynamically during gameplay based on Item definition.
 * Items have a physical area.

## Fittable Items
 * Some Items are marked as Fittable.
 * Fittable Items can be installed in a slot on a Dynamic Entity to modify its stats and/or behavior.
 * Fittable Items have a set of types of Dynamic Entity onto which they can be installed.
   * Example: Items which only fit on small ships, Items which only fit on large towers, etc.
 * Fittable Items have a type which determines into which slots they can be installed.
   * Types are modules and subsystems.

## Materials
 * Some Items are marked as Material.
 * Materials are required for manufacturing and construction.

### Resources
 * Resources are base Materials.
 * Resources are harvested from Static Entities.

### Components
 * Components are advanced Materials.
 * Components are manufactured from Resources.


# Navigation


# Industry


# Combat


# Economics


# Social