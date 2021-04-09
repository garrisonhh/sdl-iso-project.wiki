## first priorities
- smart entities
	- a\*
		- I think I should really consider some specialized data structures for this after writing a prototype and the issues I encountered
			- binary-tree sets and priority sets specifically look promising
		- node graphs pre-computed and updated on block_set()
			- specifically looking to avoid worst-case a\* searches which iterate over an entire graph before not finding a path
			- this would also be a perfect use case for a binary-tree set
		- a\* is a hefty algorithm computationally and pathfinding is super important in an NPC-focused game
			- if the optimizations aren't enough (I think they will be?) threading is probably the way to go, it just opens up a whole new can of beans
	- explore ai stuff
- UI?
- first drafts of systems
	- agriculture
	- tools

## second priorities
- gui + interactivity
	- kind of bundled into one. a goal for this project is avoiding overwhelming, confusing UI in other sandbox games like dwarf fortress, factorio, even minecraft's ui can be confusing at times
		- this means minimalism, but not hiding information. a factor in game design decisions should be avoiding the need for a new menu or UI element in the first place
	- a big part of the game I'm envisioning is AI which can interact with the world in the same way the player can, and vice versa
		- this means believable, well-defined, predictable, interesting systems
		- this also means actions need to take place visually, within the world, rather than inside a GUI
- fluid systems