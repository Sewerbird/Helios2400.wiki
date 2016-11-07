Components, taken together, give substance and behaviour to GameObjects. They are the primary means by which a GameObject's geometry, appearance, position, sound, gamestate, and motion are determined. This is a list of Components that can be attached to a GameObject

## Renderable

A **Renderable** is a component that associates a visual asset with a GameObject, most typically in the form of a sprite. Renderables are also associated with a Polygon that defines the geometry of the renderable on-screen.

## Interfaceables

An **Interfaceable** is a component that gives a GameObject a region that can be touched/clicked by the user interface. Interfaceables are deployed alongside Transforms to define the clickable domain on the screen.

## Transform

A **Transform** is essential to placing a GameObject in a SceneGraph, and is used to position a GameObject relative to its parent GameObject.

## Placeable/Addressable

Whereas a Transform places a GameObject relative to screenspace, a **Placeable** or **Addressable** component define a GameObjects address in the world. An Addressable means the GameObject can serve as a location for Placeables to exist. When it comes to displaying GameObjects that exist in the GameState, Placeables usually inherit the Transform of their Addressable