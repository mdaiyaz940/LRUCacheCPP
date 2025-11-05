# LRUCacheCPP (C++11)

Interactive, menu-driven LRU Cache implemented in **C++11** with **O(1)** `get` and `put` using a **doubly linked list** + **unordered_map**.

## Build & Run

```bash
g++ -std=c++11 main.cpp LRUCache.cpp -o LRU
./LRU
```

Default capacity = **3** (good to demonstrate eviction).

## Menu

```
----------- LRU Cache (capacity=3) -----------
1) Insert (put)
2) Get
3) Display current state
4) Clear cache
5) Exit
----------------------------------------------
Enter choice:
```

## Example Session

```
1) Insert (put)
Enter key: 1
Enter value: 10
1) Insert (put)
Enter key: 2
Enter value: 20
1) Insert (put)
Enter key: 3
Enter value: 30
3) Display current state
[MRU] (3:30) (2:20) (1:10) [LRU]
1) Insert (put)
Enter key: 4
Enter value: 40
# (1:10) evicted as LRU
3) Display current state
[MRU] (4:40) (3:30) (2:20) [LRU]
2) Get
Enter key: 2
Value: 20
3) Display current state
[MRU] (2:20) (4:40) (3:30) [LRU]
```

## Complexity

- `get` → **O(1)**
- `put` → **O(1)**
- Space → `O(capacity)`

## Design

- **Doubly Linked List** keeps nodes in recency order (MRU near head, LRU near tail).
- **Hash map** (`unordered_map<int, Node*>`) ensures O(1) access to nodes.
- Dummy **head/tail** nodes simplify insert/remove logic.
- Methods:
  - `get(k)`: if found → move node to front, return value; else `-1`.
  - `put(k,v)`: update if exists or insert new; if over capacity → remove LRU (tail->prev).

## Files

- `LRUCache.h` — class declarations
- `LRUCache.cpp` — method definitions
- `main.cpp` — interactive CLI



