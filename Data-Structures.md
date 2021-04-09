common conventions
- struct members `size_t max_size, size;` specify the max size and number of actual items stored
- data structures preserve all data by default

## array

```c
struct array_t {
	void **items;
	size_t max_size, size;
}
typedef struct array_t array_t;

array_t *array_create(void);
void array_destroy(array_t *, bool destroy_values);

void array_add(array_t *, void *item);
void array_remove(array_t *, void *item);
void array_qsort(array_t *, int (*compare)(const void *, const void *));
```

- Will realloc its memory when adding too many elements
- If you want an array that tracks its own size, this will also fulfill that role.

## hashmap

```c

typedef unsigned hash_t;
typedef struct hashbucket_t hashbucket_t;

struct hashmap_t {
	hashbucket_t **buckets;
	size_t max_size, size;
	hash_t (*hash_func)(const void *, size_t);
	bool rehashes; // when false, hashmap_set() will never rehash
};
typedef struct hashmap_t hashmap_t;

hashmap_t *hashmap_create(size_t initial_size, bool rehashes, hash_t (*hash_func)(const void *, size_t));
void hashmap_destroy(hashmap_t *, bool destroy_values);

void *hashmap_get(hashmap_t *, void *key, size_t size_key);
hash_t hashmap_set(hashmap_t *, void *key, size_t size_key, void *value);
void hashmap_remove(hashmap_t *, void *key, size_t size_key, bool destroy_value);
```

- size_key refers to the size of the data being pointed to
- keys are hashed using `hash_func`
- beware of passing local addresses or freed pointers as keys, the compiler sometimes doesn't catch this

## heap

```c
struct heap_t {
	void **items;
	size_t max_size, size;
	int (*compare)(const void *, const void *);
};
typedef struct heap_t heap_t;

heap_t *heap_create(int initial_depth, int (*compare)(const void *, const void *));
void heap_destroy(heap_t *, bool destroy_values);

void heap_insert(heap_t *, void *item);
void *heap_pop(heap_t *);
void *heap_peek(heap_t *);
void *heap_replace(heap_t *, void *item);
```

- sorting compare function is applied similarly to qsort, you can use the same functions (strcmp for example)
- be sure to free popped values that you want freed, this is easy to miss