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
class BTree:  # seekable binary search tree.
  def __init__(self, data=None, left=None, right=None, key=None):
    lr = (c if isinstance(c, (BTree, type(None))) else BTree(c) for c in (left, right))
    self.data, self.left, self.right = data, *lr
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
    tree = (it := peekable(self.bisect(key))).peek()
    if key == tree.key:
      tree.data = data
    else:
      if key < tree.key:
        tree.left = BTree(data, key=key)
      else:
        tree.right = BTree(data, key=key)
      for tree in it:  # Recalculate tree._size in a bottom-up fashion.
        tree._size = 1 + sum(c._size for c in (tree.left, tree.right) if c)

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
  def __init__(self, iterable, peek=None):
    self.iterator, self.peeked = iter(iterable), peek
  def __iter__(self):
    return self
  def __next__(self):
    if self.peeked is not None:
      peek_, self.peeked = self.peeked, None
      return peek_
    else:
      return next(self.iterator)
  def peek(self, default=None):
    if self.peeked is None:
      try:
        self.peeked = next(self.iterator)
      except StopIteration:
        return default
    return self.peeked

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