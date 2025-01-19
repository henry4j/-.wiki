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