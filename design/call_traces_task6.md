
## all_distinct(values): is every item different from the others?

### all_distinct(&[4, 9, 4])  (repeat at the end)

```
+---------------------------------------------------------+
| contains([4], 4)            (asked by call A1, 2nd call)|
| first item 4 == target -> RETURNS true                  |
+---------------------------------------------------------+
| contains([9, 4], 4)         (asked by call A1)          |
| 9 != 4; ask about [4]  (waiting) -> RETURNS true        |
+---------------------------------------------------------+
| A1: all_distinct([4, 9, 4])                             |
| 3 items, so not the base case                           |
| asks contains([9, 4], 4) -> true  (4 appears in rest)   |
| RETURNS false                                           |
+---------------------------------------------------------+
```

all_distinct makes 1 call (it stops at the first repeat). It makes 2 calls to contains. 3 calls in total. Answer: `false`.

### all_distinct(&[1, 2, 3])  (no repeats)

```
A3: all_distinct([3])
    BASE CASE: one item has no repeats -> RETURNS true
        ^
A2: all_distinct([2, 3])
    asks contains([3], 2): [3] -> [] -> false   (2 contains calls)
    2 not in rest, so ask all_distinct([3])  (waiting) -> RETURNS true
        ^
A1: all_distinct([1, 2, 3])
    asks contains([2, 3], 1): [2,3] -> [3] -> [] -> false   (3 contains calls)
    1 not in rest, so ask all_distinct([2, 3])  (waiting) -> RETURNS true
```

all_distinct makes 3 calls (A1, A2, A3). contains makes 3 + 2 = 5 calls. 8 calls in total. Answer: `true`. The `true` flows back A3 -> A2 -> A1.
