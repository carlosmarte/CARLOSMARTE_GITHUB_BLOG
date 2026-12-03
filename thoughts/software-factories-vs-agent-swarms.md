# Software factories vs. agent swarms

A software factory governs how changes are built, verified, and released. An agent swarm coordinates how multiple agents divide work, adapt as they learn, and combine their results. These are different layers: a factory can use a swarm as one stage in its implementation process.

## How an agent swarm runs

I think of an agent swarm as a coordination pattern that can run on its own once triggered by a request, schedule, or event. Its runtime runs the agents, carries task state between steps, and stops when it returns a result or reaches a limit.

The swarm might have a lead agent that assigns work and combines results, or let agents hand work directly to the next specialist. In either case, a runtime carries out those decisions. [Anthropic's multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) provides examples of coordinator and handoff patterns.

For a library upgrade, I could run a swarm on its own to investigate and return a migration plan. Or I could use it inside a software factory to propose a patch, while the factory runs checks and controls what gets released.

## Comparing the two

| | Software factory | Agent swarm |
|---|---|---|
| **Primitives** | Specs, version control, build pipelines, test environments, release gates, and deployment artifacts | Agents with scoped tools, task assignments, messages or handoffs, shared artifacts, and result aggregation |
| **Principles** | Make builds reproducible. Define acceptance criteria up front. Feed failed checks back into implementation. | Give each agent a clear scope. Parallelize independent work. Verify combined results and set stopping conditions. |
| **Pros** | Repeatable checks, traceable releases, and consistent delivery across teams | Broader exploration, specialized perspectives, and potentially faster results when tasks can run independently |
| **Limitations** | Pipelines and tests take work to maintain. Weak acceptance checks can let incorrect behavior ship. | Agents can duplicate work, lose context, or make conflicting edits. Coordination and model calls add cost, especially when tasks depend on each other. |

The factory provides the controls around delivery; the swarm provides one way to carry out work. A swarm can return a plan independently, or contribute implementation work to a factory whose checks and release gates determine what ships.

**Related references:** Agent execution loop; Multi-agent failure study.
