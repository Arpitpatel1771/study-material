# Advanced DSA

> Beyond the basics: specialized structures for high-performance systems.

## Prerequisites
- [DSA Fundamentals](problem-solving/dsa-fundamentals.md) — Big O, Arrays, Hash Maps.

## What Is It?
While standard interviews focus on Hash Maps and Trees, real-world high-performance systems often use specialized data structures to optimize for memory, search speed, or scale.

## Expert Data Structures

### 1. Bloom Filters (Probabilistic)
A space-efficient bit array used to test whether an element is a member of a set.
- **Behavior**: It can return **False Positives** (says "Yes" when it's "No") but never **False Negatives** (if it says "No," it is definitely "No").
- **Use Case**: **Redis/PostgreSQL Cache**: Check the Bloom Filter first. If it says "No," don't even bother hitting the disk.

### 2. Tries (Prefix Trees)
A tree-like structure where each node represents a character of a string.
- **Use Case**: **Autocompletion** and **IP Routing**. Finding all words starting with "app" is O(L) where L is the length of the prefix.

### 3. Skip Lists
A probabilistic alternative to Balanced Trees (like AVL or Red-Black trees). It uses multiple layers of linked lists to provide $O(\log N)$ search, insert, and delete.
- **Use Case**: **Redis Sorted Sets (`ZSET`)** are implemented using Skip Lists.

### 4. Segment Trees / Fenwick Trees
Used for performing range queries (e.g., "What is the sum of elements from index $i$ to $j$?") and updates in $O(\log N)$ time.
- **Use Case**: High-frequency trading or real-time analytics dashboards.

## Big O Refresher (The "Expert" Perspective)
Don't just say $O(N)$. Consider:
- **Cache Locality**: Linked lists are $O(1)$ for insertion but have poor cache locality because nodes are scattered in memory. Arrays are $O(N)$ for insertion but have excellent cache locality (CPU pre-fetching).
- **Amortized Analysis**: Explain why a Python List `append` is $O(1)$ *on average* even though it occasionally triggers a $O(N)$ resize.

## Key Concepts

### Bit Manipulation
Expert developers use bitwise operations (`&`, `|`, `^`, `<<`) for:
- **Flag management** (storing 8 booleans in 1 byte).
- **Permission systems**.
- **Performance**: Bitwise shifts are faster than multiplication/division.

### Graph Algorithms
- **Dijkstra's**: Shortest path (weighted).
- **A* Search**: Shortest path with a heuristic (used in Games/Maps).
- **Topological Sort**: Scheduling tasks with dependencies.

## Interview Angles
- **The Tradeoff of Probabilistic Structures**: Why would you use a Bloom Filter if it's sometimes wrong? (Because it saves massive amounts of expensive disk/memory I/O).
- **Memory Overhead**: How does a `dict` work in Python? Discuss **Open Addressing** vs. **Chaining** for collision resolution.
- **Scaling to Terabytes**: How do you sort a file that is larger than your RAM? Discuss **External Merge Sort**.

## Code Example: Simple Bloom Filter (Conceptual)
```python
import hashlib

class BloomFilter:
    def __init__(self, size=1000):
        self.bit_array = [0] * size
        self.size = size

    def _hashes(self, item):
        # Generate 2 different hash positions for the same item
        h1 = int(hashlib.md5(item.encode()).hexdigest(), 16) % self.size
        h2 = int(hashlib.sha1(item.encode()).hexdigest(), 16) % self.size
        return [h1, h2]

    def add(self, item):
        for h in self._hashes(item):
            self.bit_array[h] = 1

    def __contains__(self, item):
        return all(self.bit_array[h] == 1 for h in self._hashes(item))

bf = BloomFilter()
bf.add("user_123")
print("user_123" in bf) # True
print("user_456" in bf) # False (Likely)
```

## Further Reading
- [Grokking Algorithms (Visual Guide)](https://adit.io/posts/2016-03-30-grokking-algorithms.html)
- [Bloom Filters by Example](https://llimllib.github.io/bloomfilter-tutorial/)
