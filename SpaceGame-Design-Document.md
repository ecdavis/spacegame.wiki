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
   * Open question: how to deal with anchorable Entities w.r.t. Dynamic Celestials.
     * It must be possible to anchor at least a Wormhole Stabilization Beacon at a Dynamic Celestial.
     * Anchored Entities must not prevent a Dynamic Celestial from collapsing.
     * Potential solution: divide anchorable flag into two flags: Static Anchorable and Dynamic Anchorable. Only the latter may be anchored at a Dynamic Celestial. An Entity can never be Pilotable and Dynamic Anchorable.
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
 * Some Dynamic Entities are marked as Static Anchorable, Dynamic Anchorable, or Stabilizing Anchorable.
   * Example: beacons, towers.
 * Anchorable Dynamic Entities may be anchored in space by a pilot.
   * Anchored Dynamic Entities are immovable (i.e. cannot jump, warp, or thrust).
   * Anchored Dynamic Entities are permanent until destroyed (i.e. permanent over server reboot)
   * Some Anchorable Dynamic Entities may have an Anchor Timer.
     * The value of the Anchor Timer decrements continuously while the Dynamic Entity is anchored.
     * The value of the Anchor Timer stops decrementing while the Dynamic Entity is unanchored.
     * The value of the Anchor Timer never resets.
     * Once value of the Anchor Timer reaches zero the Dynamic Entity is destroyed.

#### Static Anchorable
 * Dynamic Entities marked as Static Anchorable may only be anchored at Static Celestials.
   * Example: beacons, ships.
 * Static Anchorable Dynamic Entities may also be marked as Pilotable.

#### Dynamic Anchorable
 * Dynamic Entities marked as Dynamic Anchorable may be anchored at both Static Celestials and Dynamic Celestials.
   * Example: temporary beacons, towers.
 * Dynamic Anchorable Dynamic Entities may never be marked as Pilotable.

#### Stabilizing Anchorable
 * Dynamic Entities marked as Stabilizing Anchorable may only be anchored at Dynamic Celestials.
 * Stabilizing Anchorable Dynamic Entities transform the containing Dynamic Celestial into a Static Celestial.
   * Example: Wormhole Beacon.
 * Stabilizing Anchorable Dynamic Entities may never be marked as Pilotable.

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

## Movement

### Thrust
 * Sub-light movement within Celestials.
 * Dynamic Entities have stats which determine their maximum velocity.

### Warp
 * Faster-than-light movement between Celestials within a single Solar System.
 * Dynamic Entities may have a passive warp drive.
   * A passive warp drive is not a fittable Item.
   * A passive warp drive is a flag on a Dynamic Entity which allows it to warp between Celestials.

### Jump
 * Faster-than-light movement between wormhole Celestials in two Solar Systems connected by a Link.
 * Dynamic Entities may have an active jump drive.
   * An active jump drive is a fittable Item.
   * An active jump drive may be used in a wormhole Celestial to jump the Dynamic Entity to the connected wormhole Celestial.
 * Dynamic Entities may utilize a jump gate.
   * A jump gate is an anchorable Dynamic Entity.
   * When anchored in a wormhole Celestial, a jump gate enables all nearby Dynamic Entities to jump to the connected wormhole Celestial - even if they do not have an active jump drive.

## Scanning

### Local

### Warp
 * Dynamic Entities have a passive warp scanner.
   * A passive warp scanner may be used to list all known warp paths from the current Celestial to other Celestials in the system.
 * Dynamic Entities may have an active warp scanner.
   * An active warp scanner is a fittable Item.
   * An active warp scanner may be used to calculate a warp path from the current Celestial to all other Celestials in the system.
   * Once calculated, the warp path is added to the Dynamic Entity's passive warp scanner.
   * The warp path is removed from the Dynamic Entity's passive warp scanner once the Dynamic Entity leaves the Solar System.
 * A warp beacon is a Static Anchorable which may be anchored at any Static Celestial in a Solar System.
   * A warp beacon provides all Dynamic Entities in the Solar System with a known warp path from their current Celestial to the Static Celestial containing the warp beacon.
 * A temporary warp beacon is a Dynamic Anchorable which may be anchored at any Celestial in a Solar System.
   * A temporary warp beacon has an Anchor Timer.
   * A temporary warp beacon provides all Dynamic Entities in the Solar System with a known warp path from their current Celestial to the Celestial containing the temporary warp beacon.

### Jump
 * Dynamic Entities have a passive jump scanner.
   * A passive jump scanner may be used to list the known jump path (if any) from the current Celestial to the destination Celestial in the Linked Solar System.
 * Dynamic Entities may have an active jump scanner.
   * An active jump scanner is a fittable Item.
   * An active jump scanner may be used to calculate the jump path from the current Celestial to the destination Celestial in the Linked Solar System.
   * Once calculated, the jump path is added to the Dynamic Entity's passive jump scanner.
   * The jump path is removed from the Dynamic Entity's passive jump scanner once the Dynamic Entity leaves the Solar System.
 * A wormhole beacon is a Stabilizing Anchorable which may be anchored at any Dynamic Celestial with the Wormhole flag.
   * A wormhole beacon provides all Dynamic Entities in the Celestial with the known jump path from the Celestial to the destination Celestial in the Linked Solar System.
   * Since it is a Stabilizing Anchorable, the wormhole beacon also turns the container Dynamic Celestial into a Static Celestial.


# Industry


# Combat


# Economics


# Social