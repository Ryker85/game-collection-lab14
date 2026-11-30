# Call traces

## contains(values, target): is `target` in the list?

### contains(&[7, 12, 3], 3)  (found at the end)

Newest call on top.

```
+------------------------------------------------+
| contains([3], 3)                               |
| list is not empty; first item 3 == target      |
| RETURNS true                                   |
+------------------------------------------------+
| contains([12, 3], 3)                           |
| first item 12 != 3; ask about the rest [3]     |
| (waiting)  ->  RETURNS true                    |
+------------------------------------------------+
| contains([7, 12, 3], 3)                        |
| first item 7 != 3; ask about the rest [12, 3]  |
| (waiting)  ->  RETURNS true                    |
+------------------------------------------------+
```

3 calls. The answer `true` flows back down: call 3 -> call 2 -> call 1.

### contains(&[7, 12, 3], 5)  (not found)

```
+------------------------------------------------+
| contains([], 5)                                |
| BASE CASE: empty list contains nothing         |
| RETURNS false                                  |
+------------------------------------------------+
| contains([3], 5)                               |
| first item 3 != 5; ask about the rest []       |
| (waiting)  ->  RETURNS false                   |
+------------------------------------------------+
| contains([12, 3], 5)                           |
| first item 12 != 5; ask about the rest [3]     |
| (waiting)  ->  RETURNS false                   |
+------------------------------------------------+
| contains([7, 12, 3], 5)                        |
| first item 7 != 5; ask about the rest [12, 3]  |
| (waiting)  ->  RETURNS false                   |
+------------------------------------------------+
```

4 calls. The answer `false` flows back down: call 4 -> call 3 -> call 2 -> call 1.
