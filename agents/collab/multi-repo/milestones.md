# Description: One milestone task per large cross-project feature carrying its edges as chains and branches, reusing an existing orchestrator task when possible
- Milestone per feature: Carry the cross-project edges of each large feature in
  one milestone task of the orchestrator backlog. Prefer an existing
  orchestrator task that needs both sides of the edge; when none exists, create
  a minimal milestone task. Avoiding empty wrapper tasks means preferring an
  existing task, never skipping or delaying an edge.
- Edge notation & referenced tasks: Write the edges of a milestone as chains
  (`A -> B`) and comma-separated branches (`A -> B, C -> D`). Reference only
  the terminal task of each intra-project chain, since the project backlog
  already carries the earlier edges, except when a cross-project edge connects
  intermediate tasks, which are then referenced directly.
