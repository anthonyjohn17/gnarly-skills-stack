# Context Is the New Edge

AI models are already strong. The edge now is not only the model, the tool, or the prompt. The edge is context: what the model sees, how that information is shaped, and how repeatable workflows are encoded.

The same idea explains the relationship between skills and MCP. Skills teach agents how to work. MCP gives agents a standard way to reach tools, data, and external systems.

## Core Thesis

The central argument is simple:

> AI models are already good. The real differentiator is context and how that context is structured.

Many people optimize the visible layer: model choice, prompt tricks, tool stacks, and agent setups. The stronger leverage points are quieter:

- Context management
- Workflow design
- Skill-building inside agents

When the model is already capable, the surrounding system determines the result.

## Models Are No Longer the Bottleneck

Modern models, including examples such as GPT 5.4 and Opus 4.6, are highly capable. The field has not reached AGI, but it has crossed a practical threshold: models can perform many tasks well when guided properly.

The old question was:

> Which model is best?

The better question is:

> What context does the model need to succeed?

Model choice still matters. It just matters less than context quality, task framing, and workflow design.

## What Context Means

Context is everything the model can see while generating a response.

That includes:

1. Provider system prompts
2. Agent instructions such as `agent.md`
3. Skills
4. Tools for reading, writing, and API access
5. Codebases or data
6. Conversation history

Together, these inputs become the model's decision environment. The model does not operate on the prompt alone. It operates on the whole bundle.

## The Problem With Large Agent Files

Large instruction files such as `agent.md` or `claude.md` are often overused. They can help in specific cases, but they are commonly loaded into context on every turn.

That creates waste:

- Thousands of repeated tokens
- Higher cost
- Faster context saturation
- Worse performance over time
- More irrelevant information competing for attention

The sharp claim from the source is:

> 95% of people do not need `agent.md` files.

The remaining 5% may need them for proprietary company knowledge or strict methodologies that must always be present.

Most reusable behavior belongs somewhere else.

## Skills Are the Better Default

Skills are a more efficient way to structure reusable behavior.

Only a skill's name and description are exposed at first. The full content loads only when relevant. This is progressive disclosure applied to agent behavior.

That produces:

- Major token savings
- Cleaner context
- Better modularity
- More scalable workflows

A 1,000-line skill may initially cost only a short name and description in context. The agent reads the full instructions only when the task calls for them.

That makes skills more efficient than always-loaded instruction files.

## The Mistake: Creating Skills Too Early

The weak pattern is:

1. Identify a workflow.
2. Immediately create a skill.

The stronger pattern is:

1. Identify a workflow.
2. Manually guide the agent step by step.
3. Iterate until the workflow succeeds.
4. Convert the successful run into a skill.

A skill should encode a proven workflow, not an imagined one.

## Why Iteration Matters

AI models do not think or understand in the human sense. They predict tokens from patterns.

Vague instructions lead to vague execution:

- Missed steps
- Approximation
- Hallucinated correctness
- Confident but incomplete output

The better mental model is an apprentice. The agent needs a workflow demonstrated, corrected, and repeated.

After a successful run exists, that run becomes the blueprint for a skill.

## Recursive Skill Building

Skill creation is not final. Agents still fail after skills are written.

The failure loop should be simple:

1. Identify why the agent failed.
2. Find the missing rule, step, or assumption.
3. Fix the workflow.
4. Update the skill.

Failures become improvement data. Over time, skills become more reliable and can execute increasingly complex workflows with less supervision.

## The Adoption Curve

Most people expect:

```text
Instant success -> steady improvement
```

Reality looks more like:

```text
Initial frustration -> steep learning curve -> high performance
```

The first couple of weeks can feel painful. After the workflow starts to stabilize, productivity can rise quickly.

## Agents Are Apprentices

Agents are not magic. They are apprentices.

They know broad general information, but they do not automatically know a specific workflow, taste, or decision pattern. Those patterns need to be taught through examples, correction, and context.

This keeps expectations grounded:

- Agents are useful.
- Agents need guidance.
- Workflows must be taught before they can be automated well.

## Scaling Agents

The common mistake is starting with too much machinery:

- 15 skills
- 10 sub-agents
- A complex system before the core workflow works

The better path is smaller:

1. Start with one agent.
2. Build core workflows.
3. Convert proven workflows into skills.
4. Add sub-agents later.
5. Add complexity only when it solves a real problem.

Productivity matters more than architectural aesthetics.

## Context Window Management

Models degrade as context fills up. More context is not automatically better.

The ideal range is roughly 0-70% of the context window. Near the limit, models tend to produce:

- Worse reasoning
- More errors
- Less useful responses
- More noise competing with important details

The analogy is cramming before an exam. Too much information can reduce performance instead of improving it.

## Code and Templates Are Context

Code itself is now context.

A model inside a repository can read the codebase. It does not need every obvious fact explained in prose, such as whether a project uses React or Next.js.

This makes templates valuable again. A strong template gives the model a strong starting environment. Better starting context means less explanation and better execution.

## The Risk of Random Skills

Random downloaded skills are risky for two reasons:

1. Security risk, especially if scripts or tool calls are included.
2. Workflow mismatch, because generic skills rarely match the local process.

Skills work best when they are built from successful local runs. The source's position is direct: effective skills come from workflows that have already worked in practice.

## What Actually Matters

The main leverage is not:

- Model choice
- Fancy tools
- Prebuilt systems

The main leverage is:

- Workflow
- Taste
- Decision-making patterns

Those patterns can be captured, encoded, and reused through skills.

## Jobs and the Permanent Underclass Concern

The source briefly addresses fears that AI will replace white-collar jobs or create a "permanent underclass."

The term is treated as exaggerated, but the shift is treated as real.

The core belief:

> People who understand how to use AI effectively will remain valuable.

The value moves toward people who can guide agents, structure context, encode workflows, and turn judgment into repeatable systems.

## Final Principles for Agent Work

The source's operating principles are compact:

- Models are strong. Stop obsessing over them.
- Context is everything. Bad context creates bad output.
- Less is more. Intentional inputs beat overloaded prompts.
- Build original skills. Do not outsource thinking.
- Iterate before formalizing. Success comes before codification.
- Embrace failure. Failures show what the skill must learn.
- Scale gradually. Productivity beats complexity.

## Bottom Line on Agents

The real skill is not simply "using AI."

The real skill is designing systems that teach agents to follow a specific workflow and standard of judgment.

That does not come from tools alone. It comes from iteration, clarity, and doing the work that many people try to skip.

## Do Skills Replace MCP?

The second major question is whether skills replace MCP.

The answer:

> No. Skills do not replace MCP, but they overlap with MCP in local agent workflows.

Skills and MCP both expand what agents can do. They do it at different layers.

## What MCP Is

MCP, or Model Context Protocol, is an infrastructure layer between an agent and the outside world.

The setup:

- A prompt reaches an agent.
- The agent calls an LLM.
- The LLM needs private data or real-world action.

On its own, the LLM has two limits:

1. It does not know private data such as documents, tickets, databases, or internal systems.
2. It cannot take real-world action unless tools are provided.

MCP addresses both.

## What MCP Provides

MCP gives agents access to resources:

- Internal documents
- Tickets
- Databases
- Real-time streams such as Kafka

It also gives agents access to tools:

- APIs
- External systems
- Actions such as deploy, update, and create

MCP acts like a universal adapter. It standardizes how agents discover capabilities, access tools, and query data. An MCP server can advertise what it can do, and the agent can learn those capabilities dynamically.

## Recent MCP Changes

MCP has changed quickly.

### The Resources API Is Used Less

MCP originally had a separate resources API. In practice, developers often use the tools API for everything.

A resource query is close to a tool call, so real-world use has simplified the design.

The broader lesson: API design rarely survives first contact with real users unchanged.

### Streamable HTTP Matters

Earlier MCP usage leaned on Server-Sent Events. SSE created remote deployment and networking friction.

Streamable HTTP makes cloud deployment cleaner and easier.

### OAuth 2.1 Matters

Earlier MCP servers often had to manage secrets internally.

OAuth 2.1 adds user-based authentication flows, similar to GitHub OAuth popups. This works especially well for local agents, such as coding agents on a developer machine.

It is still weaker for headless microservices, where browser-driven user auth is less natural. More improvement is expected there.

## What Skills Are

A skill is a structured instruction set for a model.

Technically, it is usually a local Markdown file such as `skill.md`, read by the agent when needed.

A skill can include:

1. Instructions
   - Procedures
   - Heuristics
   - Decision rules

2. Static resources
   - Reference data
   - Documentation
   - Domain models, such as plant data for landscaping

3. Scripts
   - Python
   - Bash
   - CLI calls
   - API calls through local automation

Skills enhance model performance by encoding domain expertise and repeatable workflows.

They are stored as files or directories, often shared through GitHub. They are not cloud-hosted by default. They are local, portable bundles of capability.

## Skills Versus MCP

Skills and MCP differ across data, execution, and scope.

### Data

| Skills | MCP |
| --- | --- |
| Static | Dynamic |
| Reference knowledge | Real-time data |
| Predefined | Queried live |

### Execution

| Skills | MCP |
| --- | --- |
| Local scripts | Networked tools |
| CLI-based | API-based |
| File-system oriented | Cloud or service oriented |

### Scope

| Skills | MCP |
| --- | --- |
| Local environment | Distributed systems |
| Personal workflows | Organizational infrastructure |

Skills are strongest for local workflow intelligence. MCP is strongest for live systems and standardized infrastructure access.

## Where They Overlap

The overlap appears when a skill contains a script, the script calls a CLI, and the CLI performs an external action such as deploying to the cloud.

That starts to look like MCP.

This works locally because CLIs already handle:

- Authentication
- Execution
- Local configuration

In local coding agents, skills can mimic some MCP functionality by orchestrating existing tools.

## Where Skills Break Down

Skills fit poorly in agentic microservices and production services.

Those environments may lack:

- A local file system
- CLI context
- User-driven OAuth
- Developer-machine credentials

MCP fits better because it provides:

- Standardized APIs
- Authentication handling
- Network-based access

Skills can approximate tool use locally. MCP remains the stronger abstraction for distributed systems.

## Emerging Convergence

The boundary is not fixed.

Skills are beginning to gain APIs, including Python integration. That could make them more portable inside custom agents and beyond local environments.

Still, this pattern is early and not widely adopted.

## Practical Takeaways

Both skills and MCP matter.

Use skills for:

- Local workflows
- Coding agents
- Workflow enhancement
- Domain expertise
- Repeatable process

Use MCP for:

- Services
- Real-time data
- System integration
- Cloud operations
- Distributed infrastructure

The distinction is simple:

- Skills shape how an agent thinks.
- MCP expands where an agent can act.

## The Bigger Picture

This is not replacement. It is layering.

Skills and MCP solve adjacent problems. The confusion comes from local environments, where scripts and CLIs can make skills behave like tools. That overlap does not remove MCP's value in distributed systems.

## The Meta Insight

The ecosystem is moving extremely fast. The source describes the pace as faster than anything the speaker has seen in more than 30 years.

That speed means:

- Patterns are still forming.
- Best practices are fluid.
- Overlap is normal.
- Confusion is expected.

Clear mental models matter more than rigid categories.

## Final Verdict

Skills do not replace MCP.

In local environments, they can overlap heavily. In distributed systems, MCP remains essential.

The one-line model:

> Skills shape the agent's intelligence. MCP extends the agent's reach into reality.
