    +---------------------
    | Stack
    +---------------------
    | Runtime support
    +---------------------
    | Data of module 0
    +---------------------
    | Data of module 1
    +---------------------
    | Data of module n
    +---------------------
    | Heap
    +---------------------

Stack:
* Optional
* 4KB aligned
* On the top of linear memory
* Catpure overflow.
* Size must be determined in link time.

Runtime support:
* Magic number
* Information of segments
* Init array
* arguments and environment
* ......