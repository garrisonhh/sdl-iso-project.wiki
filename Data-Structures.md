# Data Structures

TODO: consider making all data structures opaque?

common conventions
- struct members `size_t size, entries;` specify the max size and number of actual items stored
- data structures preserve all data by default

## dyn_array_t

TODO:
- change name from dyn_array_t to array, just makes sense.
  - if you're naming things "array" in the first place that is a mistake
- add an initial max_size parameter to create()
- use bool destroy_values instead of separate deep_destroy() function
- add useful parameter names back to header file as below
- resize before elements are added that would go above max_size, not after the last element
- use `size, entries` convention

```c
struct dyn_array_t {
	void **items;
	size_t size, max_size;
};
typedef struct dyn_array_t dyn_array_t;

dyn_array_t *dyn_array_create(void);
void dyn_array_destroy(dyn_array_t *);
void dyn_array_deep_destroy(dyn_array_t *);
void dyn_array_add(dyn_array_t *, void *item);
void dyn_array_remove(dyn_array_t *, void *item);
void dyn_array_qsort(dyn_array_t *, int (*compare)(const void *, const void *));
```

A dynamic array, it reallocs itself when add()-ing too many elements. If you want an array that tracks its own size, this also fulfills that role.

## hash_table

TODO:
- make hash_buckets opaque, and remove get_pair() from the header, it's not necessary
- make header match below
- swap position of size_t and int (*) in struct its not the same as heap and driving me nuts
- add the option to never rehash; will be necessary for special applications like pathfinding
- rename to map or hash_map for shorter/descriptive function names

```c
typedef struct hash_table {
	hash_bucket **buckets;
	hash_t (*hash_func)(const void *, size_t);
	size_t size, entries;
} hash_table;

hash_table *hash_table_create(size_t initial_size, hash_t (*hash_func)(const void *, size_t));
void hash_table_destroy(hash_table *, bool destroy_values);

void *hash_get(hash_table *, void *key, size_t size_key);
hash_t hash_set(hash_table *, void *key, size_t size_key, void *value);
void hash_remove(hash_table *, void *key, size_t size_key, bool destroy_value);
```

- size_key refers to the size of the data being pointed to
- keys are hashed using `hash_func`
- beware of passing local addresses or `free()`-d pointers as keys, the compiler sometimes doesn't catch this

## heap

TODO:
- add default depth for less `malloc()`-ing?

```c
struct heap_t {
	void **items;
	size_t size, entries;
	int (*compare)(const void *, const void *);
};
typedef struct heap_t heap_t;

heap_t *heap_create(int (*compare)(const void *, const void *));
void heap_destroy(heap_t *, bool destroy_values);

void heap_insert(heap_t *, void *item);
void *heap_pop(heap_t *);
void *heap_peek(heap_t *);
void *heap_replace(heap_t *, void *item);
```

- this is a binary heap
- sorting compare function works exactly the same as `qsort()`
- be sure to `free()` popped values that you want freed, this is easy to miss