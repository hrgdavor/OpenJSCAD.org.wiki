I agree with the direction from the perspective, as it is wasteful to generate bunch of connectors in advance and transform them all over the place. It should be something that happens only when needed.

What we really need are connector generators for each built-in geometry, and a pattern for modules that provide custom geometries to follow suit and provide own factories. This way connectors are a wrapper layer on top of the solids, and changes to connectors code-base would not affect geometries. A connector generator is useful, because different geometries have different logical places where connectors could be and how to calculate their position
 - generator is created by providing the identical parameters one would provide for the geometry
 - generator creates the geometry (cuboid, sphere, cylinder, ...etc) but uses the provided parameters to calculate a connector based on some logic that makes sense for that geometry
 - a cube connector generator could provide connectors on different faces and corners
 - a pyramid connector generator would have different expectations
 - a cylinder connector generator would have top or bottom, or at some angle with some distance from bottom/top


After that we need a pattern to combine the connectors
 - connectors should be hierarchical to better represent complex models
  - when combining connectors one is parent and other one is added to it as a child, 
  - child connector direction should be flipped by default
    -  when connecting two identical cones at their bottom one should be flipped to get expected result, so that would be the reasoning behind the flipping 
 - child connector moves related to parent
 - each connector would contain zero or more geometries
 - each child of connector would contain transform relative to connector
 - final transform of the geometry for render would be based on combination of transforms from child to the root

I am sure all this sounds messy and over-the-top, but that is some kind of an idea/direction I was thinking of, and it is only scratching the surface.

I have created utilities for my self many times and usually more complex than I would can initially conceive.
A thing that is very useful for getting a clear picture is to create code samples that reflect how I would like to use the utility. Some kind of pseudo code variant of user-stories.

My preferred shortcut for aligning models that I already use in jscad scripts:
 - T - top
 - B - bottom
 - N,S,E,W
 - I decided against: Left,Right,Top,Bottom,Front,Back because of first letter collision for Bottom and Back

Code using connectors that would be equal to creating a cuboid with size: [10,10,10]
```js
// basically the default xyz origin
let world = new Connector()
let cuboid = cuboidConnector({height:10, startRadius: [5,5], endRadius:[1]})
world.add(cuboid.get('')) //center connector
return world;
```

```

let cone    = cylinderConnector({height:10, startRadius: [5,5], endRadius:[1]})

```












