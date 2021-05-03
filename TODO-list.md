## first priorities
- first drafts of systems
  - natural world
  - agriculture
  - tools
- procedural generation
  - as concrete as possible
    - no "biome" construct, instead use parameters about world
      - temperature
      - water
        - requires fluid sim stuff
        - ground moisture for plants
    - natural features
      - multi-block objects
        - though it is a voxel system, not everything should be a voxel - think large rocks, trees that fall down when cut, etc
- smart entities
  - hierarchical state machines are probably the way to go for AI

## second priorities
- gui + interactivity
  - kind of bundled into one. a goal for this project is avoiding overwhelming, confusing UI in other sandbox games like dwarf fortress, factorio, even minecraft's ui can be confusing at times
    - this means minimalism, but not hiding information
    - a factor in game design decisions should be avoiding the need for a new menu or UI element in the first place
  - a big part of the game I'm envisioning is AI which can interact with the world in the same way the player can, and vice versa
    - this means believable, well-defined, predictable, interesting systems
    - this also means actions need to take place visually, within the world, rather than inside a GUI
  - this is a second priority because I want to create a convincing world before all else. 
- ramps redo
  - IDEA: use 2 parameters, 6-way direction (one of -x, +x, ... +z) and 4 corners values in range [0.0, 1.0]. then you can check bbox collide and LERP entity position to determine collision!
  - art for this is problematic, solve art issue before implementing