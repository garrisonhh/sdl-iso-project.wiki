There's a lot of "stuff" that needs to be represented in the world, so having automatic content loading is super convenient. The content system loads data from JSON files in the assets folder, and saves them to be used and reused. It also tries to provide helpful messages when something is missing, it isn't perfect but will catch most common mistakes.

JSON objects in the `textures.json` and `blocks.json` lists follow these formats:

# Textures

| Key | Status | Type | Possible Values |
| --- | --- | --- | --- |
| name | required | string | |
| type | required | string | sprite, texture, voxel, connected, sheet |
| path | optional, defaults to name | string | path from assets/ without file ending |
| transparent | required, except for voxels and sprites\* | bool | |

\**voxels and sprites are never transparent.*

# Blocks

| Key | Status | Type | Possible Values |
| --- | --- | --- | --- |
| name | required | string | |
| type | optional | string | stateless, plant; defaults to stateless |
| texture | optional, defaults to name | string | texture name |
| sheet cell | optional | v2i | initial sheet cell for sheet textures |
| collision | optional | string | none, custom, default; defaults to default |
| bbox | required for custom collision | bbox | [v3d position, v3d size] |