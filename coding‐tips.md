* test_primality: all(n % d for d in range(3, int(n**0.5)+1, 2))
* color_vertex: minimal # of meeting time slots.
* find_cycles: directed: w not in exited, un-directed: w != parent
* topological_sort: yield EXIT, v0 makes a stack of dependencies.
* flood-fill: for rd, rc in directions: stack.append((r +rd, c +cd))
* search_kd: heappush(heap, (-sq_distance(tree.point, query), tree.data))
* 