# Environment

## Solar Systems
 * Created based on Solar System definition.
 * Solar Systems contain a number of Celestials.
 * Solar Systems connected by Links.
 * Solar Systems have an internal coordinate system.

## Links
 * Created based on Link definition.
 * Bi-directional connection between two Solar Systems.

## Celestials
 * Physical location within a Solar System.
 * Celestials have a coordinate within the Solar System (x, y, z) - units are 0.01 AU.
   * Example: Sol has coordinate (0, 0, 0), Earth has coordinate (100, 0, 0), Mars has coordinate (0, 152, 0)
 * Celestials have an internal coordinate system.

### Static Celestials
 * Created based on Celestial definition.
 * Discrete astronomical bodies: stars, planets, moons, etc.

### Dynamic Celestials
 * Created dynamically based on rules in Solar System definition.
 * Have an expiry date - will disappear after a certain amount of time.
   * What happens to the contents when a dynamic celestial disappears?
 * Wormholes.
   * Maximum one wormhole per Link in Solar System at any given time.
   * Minimum one wormhole per Solar System at any given time.
   * Bi-directional - a wormhole celestial in one Solar System has a corresponding wormhole celestial in the connected Solar System.
 * Resources sources: asteroid clusters, ice fields, gas clouds, etc.