* riterate
* seekable
* peekable
* rpn
* permutate_next
* topological_sort

```python
def riterate(tree):
  stack = []
  while tree or stack:
    if tree:
      stack.append(tree)
      tree = tree.right
    else:
      yield (tree := stack.pop())
      tree = tree.left
```

```python
class BTree:  # Design and implement a seekable binary search tree.
  def __init__(self, data=None, left=None, right=None, key=None):
    self.data, self.left, self.right = data, left, right
    self.key = data if key is None else key
    self._size = sum(bool(c) and c._size for c in (self.left, self.right))+1
  #
  def bisect(self, key):
    if key < self.key and self.left:
      yield from self.left.bisect(key)
    elif key > self.key and self.right:
      yield from self.right.bisect(key)
    yield self
  #
  def __getitem__(self, key):
    if key == (tree := next(self.bisect(key))).key:
      return tree
  #
  def __setitem__(self, key, data):
    if key == (peeked := next(it := self.bisect(key))).key:
      peeked.data = data
    else:
      if key < peeked.key:
        peeked.left = BTree(data, key=key)
      else:
        peeked.right = BTree(data, key=key)
      for tree in chain([peeked], it):  # Recalculate _size in a bottom-up fashion.
        tree._size = 1 + sum(c._size for c in (tree.left, tree.right) if c)
  #
  def seek(self, index: int):
    L_size = self.left and self.left._size or 0
    if index < L_size:
      return self.left.seek(index) if self.left else None
    elif index > L_size:
      return self.right.seek(index -L_size -1) if self.right else None  # yapf:disable
    else:
      return self
```

```python
class peekable:  # just like more_itertools.peekable
  def __init__(self, iterable, peeked=None):
    self.iterator, self.peeked = iter(iterable), peeked
  def __next__(self):
    if self.peeked is None:
      return next(self.iterator)
    peeked, self.peeked = self.peeked, None
    return peeked
  def peek(self, default=None):
    if self.peeked is None:
      try:
        self.peeked = next(self.iterator)
      except StopIteration:
        return default
    return self.peeked
  # def __iter__(self): return self

  @classmethod
  def flatten(cls, iterable):
    def iterate():
      s = [iter(iterable)]
      while s:
        it = s.pop()
        while (e := next(it, None)) is not None:
          if isinstance(e, (list, tuple)):
            s.append(it)
            it = iter(e)
          else:
            yield e

    return cls(iterate())
```

```python
# 2, 4, 3, 1 -> 3, 1, 2, 4
# i           : i where seq[i] smaller than seq[i+i]
#       j     : j where seq[j] larger  than seq[i]
# 3     2
# 3  1  2  4
def permutate_next(seq):  # returns the next lexicographical permutation, or None.
  n = len(seq)
  if (i := next((i for i in range(n-2, -1, -1) if seq[i] < seq[i+1]), -1)) > -1:
    j = next(j for j in range(n-1, i, -1) if seq[j] > seq[i])
    seq[i], seq[j] = seq[j], seq[i]
    seq[i+1:] = seq[i+1:][::-1]  # reverses the descending sequence.
    return seq
```

```python
def dfs(graph, v0, entered, exited):  # v0: initial_edge, also called start_edge.
  if v0 not in entered:
    entered.add(v0)
    for v in graph.get(v0, {}):
      yield from dfs(graph, v, entered, exited)
    yield EXIT, v0
    exited.add(v0)
  elif v0 not in exited:
    raise RuntimeError(f"Found a cycle at {v0}")

def topological_sort(graph):
  entered, exited = set(), set()
  for v0 in graph:
    yield from (w for op, w in dfs(graph, v0, entered, exited) if op == EXIT)

def alien(dictionary):
  try:
    return "".join(topological_sort(to_graph(dictionary)))
  except RuntimeError:
    return ""

def to_graph(dictionary):  # v -> u, as the topo. sort (stack) has v at the top.
  edges = ((v, u) for a, b in pairwise(dictionary) for u, v in zip(a, b) if u != v)
  return reduce(lambda G, kv: G[kv[0]].add(kv[1]) or G, edges, defaultdict(set))

ENTER, CROSS, EXIT = range(1, 4)
assert "wertf" == alien(["wrt", "wrf", "er", "ett", "rftt"])
assert "" == alien(["w", "x", "w"])
```