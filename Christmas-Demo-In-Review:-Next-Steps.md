Here is my distillation of the feedback we came up with after reviewing the Christmas Demo

## Gameplay

- Clicking on a tile (when selection is empty) should inspect all elements at tile. Clearing selection should undo
- Show unit path durations
- Route paths around hostile units. Prevent co-occupation of non-city tiles & restrict city stacking
- Battles should go 'to the death', or at least > 1 attack
- Provide means for a player to see the current win-condition status
- There should be a Notification Feed, and listing of 'idle' units & cities
- Create sufficient assets & game specification to support a Fun 2-player demo

## Codebase

The codebase has started to be a bit of a bramble, but isn't out of control yet, so now is a good time to trim back the hedge.

### UI

- State-machine logic is terribly needed within and across UI elements, and the UI should be stack-based
- UI design tool would be very helpful. Opensource contribution to the Löve2d community?

### Registry

- Registry lookup is varied in style and 'aggressiveness', and could be streamlined/standardized
- GameInfo lookup by 'gs_type' should be refactored into more elegant accessors/querors
- Structures should be moved into the registry as Views
- Unify signatures on functions & reduce the passing of `registry` and polymorphic collections. Singleton registry?

### GameObjects
- Refactor Loader class into the actual Loader and our debug Random Scenario Generator
- GameInfo would be well-served being a class heirarchy
- Cull things like 'stateful' 'moveable' 'placeable' and rely on the GameInfo where possible

### Testing

- Cull stupid tests
- Make integration tests & manual test specifications

## Marketing

- Rename the game from Helios2400 to something better. Sun gods?
- Make a user-facing website with a 'latest build' download for the different platforms
- Have a writeup for what the rules of the game are, at least in general strokes