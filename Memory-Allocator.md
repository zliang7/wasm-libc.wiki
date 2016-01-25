### Level 1 allocator (page allocator)
* [Buddy allocator](https://en.wikipedia.org/wiki/Buddy_memory_allocation)
* Alternative: Bitmap allocator (page size = 64KB, map size = 2KB/GB)

### Level 2 allocator
* [Slab allocator](https://en.wikipedia.org/wiki/Slab_allocation)

### API
* Primitive:
 * void* malloc(size_t size);
 * void free(void *ptr);
* Wrapper:
 * void* calloc(size_t count, size_t size);
 * void* realloc(void *ptr, size_t size);
* Unsupported:
 * void *valloc(size_t size);
