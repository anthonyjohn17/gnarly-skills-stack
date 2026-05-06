# Context Is the New Bottleneck: Skills, Agents, and the Role of MCP

AI models are already highly capable. The central differentiator is no longer only which model is selected, but how context is structured around the model. Better outcomes come from better context management, stronger workflow design, and carefully built skills that encode repeatable expertise.

The same principle also clarifies the relationship between agent skills and the Model Context Protocol (MCP). Skills and MCP overlap in local workflows, but they solve different problems. Skills shape how an agent reasons through a workflow. MCP gives agents standardized access to tools, data, and external systems.

## Core Thesis

The main argument is straightforward:

> AI models are already very good. The real differentiator is context and how that context is structured.

Much of the current discussion around AI productivity focuses on tools, prompts, agents, and model comparisons. Those factors still matter, but the more important leverage point is the environment created for the model.

That environment includes:

- Context management
- Workflow design
- Skill-building inside agents
- Tool access
- Code, data, and conversation history

The quality of an AI system increasingly depends on whether these pieces are organized clearly enough for the model to act effectively.

## Models Are No Longer the Main Bottleneck

Modern models, including examples such as GPT 5.4 and Opus 4.6, are highly capable across many categories of work. Debates about which model is best for frontend work, backend work, or similar task categories are becoming less important than the way a task is framed.

This does not mean AGI has been reached. It means the field has crossed a practical threshold:

- Models can perform most common tasks reasonably well.
- Output quality depends heavily on the guidance and context provided.

The practical shift is from model selection to context design.

In the older paradigm, the primary question was:

> Which model should be used?

In the newer paradigm, the more important question is:

> What context does the model need in order to succeed?

## What Context Means

Context is everything the model can see when generating a response. It is not limited to the visible prompt. It includes the full decision environment provided to the model.

That environment may include:

1. The provider-level system prompt
2. Agent instructions, such as `agent.md` files
3. Skills
4. Tools for reading, writing, or calling APIs
5. The codebase or data being analyzed
6. Conversation history

Together, these inputs determine how the model interprets the task and what actions it is likely to take. Context is the model's working environment.

## The Problem with Large Agent Instruction Files

Many agent workflows rely on large instruction files such as `agent.md` or `claude.md`. These files can be useful in narrow cases, but they are often overused.

The problem is that large instruction files are usually injected into the model's context on every turn. If the file contains thousands of tokens, those tokens are repeatedly spent whether or not the current task needs them.

This creates several costs:

- Higher token usage
- Faster context window saturation
- Reduced performance over long sessions
- More irrelevant material competing for the model's attention

The key claim is:

> Most people do not need large always-loaded agent instruction files.

The cases where these files are useful are more limited. They make sense when the agent must always know proprietary company context, strict process rules, or methodologies that must be present in every interaction.

For most workflows, a more selective mechanism is better.

## Skills as the Better Default

Skills are a stronger mechanism for reusable agent behavior because they support progressive disclosure. Instead of loading a full instruction file every turn, the agent initially receives only the skill name and description. The full skill content is loaded only when the task requires it.

This makes skills more efficient than large always-on instruction files.

A skill can provide:

- Reusable instructions
- Domain-specific heuristics
- Decision rules
- Reference material
- Scripts or automation helpers

The benefits are significant:

- Lower token usage
- Cleaner context
- Better modularity
- Easier scaling across workflows

For example, a skill file may contain 1,000 lines of detailed instructions. The model does not need all 1,000 lines unless that skill is relevant. Initially, only the short name and description are exposed. The complete instructions are pulled in later when needed.

That makes skills a compact and scalable way to give agents specialized capabilities.

## The Biggest Mistake in Skill Creation

The common mistake is to create a skill too early.

The weak approach is:

1. Identify a workflow.
2. Immediately write a skill.

The stronger approach is:

1. Identify a workflow.
2. Manually guide the agent through the workflow step by step.
3. Iterate until the agent succeeds.
4. Convert the successful run into a skill.

The difference matters because a skill should capture proven behavior. If the process has not worked manually, the skill is likely to encode assumptions, gaps, and premature abstractions.

## Why Iteration Is Necessary

AI models do not think or understand in the human sense. They predict tokens based on patterns. When instructions are vague, the model approximates the desired behavior.

That approximation can lead to:

- Missed steps
- Superficial correctness
- Unsupported assumptions
- Hallucinated confidence

A better mental model is to treat the agent like a new employee or apprentice. The workflow needs to be demonstrated, corrected, and repeated before it can be formalized.

The process is:

1. Walk the agent through the first step.
2. Observe the result.
3. Correct mistakes.
4. Repeat the process.
5. Preserve the successful run.
6. Turn the successful run into a skill.

Only after a successful run exists does the workflow become a strong candidate for codification.

## Recursive Skill Building

Skill creation is not a one-time event. Even after a skill exists, the agent may still fail in some situations. Those failures are useful because they reveal missing instructions, weak assumptions, or unclear decision rules.

When a skill fails, the productive response is:

1. Identify why the failure happened.
2. Determine what instruction or rule was missing.
3. Correct the workflow.
4. Update the skill.

Over time, this creates a recursive improvement loop. The skill becomes more reliable because it absorbs lessons from real failures. Eventually, a mature skill can execute complex workflows with much less manual guidance.

## The Expectation Versus Reality Curve

Many people expect AI agent adoption to look like this:

```text
Instant success -> steady improvement
```

The more realistic pattern is:

```text
Initial frustration -> steep learning curve -> eventual high performance
```

The early period is often difficult because the agent does not yet know the workflow, preferences, or decision-making patterns that matter. After enough iteration, productivity can rise sharply.

The source argument frames the first two weeks as especially challenging, followed by a step change in effectiveness once the workflow starts to stabilize.

## A Useful Mental Model for Agents

Agents are not magic systems. They are better understood as apprentices.

They have broad general knowledge, but they do not automatically know a specific team's workflow, taste, priorities, or operating habits. Those patterns must be taught through context, correction, and repetition.

This mental model keeps expectations grounded:

- Agents can be highly useful.
- Agents need guidance.
- Workflows must be taught before they can be automated well.

## Scaling Agents the Right Way

A common mistake is to begin with too much complexity:

- Many skills
- Many sub-agents
- A large orchestration system
- Complex routing before the core workflow is stable

The better approach is gradual:

1. Start with one agent.
2. Build the core workflows.
3. Convert proven workflows into skills.
4. Add sub-agents only after the base system works.
5. Add complexity only when it solves a real problem.

The goal is productivity, not aesthetic architecture. A small system that works is more valuable than a complex system that looks sophisticated but fails in practice.

## Context Window Management

Models degrade as their context windows fill up. More context is not always better. Too much irrelevant or stale information can reduce reasoning quality and increase error rates.

The ideal operating range is roughly the first 70 percent of the context window. As the window approaches its limit, performance can become worse:

- Reasoning quality declines.
- Errors become more likely.
- The model may appear less capable.
- Important details compete with noise.

The analogy is cramming before an exam. More information does not help when it exceeds the system's ability to use it effectively.

## Code and Templates as Context

Code itself is now context. A model working inside a codebase can inspect the project directly rather than relying only on prose descriptions.

That means it is often unnecessary to explain basic facts such as:

- The project uses React.
- The project uses Next.js.
- The repository follows a particular directory structure.

If the code is available, the agent can read it. This makes high-quality templates valuable again. A good template gives the agent a strong starting context and reduces the amount of explanation required.

## The Risk of Downloading Random Skills

Prebuilt or downloaded skills should be treated carefully.

There are two main concerns:

1. Security risk, because skills may contain scripts or instructions that affect the local environment.
2. Workflow mismatch, because a generic skill may not reflect the actual process it is expected to support.

Skills work best when they are built from successful local runs. A skill should encode a workflow that has already been proven in the environment where it will be used.

## What Matters Most Now

The most important factors are not just model choice, fancy tools, or prebuilt systems. Those may help, but they are not the main source of leverage.

The most important factors are:

- Workflow quality
- Taste
- Decision-making patterns
- Reusable process knowledge

These can be captured, encoded, and reused through skills. The deeper value is not outsourcing judgment, but making judgment repeatable.

## Jobs and the Fear of a Permanent Underclass

The source also discusses fears that AI will replace white-collar jobs or create a "permanent underclass." The speaker treats that term as exaggerated while acknowledging that a real labor shift is happening.

The key belief is:

> People who understand how to use AI effectively will remain valuable.

The implication is that value shifts toward people who can structure context, guide agents, build workflows, and encode expertise into repeatable systems.

## Final Principles for Agent Workflows

Several principles summarize the argument:

1. Models are strong.
  Model selection matters less than it used to.
2. Context is everything.
  Poor context leads to poor output.
3. Less is more.
  Minimal, intentional inputs usually outperform overloaded context.
4. Skills should be built from real workflows.
  Effective skills come from successful runs, not abstract guesses.
5. Iteration should come before formalization.
  A workflow should succeed manually before it becomes a skill.
6. Failure is useful.
  Failures reveal missing instructions and become training data for improvement.
7. Scaling should be gradual.
  Productivity matters more than complex architecture.

## Bottom Line on Context

The real skill is not simply using AI. The real skill is designing systems that teach AI agents to behave according to a specific workflow, standard, and pattern of judgment.

That ability does not come primarily from tools. It comes from iteration, clarity, and the work of turning successful behavior into reusable context.

## Do Skills Replace MCP?

The second major question is whether skills replace MCP.

The short answer is:

> Skills do not replace MCP, although they overlap with MCP in local agent workflows.

Skills and MCP are both ways to expand what an agent can do, but they operate at different layers.

## What MCP Is

MCP, or Model Context Protocol, is an infrastructure layer between an agent and the outside world.

The basic setup is:

- A person or system sends a prompt.
- An agent receives the prompt.
- The agent calls an LLM.
- The LLM needs access to private data, tools, or real-world actions.

The LLM has two core limitations on its own:

1. It does not automatically know private data such as internal documents, tickets, databases, or operational systems.
2. It cannot directly take real-world actions because it only generates text unless tools are provided.

MCP addresses both problems by standardizing access to resources and tools.

## What MCP Provides

MCP provides access to resources such as:

- Internal documents
- Tickets
- Databases
- Real-time streams such as Kafka

It also provides access to tools such as:

- APIs
- External systems
- Actions that create, update, deploy, or query data

MCP acts as a universal adapter. It standardizes how agents discover capabilities, access tools, and query data. An MCP server can advertise what it can do, allowing agents to learn available capabilities dynamically.

## What Has Changed Recently in MCP

The MCP ecosystem has evolved quickly. Several developments are especially important.

### The Resources API Is Used Less Than Expected

MCP originally separated resources from tools. In practice, many developers prefer using the tools API for most interactions.

A resource query often behaves like a tool call, so the community has simplified usage patterns organically. This reflects a broader lesson: API design often changes when real users start building with it.

### Streamable HTTP Improves Deployment

Earlier MCP implementations relied heavily on Server-Sent Events. That created deployment and networking friction, especially for remote systems.

Streamable HTTP support makes remote deployment cleaner and more practical.

### OAuth 2.1 Enables User-Based Authentication

Earlier MCP servers often had to manage secrets internally. OAuth 2.1 support introduces user-based authentication flows similar to common GitHub OAuth popups.

This works especially well for local agents, such as coding agents running on a developer's machine.

The model is still weaker for headless microservices, where user-driven browser authentication is not always available. Further improvement is expected in that area.

## What Skills Are

A skill is a structured instruction set for a model.

Technically, a skill is often a Markdown file such as `skill.md`, stored locally and read by the agent when relevant.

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
  - Python scripts
  - Bash scripts
  - CLI wrappers
  - API calls through local automation

The purpose of a skill is to improve model performance by encoding domain-specific expertise and repeatable workflows.

Skills are usually distributed as files or directories, often through repositories such as GitHub. They are local and portable bundles of capability rather than hosted cloud services.

## Skills Versus MCP: Key Differences

Skills and MCP differ in the nature of data they handle, the execution model they assume, and the scope of systems they support.

### Nature of Data


| Skills              | MCP            |
| ------------------- | -------------- |
| Static              | Dynamic        |
| Reference knowledge | Real-time data |
| Predefined          | Queried live   |


Skills are well suited to stable instructions and reusable knowledge. MCP is better suited to live data, changing systems, and external state.

### Execution Model


| Skills               | MCP                       |
| -------------------- | ------------------------- |
| Local scripts        | Networked tools           |
| CLI-based workflows  | API-based workflows       |
| File-system oriented | Cloud or service oriented |


Skills often work through the local machine. MCP is designed for networked access to systems and services.

### Scope


| Skills             | MCP                           |
| ------------------ | ----------------------------- |
| Local environment  | Distributed systems           |
| Personal workflows | Organizational infrastructure |


Skills are strongest in local agent environments. MCP is stronger when agents need standardized access across services, teams, and infrastructure.

## Where Skills and MCP Overlap

The overlap appears when a skill includes a script that calls a CLI, and that CLI performs an external action such as deploying to the cloud.

In that case, the skill begins to look similar to MCP because it gives the agent an action pathway into the outside world.

This works well in local coding environments because CLIs already handle important operational details:

- Authentication
- Execution
- Environment configuration
- Access to local credentials

The skill can orchestrate those CLIs and produce behavior that resembles MCP-style tool use.

## Where Skills Break Down

Skills are less natural in agentic microservices or production systems.

Those environments may lack:

- A local file system
- Local CLI context
- User-driven OAuth flows
- Developer-machine credentials

In those cases, MCP is a better fit because it provides:

- Standardized APIs
- Auth handling
- Network-based access
- Service-oriented integration

Skills can mimic some tool behavior locally, but MCP remains the stronger abstraction for distributed systems.

## Emerging Convergence

The boundary between skills and MCP may shift over time. Skills are beginning to gain more programmatic interfaces, such as Python integration, which could make them useful inside custom agents beyond local workflows.

This points toward a possible future where skills become more portable across environments.

However, that pattern is still early and not yet widely adopted.

## Practical Guidance: When to Use Skills and When to Use MCP

Both mechanisms are useful.

Use skills when the goal is:

- Local workflow enhancement
- Coding-agent guidance
- Reusable domain expertise
- Repeatable instructions
- Personal or team process encoding

Use MCP when the goal is:

- Accessing real-time data
- Integrating external systems
- Operating in the cloud
- Supporting distributed services
- Standardizing tools across infrastructure

Skills are best for shaping the agent's reasoning and workflow. MCP is best for giving the agent reliable access to the outside world.

## The Big Picture

Skills and MCP are not replacements for each other. They are layers.

The simplest distinction is:

- Skills define how the agent should think through a workflow.
- MCP defines how the agent can act in the world.

The confusion comes from overlap in local environments, where a skill can call scripts and CLIs that perform real actions. That overlap does not eliminate the need for MCP in distributed systems.

## The Ecosystem Is Moving Quickly

The AI tooling ecosystem is evolving extremely fast. The source describes the pace as faster than anything the speaker has seen in more than 30 years.

That speed has consequences:

- Patterns are still forming.
- Best practices remain fluid.
- Overlap between tools is expected.
- Confusion is normal while the ecosystem matures.

In such an environment, rigid categories are less useful than clear mental models.

## Final Verdict

Skills do not replace MCP.

In local environments, skills can overlap heavily with MCP because they can orchestrate scripts, CLIs, and local workflows. In distributed systems, MCP remains essential because it provides standardized, authenticated, network-based access to tools and data.

The one-line mental model is:

> Skills shape the agent's intelligence. MCP extends the agent's reach into reality.

