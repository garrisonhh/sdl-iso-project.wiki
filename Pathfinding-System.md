*For external usage, only a `path_network_t` instance is needed, which is created through `path_generate_world_network()` and can then be utilized with `path_find()`.*

pathing header for reference:
```c
// path network types
struct path_node_t {
	v3i pos;
	// map of {connected pos : path_connect_t *}
	hashmap_t *connects;
};
typedef struct path_node_t path_node_t;

struct path_connect_t {
	double weight;
	struct path_node_t *node;
};
typedef struct path_connect_t path_connect_t;

struct path_network_t {
	// nodes is {v3i : path_node_t *}
	// ids is {v3i : group id}
	hashmap_t *nodes, *ids;
	int groups;
};
typedef struct path_network_t path_network_t;

// astar types
enum path_astar_set_e {
	PATH_ASTAR_OPEN,
	PATH_ASTAR_CLOSED
};
typedef enum path_astar_set_e path_astar_set_e;

struct path_asnode_t {
	double g, h, f;
	v3i pos, prev;
	path_astar_set_e set;
};
typedef struct path_asnode_t path_asnode_t;

bool path_block_pathable(world_t *, v3i);
path_network_t *path_generate_world_network(world_t *);
list_t *path_find(path_network_t *, v3i start_pos, v3i goal_pos);
```

# Path Network

The purpose of the path network is to completely prevent the A\* worst case where attempting to find an impossible path results in fully traversing all nodes connected to the start node. This makes the A\* algorithm a lot more consistent speed-wise for the small cost of an (estimated) ~12-20% extra memory overhead as compared to only storing the pathable node graph.

This is achieved by managing two hashmaps: both mapping a v3i key relating to a pathable location within a world, one to a path node which tracks connected nodes and their traversal weights and the other to a unique group id. Path nodes which are connected are considered to belong to the same 'group', and so their ids will be the same. To check whether a node has been determined to be pathable, you can call `hash_get()` with either hashmap and check for a `NULL` return value.
