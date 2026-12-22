# Distance-vector routing in Java

[RouterNode.java](RouterNode.java) models one router in a network simulator. Each router knows its direct link costs and learns about more distant destinations from neighbours. It uses those updates to choose a next hop for each destination.

**Repository scope** — This is a simulator component. The original simulator, packet and GUI classes are absent, so the file cannot run on its own.

## A route that changes twice

Suppose router 0 can reach router 2 directly for a cost of 9. Its link to router 1 costs 2.

```text
       2         3
  0 -------- 1 -------- 2
  |                     |
  +---------- 9 --------+
```

| Event at router 0 | Cost to router 2 | Next hop |
| --- | ---: | ---: |
| Only direct links are known | 9 | 2 |
| Router 1 advertises a cost of 3 to router 2 | 2 + 3 = 5 | 1 |
| The link to router 1 rises from 2 to 8 | 9 | 2 |

In the last row, the indirect path now costs 11. The router switches back to the direct link.

### What poison reverse changes

While router 0 reaches router 2 through router 1, it advertises that destination back to router 1 with a cost of `INFINITY`. This discourages router 1 from sending traffic for router 2 straight back to router 0. Router 0 still keeps its own cost of 5.

The `PoisonReverse` flag defaults to `true`. The example illustrates a two-router loop prevention technique. Longer loops can still occur.

## Follow an update in the source

1. `recvUpdate` copies the sender’s advertised costs into its row of `DistTable`.
2. `costChange` compares the direct cost with the cost through each reachable neighbour and updates the local distance vector and next hops.
3. `broadcastDistance` prepares a separate vector for each neighbour and applies poison reverse before sending it.
4. `updateLinkCost` handles a change to a direct link and triggers a new calculation.

## Simulator dependencies

| Missing class | Role |
| --- | --- |
| `RouterSimulator` | Provides `NUM_NODES`, `INFINITY`, the simulation clock and packet delivery through `toLayer2` |
| `RouterPacket` | Carries the source, destination and advertised cost vector |
| `GuiTextArea` | Displays the router’s cost and next-hop table |

With a compatible simulator, reproduce the example by initializing router 0 with costs `[0, 2, 9]`, delivering router 1’s vector `[2, 0, 3]` and calling `updateLinkCost(1, 8)`.
