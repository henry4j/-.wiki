* test_primality: all(n % d for d in range(3, int(n**0.5)+1, 2))
* color_vertex: minimal # of meeting time slots.
* find_cycles: directed: w not in exited, un-directed: w != parent
* topological_sort: yield EXIT, v0 makes a stack of dependencies.
* flood-fill: for rd, rc in directions: stack.append((r +rd, c +cd))
* search_kd: heappush(heap, (-sq_distance(tree.point, query), tree.data))
* 

```
def overlap(intvl, query):  # returns an overlapping interval [left-, right-end].
  ol_intvl = max(intvl[0], query[0]), min(intvl[1], query[1])
  return ol_intvl if ol_intvl[0] <= ol_intvl[1] else None

class ITree:  # an itree has _max, besides an interval, and data.
  def __init__(self, intvl, left=None, right=None, data=None):
    self._max = max(chain([intvl[1]], (c._max for c in (left, right) if c)))
    self.intvl, self.left, self.right, self.data = intvl, left, right, data
```