---
title: Introduction to Stack
tags:
  - Stack
  - Data Structure
---

# Introduction to Stack

## What is a stack?

A stack is a linear data structure that follows **LIFO** (Last In, First Out): the last element added is the first one removed.

Think of a pile of plates — you can only add to or take from the top. Whatever you placed there most recently is what you'll interact with next.

## Core operations

| Operation    | Description                                | Time   |
|--------------|--------------------------------------------|--------|
| `push(val)`  | Add `val` to the top                       | $O(1)$ |
| `pop()`      | Remove and return the top element          | $O(1)$ |
| `peek()`     | Return the top element without removing it | $O(1)$ |
| `is_empty()` | True if the stack has no elements          | $O(1)$ |
| `size()`     | Number of elements currently in the stack  | $O(1)$ |

Every operation is $O(1)$ because all interaction is at one end — no shifting, no scanning.

## In Python

Python's `list` is a stack out of the box. `append()` and `pop()` operate on the tail in $O(1)$:

```python
stack = []

stack.append(1)  # push 1
stack.append(2)  # push 2
stack.append(3)  # push 3

stack[-1]        # peek  → 3
stack.pop()      # pop   → 3
stack.pop()      # pop   → 2
```

`collections.deque` is the preferred choice when you need thread safety or want explicit stack semantics:

```python
from collections import deque

stack = deque()
stack.append(1)   # push
stack.pop()       # pop
stack[-1]         # peek
```

Avoid Python's `queue.LifoQueue` — it's designed for thread synchronization, not algorithmic problems.

## Implementations

### Array-based (dynamic list)

Store elements in a list and treat the last index as the top. In Python this is just `list` — `append` and `pop` are both amortized $O(1)$.

```python
class Stack:
    def __init__(self):
        self._data = []

    def push(self, val):
        self._data.append(val)

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._data.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("peek at empty stack")
        return self._data[-1]

    def is_empty(self):
        return len(self._data) == 0

    def size(self):
        return len(self._data)
```

### Linked list-based

The head of the list is the top of the stack. Push prepends a new node; pop removes the head. Truly $O(1)$ with no resizing, but each element carries pointer overhead.

```python
class _Node:
    def __init__(self, val, next=None):
        self.val = val
        self.next = next

class Stack:
    def __init__(self):
        self._head = None
        self._size = 0

    def push(self, val):
        self._head = _Node(val, self._head)
        self._size += 1

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        val = self._head.val
        self._head = self._head.next
        self._size -= 1
        return val

    def peek(self):
        if self.is_empty():
            raise IndexError("peek at empty stack")
        return self._head.val

    def is_empty(self):
        return self._head is None

    def size(self):
        return self._size
```
