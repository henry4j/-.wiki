[meta](https://leetcode.com/problem-list/7p59281/), [msft](https://leetcode.com/problem-list/55vr69d7/)

* test_primality: all(n % d for d in range(3, int(n**0.5)+1, 2))
* color_vertex: minimal # of meeting time slots.
* search_btree(tree, query, fill_value=BTree(-1))  # uses preorder(tree)
* search_kd: heappush(heap, (-sq_distance(tree.point, query), tree.data))

---

* dijkstra for cheapest k-stop flights
* riterate: yield from tree.right; yield tree; yield from tree.left.
* deserialize binary tree from bfs data
* seekable
* peekable
* permutate_next
* alien dictionary, topological_sort: yield EXIT, v0 makes a stack of dependencies.
* find_cycles: **directed:** w not in exited, **undirected:** w != parent
* evaluate "11\*2+3+(1+2\*3)"
* match1, fnmatch, rematch for wildcard, regular expressions
* reverse nodes in size-n batches
* smallest_superset_window; slice_shortest_superset_subarray
* insert_interval(L, new_intvl)
* LRU cache: `def pop(self, node) -> DNode` (was head, was tail), `def append(self, node)` (was empty).
* flood-fill: for rd, rc in directions: stack.append((r +rd, c +cd))
* vertical- and zigzag-order traversals using a deque.

```python
def dijkstra_n(G, source, sink, n=1):  # dijkstra in max n-stop flights.
  seen = set()
  costs = {(source, -1): 0}
  heap = [(0, source, -1)]  # at the source with cost(0) at stop count(-1).
  while heap:
    cost0, v0, n_stops = heappop(heap)
    if (v0, n_stops) not in seen:
      seen.add((v0, n_stops))
      if v0 == sink:
        return cost0
      if (n_stops := n_stops+1) <= n:
        for v, c in G[v0].items():
          cost = cost0 + c
          if cost < costs.get((v, n_stops), INF):
            costs[(v, n_stops)] = cost
            heappush(heap, (cost, v, n_stops))
  return -1

def to_graph(flights):
  G = defaultdict(dict)
  for v0, v, cost in flights:
    G[v0][v] = cost
  return G
```

```python
def iterate(tree):
  if tree:
    yield from iterate(tree.left)
    yield tree
    yield from iterate(tree.right)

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
def bfs(tree_in, fill_tree=BTree(-1)):
  def proc():
    q = deque([(0, tree_in)])
    while q:
      d, tree = q.popleft()
      if tree:
        yield (d, tree)
        q.extend([(d+1, tree.left), (d+1, tree.right)])
      elif fill_tree:
        yield (d, fill_tree)
  it2 = tee(proc())
  max_d = max(d for d, t in it2[1]) if fill_tree else -1
  yield from (t for d, t in it2[0] if d != max_d)
```

```python
def btree_from_bfs_data(iterable, fill_data=-1):
  q = deque([tree_out := BTree(next(it := iter(iterable), fill_data))])
  for i, d in enumerate(it, 1):
    if (tree := BTree(d) if d != fill_data else None):
      q.append(tree)
    if i%2:
      q[0].left = tree
    else:
      q[0].right = tree
      q.popleft()
  return tree_out
```

```python
def preorder(tree, fill_tree=None):
  if tree:
    yield tree
    yield from preorder(tree.left, fill_tree)
    yield from preorder(tree.right, fill_tree)
  elif fill_tree:
    yield fill_tree
```

```python
def clone_bfs(tree):  # make a copy of a binary tree with _x.
  if tree:
    queue = deque([(tree, tree_out := BTree(tree.data))])
    x = {}
    while queue:
      tree, copy = queue.popleft()
      if tree.left:
        copy.left = BTree(tree.left.data)
        queue.append((tree.left, copy.left))
      if tree.right:
        copy.right = BTree(tree.right.data)
        queue.append((tree.right, copy.right))
      if tree in x:
        x.pop(tree)._x = tree
      if getattr(tree, "_x", None):
        x[tree._x] = copy
    return tree_out
```

```python
class BTree:  # Design and implement a seekable binary search tree.
  def __init__(self, data=None, left=None, right=None, key=None):
    self.data, self.left, self.right = data, left, right
    self.key = data if key is None else key
    self._size = 1 + sum(c._size for c in (left, right) if c)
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
    peeked = next(it := self.bisect(key))
    if key == peeked.key:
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
    self.it, self.peeked = iter(iterable), peeked
  def __iter__(self): return self
  def __next__(self):
    if self.peeked is None:
      return next(self.it)
    peeked, self.peeked = self.peeked, None
    return peeked
  def peek(self, default=None):
    if self.peeked is None:
      try:
        self.peeked = next(self.it)
      except StopIteration:
        return default
    return self.peeked

  @classmethod
  def flatten(cls, iterable):
    def iterate():
      stack = [iter(iterable)]
      while stack:
        it = stack.pop()
        while (e := next(it, None)) is not None:
          if isinstance(e, (list, tuple)):
            stack.append(it)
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
def dfs(G, v0, entered, exited):  # LC 269 Alien Dictionary.
  if v0 not in entered:
    entered.add(v0)
    for v in G.get(v0, {}):
      yield from dfs(G, v, entered, exited)
    exited.add(v0)
    yield EXIT, v0
  elif v0 not in exited:
    raise RuntimeError("Found a cycle at {v0=}")

def topo_sort(G):
  entered, exited = set(), set()
  for v0 in G:
    if v0 not in entered:
      yield from (w for op, w in dfs(G, v0, entered, exited) if op == EXIT)

def alien(vocabs):
  try:
    return "".join(topological_sort(to_graph(vocabs)))
  except RuntimeError:
    ...

def to_graph(vocabs):
  w_edges = ((w, v)  # word w has a higher rank than word v
             for (i, v), (j, w) in product(enumerate(vocabs), repeat=2)
             if i < j)
  c_edges = ((b, a)  # alphabet b has a higher rank than alphabet a.
             for w, v in w_edges
             for i, (b, a) in enumerate(zip(w, v))
             if w[:i] == v[:i] and b != a)
  return reduce(lambda G, ba: G[ba[0]].add(ba[1]) or G, c_edges, defaultdict(set))

ENTER, CROSS, EXIT = range(1, 4)
assert "wertf" == alien(["wrt", "wrf", "er", "ett", "rftt"])
assert alien(["w", "x", "w"]) is None
```

```python
def find_cycles(G, directed=False):  # G: graph either directed, or undirected.
  def dfs(v, entered, exited, directed, parent):
    if v not in entered:
      entered.add(v)
      for w in G[v]:
        if w not in entered:
          yield from dfs(w, entered, exited, directed, v)
        elif directed and w not in exited:  # a back edge, unless w is exited.
          yield (v, w)
        elif not directed and parent != w:  # a back edge, unless w is a parent.
          yield (v, w)
      exited.add(v)

  entered, exited = set(), set()
  yield from (cycle  #
              for v in G  #
              for cycle in dfs(v, entered, exited, directed, parent=None))
```

```python
op_prec = {"*": 1, "/": 1, "+": 2, "-": 2, "(": 3}  # precedence

def produce_postfix(infix):  # produces a postfix, rpn, reverse polish notation.
  q, op_stack, digits = [], [], []
  for e in infix:
    if not e.isdigit() and digits:
      yield "".join(digits)
      digits.clear()
    if e.isdigit():
      digits.append(e)
    elif e == "(":
      op_stack.append(e)
    elif e == ")":
      while op_stack and op_stack[-1] != "(":
        yield op_stack.pop()
      op_stack.pop()  # Remove "("
    elif e in op_prec:
      while op_stack and op_prec.get(op_stack[-1], float('-inf')) <= op_prec[e]:
        yield op_stack.pop()
      op_stack.append(e)

  if digits:
    yield "".join(digits)
  yield from reversed(op_stack)

def evaluate_postfix(q):  # consumes a rpn Q: reverse polish notation.
  op_stack = []
  for e in q:
    if e in op_prec:
      lhs, rhs = op_stack.pop(), op_stack.pop()
      e = eval(f"{lhs}{e}{rhs}")
    op_stack.append(e)
  return op_stack.pop()
```

```python
def fnmatch(p, t):  # LC 44: Match a wildcard pattern with "?", and "*".
  if not p:  # base cases
    return not t
  match1 = bool(t) and p[0] in {t[0], "?"}
  if p[0] == "*":  # recursive cases
    return fnmatch(p[1:], t) or t and fnmatch(p, t[1:]),
  return match1 and fnmatch(p[1:], t[1:])

def rematch(p, t):
  if not p:
    return not t
  match1 = bool(t) and p[0] in {t[0], "."}
  if len(p)>1 and p[1] == "+":
    return match1 and rematch(p[0] + "*" + p[2:], t)
  if len(p)>1 and p[1] in {"*", "?"}:
    p_after_match = p if p[1] == "*" else p[2:]
    return rematch(p[2:], t) or \
           (match1 and rematch(p_after_match, t[1:]))
  return match1 and rematch(p[1:], t[1:])
```

```python
def quickfind_median(lhs, rhs):
  if (n := len(lhs) + len(rhs)) % 2:
    return quickfind_n(lhs, rhs, n//2+1)
  else:
    le = quickfind_n(lhs, rhs, n//2)  # less than or equal to the median.
    ge = quickfind_n(lhs, rhs, n//2+1)  # greater than or equal to the median.
    return (le+ge) / 2

def quickfind_n(lhs, rhs, n):  # find the n-th smallest given sorted sequences.
  if len(lhs) > len(rhs):
    return quickfind_n(rhs, lhs, n)
  if not lhs:
    return rhs[n-1]
  if n==1:
    return min(lhs[0], rhs[0])
  l_slice = min(len(lhs), n//2)
  r_slice = n - l_slice
  if lhs[l_slice-1] <= rhs[r_slice-1]:
    return quickfind_n(lhs[l_slice:], rhs, r_slice)
  else:
    return quickfind_n(lhs, rhs[r_slice:], l_slice)

assert 3.5 == quickfind_median([1, 2, 3], [4, 5, 6])
assert 4.5 == quickfind_median([1, 2, 3], [4, 5, 6, 7, 8])
assert 2.0 == quickfind_median([1, 2], [2, 2])
```

```python
def reverse_in_n_batch(node, n=2):  # LC 25: Reverse nodes in size-n batches.
  head = tail = None
  while node:
    tail_save, prev, count = node, None, n
    while node and count>0:
      node.next, prev, node, count = prev, node, node.next, count-1
    if tail:
      tail.next = prev
    else:
      head = prev
    tail = tail_save
  return head

def reversed(node):
  prev = None
  while node:
    next_save = node.next
    node.next = prev
    prev, node = node, next_save
  return prev
```

```python
def slice_shortest_superset_subarray(L, subset):  # *smallest superset window*
  def proc():
    demand = Counter(subset)
    supply = Counter({k: 0 for k in demand})
    start = 0
    for stop, i in enumerate(L, 1):  # i: in, o: out of a window.
      if i in supply:
        supply[i] += i in supply
        if supply >= demand:  # supplied enough?
          while supply.get(o := L[start], 1) > demand[o]:  # over-supplied.
            supply[o] -= o in supply
            start += 1
          yield slice(start, stop)

  return L[min(proc(), key=lambda e: e.stop - e.start)]
```

```python
class Deck:
  def __init__(self, n):
    self.n_cards = n
    self.swapped = {}
  def cards(self):
    while self.n_cards>0:
      r = random.randrange(self.n_cards)
      yield self.swapped.get(r, r)
      self.swapped[r] = self.swapped.pop(self.n_cards-1, self.n_cards-1)
      self.n_cards -= 1

cards = sorted(Deck(9).cards())
```

```python
class LRUCache:
  def __init__(self, capacity=1):
    self.capacity = capacity
    self.dmap = {}
    self.head = self.tail = None
  def __setitem__(self, k, v):
    if k in self.dmap:
      self.pop(self.dmap[k])
    self.append(DNode((k, v)))
    self.dmap[k] = self.tail
    while len(self.dmap) > self.capacity:
      del self.dmap[self.pop(self.head).data[0]]
  def __getitem__(self, k):
    if k in self.dmap:
      self.append(self.pop(self.dmap[k]))
      return self.tail.data[1]
  def append(self, node):  # wires up 4 links.
    node.next, node.prev = None, self.tail
    if self.tail:
      self.tail.next, self.tail = node, node
    else:  # was empty.
      self.head = self.tail = node
  def pop(self, node) -> DNode:  # wires up 2, 3, or 4 links
    if node.prev:
      node.prev.next = node.next
    else:  # was head.
      self.head = self.head.next
      self.head.prev = None
    if node.next:
      node.next.prev = node.prev
    else:  # was tail.
      self.tail = self.tail.prev
      self.tail.next = None
    return node

class DNode:
  def __init__(self, data, prev=None, next_=None):
    self.data, self.prev, self.next = data, prev, next_
  def __iter__(self):
    node = self
    while node:
      yield node
      node = node.next
  def __reversed__(self):
    node = self
    while node:
      yield node
      node = node.prev
```

```python
Intvl = namedtuple("Intvl", "l_end, r_end")
Intvl.__abs__ = lambda self: abs(self.r_end+1 - self.l_end)

def insert_interval(seq, new_intvl):
  start = bisect.bisect_left(seq, new_intvl.l_end, key=lambda i: i.r_end)
  stop = bisect.bisect_right(seq, new_intvl.r_end, key=lambda i: i.l_end)
  if stop > start:
    l_end = min(new_intvl.l_end, seq[start].l_end)
    r_end = max(new_intvl.r_end, seq[stop-1].r_end)
    new_intvl = Intvl(l_end, r_end)
  seq[start:stop] = [new_intvl]
  return seq

def unify_intervals(seq):  # consolidate, merge intervals in L.
  it = iter(sorted(map(Intvl._make, seq)))  # iter in lexicographical order!
  unified = list(islice(it, 1))  # list(islice(it, 1)) vs. next(it, None)!
  for intvl in it:
    if intvl.l_end <= (u_r_end := unified[-1].r_end):
      unified[-1] = Intvl(unified[-1].l_end, max(u_r_end, intvl.r_end))
    else:
      unified.append(intvl)
  return unified
```

```python
def overlap(intvl, query):  # returns an overlapping interval [left-, right-end].
  ol_intvl = max(intvl[0], query[0]), min(intvl[1], query[1])
  return ol_intvl if ol_intvl[0] <= ol_intvl[1] else None

class ITree:  # an itree has _max, besides an interval, and data.
  def __init__(self, intvl, left=None, right=None, data=None):
    self._max = max(chain([intvl[1]], (c._max for c in (left, right) if c)))
    self.intvl, self.left, self.right, self.data = intvl, left, right, data

  def __getitem__(self, intvl):
    if overlap(self.intvl, intvl):
      yield self
    if self.left and intvl[0] <= self.left._max:
      yield from self.left[intvl]
    if self.right and intvl[1] >= self.right.intvl[0]:
      yield from self.right[intvl]
```

```python
def flood_fill(G, r, c, new):  # G: graph.
  m, n, old = len(G), len(G[0]), G[r][c]  # m rows x n columns.
  stack = [(r, c)]
  while stack:
    r, c = stack.pop()
    if 0 <= r < m and 0 <= c < n and G[r][c] == old:
      G[r][c] = new
      for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
        stack.append((r + dr, c + dc))
  return G
```

```python
def vertical_iterate_bfs(tree):  # LC 987: Vertical order traversal.
  v = defaultdict(list)  # trees by column c.
  q = deque([(0, tree)])  # at column 0.
  while q:
    c, tree = q.popleft()  # at column c.
    if tree:
      v[c].append(tree)
      q.append((c-1, tree.left))
      q.append((c+1, tree.right))
  yield from (tree for c, seq in sorted(v.items()) for tree in seq)
```

```python
def color_vertex(g):  # yield a tuple (chromatic index, color sequence).
  def backtrack(color_seq):
    if len(color_seq) == len(g):
      yield tuple(color_seq)
    else:
      for color in expand_out(color_seq):  # color c may be an old color, or a new one.
        color_seq.append(color)
        yield from backtrack(color_seq)
        color_seq.pop()
  def within_bounds_n_limits(color_seq, c):  # is color c within constraints?
    v = len(color_seq)
    return all([not g[v0][v] or c0 != c for v0, c0 in enumerate(color_seq)])
  def expand_out(color_seq):  #
    assert len(color_seq) < len(g)
    yield from chain(
        (c for c in set(color_seq) if within_bounds_n_limits(color_seq, c)),
        [chromatic(color_seq)])

  chromatic = lambda color_seq: max(color_seq)+1
  yield from ((chromatic(e), e) for e in backtrack([0]))
```

```python
def within_bounds_n_limits(queen_seq, r, c):  # peaceful at row r, column c?
  return all([
      c0 != c and r - r0 != abs(c - c0)  # r > r0; it processes rows [0, n).
      for r0, c0 in enumerate(queen_seq)
  ])

def queens_in_peace(n, queen_seq):  # n: number of queens to place in queen_seq.
  r = len(queen_seq)
  if r == n:
    yield tuple(queen_seq)
  else:
    for c in range(n):
      if within_bounds_n_limits(queen_seq, r, c):
        queen_seq.append(c)
        yield from queens_in_peace(n, queen_seq)
        queen_seq.pop()
```

```python
def preorder(tree, fill_tree=None):
  if tree:
    yield tree
    yield from preorder(tree.left, fill_tree)
    yield from preorder(tree.right, fill_tree)
  elif fill_tree:
    yield fill_tree

def btree_from_preorder_data(iterable, fill_data=None):  # fill_data, e.g., -1
  def build():
    if (data := next(it, fill_data)) != fill_data:
      return BTree(data, build(), build())

  it = iter(iterable)
  return build()
```

```python
class Tree:
  def __init__(self, data, *children):
    self.data, self.children = data, children

def preorder(tree, fill_tree=Tree("#")):  # e.g., fill_tree: Tree("#").
  if tree:
    yield tree  # from itertools import chain    
    yield from chain.from_iterable(preorder(c, fill_tree) for c in tree.children)
    if fill_tree:
      yield fill_tree  # completes a sub-tree with a fill-tree.

def tree_from_preorder_data(iterable, fill_data="#"):  # e.g., fill_data: "#".
  def build():
    if (data := next(it, fill_data)) != fill_data:
      return Tree(data, *iter(build, None))

  it = iter(iterable)
  return build()

# tree:   7
#       /   \
#     5       8
#     |     / | \
#     2    9 10 11
t5 = Tree(5, Tree(2))
t8 = Tree(8, Tree(9), Tree(10), Tree(11))
t7 = Tree(7, t5, t8)
pickled = "7,5,2,#,#,8,9,#,10,#,11,#,#,#"
assert pickled == ",".join(str(e.data) for e in preorder(t7))
t7_clone = tree_from_preorder_data(pickled.split(","))
assert pickled == ",".join(str(e.data) for e in preorder(t7_clone))
```