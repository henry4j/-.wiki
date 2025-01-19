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

```
class BTree:
  def __init__(self, data, left, right, key):
    self.data, self.left, self.right = 
    self.key = ...
    self._size = ...

  def bisect(tree, key):
    ...
    if key < tree.key:
      yield from ...
    if key > tree.key:
      yield from ...
    yield tree

  def __getitem__(tree, key):
    ...

  def __setitem__(tree, key, value):
    ...
  
  def seek(tree, index):
    ...
```