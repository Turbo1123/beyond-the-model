---
title: "Beyond the Model: The Philosophy, Engineering, and Human Meaning of Agent Harnesses"
subtitle: "From Claude Code to Codex to DeepSeek Harness"
lang: en
date: 2026-08-23
---

# Beyond the Model

## The Philosophy, Engineering, and Human Meaning of Agent Harnesses

### From Claude Code to Codex to DeepSeek Harness

Expanded Research and Writing Edition · 2026-08-23

\newpage

# Prologue: The Pause Before the Terminal

You type a sentence into the terminal: “Clear out the unused build artifacts in this project, then run the tests again.”

A few seconds later, a command appears on the screen. It may be safe, deleting only a cache directory that has already been confirmed. Or an empty variable, an extra space at the end of a path, or a wildcard expanding more broadly than expected may cause it to touch files it should not. The command has not run. The interface pauses, showing the proposed action, working directory, and risk notice, then asks: do you approve?

Those few seconds of pause are the best entry point for understanding an agent Harness.

On the surface, all the preceding work was done by a language model: it understood natural language, inspected the project structure, inferred which files could be removed, and generated a shell command. But a model alone does not turn a sentence into a real action. Before the command appears, some system assembles the current directory, project instructions, available tools, and permission rules into context the model can see. After the command returns, some system parses the tool call, validates its parameters, identifies risk, and decides whether approval is required. If you agree, some system must also choose an execution environment, apply a sandbox, start the process, capture output, handle cancellation signals, and write the result back to the session. Only then can the model decide what to do next in light of that result.

The model offers candidate actions. The Harness decides how candidate actions become real.

For this reason, a Harness is neither a negligible layer of “glue” around a model nor mere engineering scaffolding that joins an API, a terminal, and an interface. It is closer to a miniature institution. It determines what may be seen, what may be said, which actions require authorization, which facts must be recorded, which failures may be retried, and which errors must stop the process. It also determines who is entitled to decide: the model, the user, a policy engine, the operating system, or another agent.

The values of a Harness are seldom written in its promotional language. They are written into details like these. Is an allowance one-time or permanent? After an operation is denied, will the system keep trying it by another route? Do tool results enter the log in full? After context compaction, which facts are retained and which are replaced by summaries? Can a subagent inherit the main agent’s permissions? Does the interface show a tool’s raw output, a formatted summary, or a green notice sufficient to make someone believe the operation has succeeded? Every apparently local engineering choice shapes the relationship between people and agents.

This book takes three systems as observation windows, following the order in which they became public.

The first is Claude Code. It appeared on February 24, 2025, alongside Claude 3.7 Sonnet as a limited research preview, turning “a reasoning model acting continuously in a real codebase” into a terminal product earlier than the other two samples. The user’s machine also retains a leaked snapshot of Claude Code source from March 2026. It is not an official open-source release by Anthropic, nor did its exposure grant an open-source license permitting unrestricted copying or redistribution. This book treats it only as a read-only research sample from a particular moment. The snapshot shows TypeScript, Bun, React/Ink, tools, permission interfaces, bridges, telemetry, feature gates, compaction, and multi-agent capabilities woven into a highly productized whole. It resembles not a textbook arranged to clarify an architecture, but a living product organization still beating after dissection.

The second is OpenAI Codex’s open-source Harness. Codex CLI became public in April 2025. Its early TypeScript version later gave way to a Rust-centered implementation, separating sessions, turns, tool registration and routing, protocol, app-server, approvals, and operating-system sandboxing into relatively clear layers. By August 2026, OpenAI had explicitly positioned it as an open agent Harness embeddable in products: terminals, IDEs, desktop applications, automation, and business software can share the same spine of action, while hosts retain their own interface, context, and approval flows. It resembles a machine with a rigorous protocol that can enter other machines: its boundaries are maintained jointly by types, events, intersections of authority, and process isolation.

The third is DeepSeek Harness, released in August 2026. It takes “Everything Is a Plugin” very far: model adapters, the tool registry, the session log, and even the default agent loop itself all sit in the same composable, unloadable Cordis plugin tree. It resembles an experimental city that deliberately exposes its structure. Nearly every road can be replaced, and every capability must explain how it enters, how it exits, and how it leaves behind reconstructible facts.

The three are not symmetrical. Codex and DeepSeek Harness can be read, modified, and rebuilt under explicit open-source licenses; the Claude Code snapshot can help us observe, but cannot be called “open-source Claude Code.” Codex’s open-source CLI is not the whole of its cloud and IDE products; DeepSeek Harness remains in developer preview, and today’s module boundaries may not be tomorrow’s compatibility commitments. Precisely because of this asymmetry, this book will not produce a tidy but false feature scorecard. We compare not whose checklist has more boxes, but how three systems, at different model generations and stages of product development, answer the same fundamental questions.

Those questions can be condensed into a single chain of work:

> A person states an intention; the system organizes a world; the model proposes an action; tools change the world; the system records the consequences; the person decides whether to continue.

No link in that chain can be replaced merely by making the model “smarter.” The stronger the model, the richer its candidate actions, and the more clearly the system must handle permissions, time, ownership, and evidence. When a model that can only answer questions makes a mistake, it usually produces mistaken text. When a model can execute shell commands, modify files, call external services, and dispatch subagents makes a mistake, it produces state changes. The reversibility of language and the irreversibility of action meet at the moment of a tool call. The Harness’s task is to design that encounter as a controllable, visible, and recoverable process.

That is why this book discusses engineering, philosophy, and people alike.

The engineering sections proceed through real source code: how turns and steps are organized; how streaming model responses become tool calls; how tools are registered, validated, scheduled concurrently, and presented; how approvals and sandboxes are layered; how logs, recovery, forks, and compaction sustain session continuity; and how plugins, skills, MCP, hooks, and multi-agent systems extend the whole. We will take one task—modify a file and run tests—through all three implementations, observing where they make different decisions.

The philosophical sections ask about the concepts behind those mechanisms. Does autonomy mean escape from human control, or the sustained pursuit of a goal within explicit boundaries? Is memory a passage of text inserted back into a prompt, or a traceable history of events? Do tools extend a model’s capabilities, or do they place the model within institutions of files, processes, credentials, and responsibility that people have already built? When a system rewrites the past through compaction, is it saving tokens, or explaining history to its future self?

The human sections refuse to treat “human in the loop” as an answer. A person is not a supervisor drawn outside a flowchart, occasionally clicking an approval button. A person may be the principal who sets a goal, the administrator who configures defaults, the professional who reviews results, a colleague affected by automated decisions, or someone responsible for a system’s consequences who has never read its logs. Each approval consumes attention. A flood of poor prompts trains people to click “Allow” mechanically. Unexplained automatic denials can likewise drive them to bypass safety mechanisms. Permission design is not only security-policy design; it is also the design of attention and of organizations.

This book will not claim to derive a general truth about intelligence from three codebases. Source code can tell us which tools a system registers, how it arranges state, and where it requests approval. It cannot by itself tell us whether a particular human–machine relationship is justified, nor can it prove what experience users actually receive. The book therefore continually distinguishes four kinds of evidence: facts directly supported by source code, product behavior described in official documentation, engineering interpretations inferred from several implementation details, and philosophical judgments that require independent argument.

Now let us return to that pause before the terminal.

What you see is not intelligence with its pause button pressed. On the contrary: this is the moment when intelligence enters shared life from abstract capability. The model has made a suggestion; the system has revealed its boundaries; the person retains judgment; the operating system awaits a limited authorization. No single party possesses complete control, and none can entirely shift responsibility onto another.

This book studies the structure that makes their working together possible.

\newpage

# Introduction: Beyond the Model

## I. Why model capability does not automatically become the capacity to do work

Language models are good at continuing the context already available to them into a plausible passage of text. Even formidable code-reasoning ability does not alter this basic fact: a model receives sequences and produces sequences. Files do not change because a model “knows they should be changed”; tests do not start because a model “judges they should be run”; a Git commit does not exist because a model “plans to create” one. The capacity to do work comes from a longer causal chain, of which the model is only the link that produces candidate decisions.

That chain contains at least six kinds of work.

First, organizing perception. The system must decide what information to give the model: user messages, system rules, `AGENTS.md` or `CLAUDE.md` in the project, the current directory, Git state, available tools, past conversation, newly completed tool results, and potentially relevant skills and external resources not yet loaded. The model does not face the “real world”; it faces a world cut to size for it by the Harness.

Second, translating intent. A tool call in a model’s output is only a structured candidate with a name and parameters. The system must recognize it, parse it, validate it, and map it to a real implementation. Wrong parameter types, an already-unloaded tool, a tool name inherited from an old session, or a schema absent from the current turn’s context must all be addressed before execution.

Third, mediating action. Real actions may occur in a local process, a remote sandbox, an MCP server, a browser, a database, or another agent. The system must choose an execution environment, inject credentials and environment variables, limit file and network access, handle timeouts, cancellation, and concurrency, and wrap uncontrollable external behavior in relatively stable interfaces.

Fourth, sustaining continuity. A task usually contains multiple model requests and tool calls. The system must know which inputs remain unprocessed, which tools are still running, whether the current turn has ended, where to recover after a crash, what to compact when context grows too long, and at which boundary to copy a forked session. Without this temporal structure, an “agent” is merely a string of API calls coincidentally connected to one another.

Fifth, allocating power. The existence of a tool does not mean the model may call it, and the ability to call it does not mean the action can run immediately. The system must distinguish capabilities, policy, authorization, and isolation: whether a rule permits a command, whether it requires one-time user approval, whether it must still run inside a sandbox after approval, and whether a subagent may inherit that approval. This is the constitutional part of an agent system.

Sixth, presentation and accountability. People need to know what the system is doing, why it has stopped, which files it changed, what resources it consumed, and whether its results are verifiable. Other clients must obtain the same events through the protocol. Logs serve both recovery and audit; interfaces both convey state and shape human trust. An action that occurs but cannot be presented reliably is difficult to incorporate into a responsible workflow.

Together, these six kinds of work show that model capability and the capacity to do work are not connected by a straight line. Stronger models can improve the quality of candidate decisions, but they cannot automatically supply permission boundaries, recoverable state, or operating-system isolation. On the contrary, the more complex the actions a model can propose, the greater the Harness’s responsibility.

## II. A Harness is not a synonym for a “framework”

The software industry is quick to generalize new concepts. A project that wraps a model API and registers a few tools may call itself an agent framework or an agent Harness. For comparison to be meaningful, this book needs a narrower definition.

An agent Harness is a runtime system that places a model in a sustained action loop. At minimum, it must manage four closed loops: context enters the model; model actions enter tools; tool results return to context; and human authorization and intervention enter execution decisions. A prompt template alone is not a Harness. An SDK that defines tools but has no session lifecycle is not yet a complete Harness. Nor is an orchestration interface that can only draw workflows, without actual execution or recovery semantics; it, too, covers only part of the problem.

The word “Harness” itself carries several metaphors. It can mean horse tack, giving a powerful actor direction and constraint. It can mean a wiring harness, connecting heterogeneous components into a working whole. Or it can mean a test fixture, fixing variables, injecting inputs, and observing outputs so that behavior can be repeatedly verified. All three metaphors hold, but each emphasizes a different philosophy.

If the emphasis is on horse tack, the central question is control: who holds the reins, whether boundaries obstruct capability, and when authority should be released. If the emphasis is on a wiring harness, the central question is composition: how models, tools, storage, protocols, and interfaces connect, and whether components can be replaced. If the emphasis is on a test fixture, the central question is evidence: whether the same inputs can be replayed, failures located, and the system made to prove what it has done.

Claude Code, Codex, and DeepSeek Harness combine these three tendencies in different proportions. The Claude Code snapshot reveals the real complexity of human interaction, product modes, and execution environments. Codex invests more structure in protocol, state, and secure execution boundaries, and exposes them as a Harness platform that host applications can own. DeepSeek most actively writes composability into the system’s very being. Of course, this is only one way into the analysis, not an exclusive label for each system. All three contain control, connection, and verification; they simply choose different primary principles of organization.

## III. Where, exactly, is the “agent”?

People often imagine an agent as an object: it has a name, goals, memory, and tools, and thinks and acts continuously in some loop. Source code makes that picture less stable.

In the Claude Code snapshot, `QueryEngine` retains state across turns, the asynchronous generator in `query` runs the model–tool loop, and React/Ink state, permission context, services, and feature gates continually alter its behavior. In Codex, sessions, turn context, tasks, the tool router, protocol events, and the sandbox runtime together constitute a piece of work; no one file can monopolize the full meaning of “agent.” In DeepSeek Harness, even the default agent loop is a service that can be replaced from the plugin tree; a live `Agent` interface, an append-only `Session`, an LLM adapter, and a tool runtime are provisionally composed through events and service relationships.

An agent is therefore better understood as a relationship maintained by the runtime than as an isolated entity. It is jointly defined by current context, callable capabilities, outstanding obligations, persistent history, its position within permissions, and channels of interaction. Change the tools, the permission mode, or the session projection, and the same model appears as a different agent. Preserve those structures while replacing the model, and the system’s identity may be more continuous than intuition suggests.

This is not a mere language game. Locating the agent in the model inclines us to solve every problem with better prompts. Locating it in the entire relational structure is what makes us take logs, interfaces, recovery, authorization, and human roles seriously.

## IV. Three samples and asymmetric boundaries

The book’s three samples deliberately retain their differences.

Claude Code is a different case. The local license in Anthropic’s official repository reserves all rights, and the repository itself does not contain the complete runtime kernel. The separately retained `claude-code-leaked` directory came from a publicly discussed source-map exposure. It provides many readable TypeScript files, but it is not an official open-source release. A third party’s MIT label on the repository cannot grant rights on the original copyright holder’s behalf. This book therefore treats it as local research material: its structure may be observed, modules counted, and control flow analyzed, but large implementation passages are neither copied nor packaged as a freely reusable codebase.

The Codex repository uses the Apache-2.0 license. OpenAI’s official materials from August 2026 state that the same open-source Harness drives experiences including the App, CLI, and IDE, while also making the open-source boundary explicit: key components such as the CLI, SDK, and app-server are public; the IDE extension and Codex cloud are not; model access and hosted services also lie outside the repository. Accordingly, this book’s engineering conclusions about Codex remain within what fixed source and official documentation can support. We can analyze how the Rust core organizes sessions and turns, how tools are registered and exposed on demand, how permissions, Guardian, and sandboxes cooperate, and how app-server exposes a protocol through Thread, Turn, and Item. We cannot thereby claim to know the full backend design of the complete Codex product.

DeepSeek Harness uses the MIT license, and its source openly defines it as an open agent Harness. The architecture documentation for the fixed research version is direct: model adapters, the tool registry, the session log, and the agent loop are all plugins, contributing capabilities to shared context through services, typed events, and reversible effects. This makes it particularly suitable for studying whether a Harness can make every part of itself an extension point.

Asymmetry does not weaken comparison. It forces us to build a better method. We compare not abstract brands but design choices that can be grounded in evidence. We do not describe a snapshot from one point in time as an eternal architecture; infer a capability’s absence from missing code; or confuse a product-documentation promise with the appearance of code on a local machine. The historical sections that follow will also read product time alongside model time. A release date is not decorative background: it determines how long the models of the time could reliably work, how many tools they could call, how much context they could sustain, and what engineering teams most urgently needed to add around them.

## V. How to read this book

The chapters that follow repeatedly use four levels.

The first is source-code fact. For example, tool orchestration in the Claude snapshot executes contiguous concurrency-safe calls in batches and serializes non-read-only calls; Codex’s `RegularTask` repeatedly invokes `run_turn` until the input queue contains no unprocessed input; a DeepSeek step appends the turn, step, user message, assistant chunk, tool call, and tool result as session events. Such statements can be checked against pinned commits or local files.

The second is engineering interpretation. We may, for example, see append-only events as the common foundation for recovery and projections across multiple interfaces, stable tool ordering as a prompt-cache optimization, and one-time authorization as a way of shrinking the duration of permission. These conclusions are not the literal contents of a single line of code, but are jointly supported by multiple implementations.

The third is design trade-off. The more thoroughly a system is pluginized, the more replaceable its capabilities become, but compositional validity and configuration intelligibility become new costs. Centralized product code can more easily refine a complete interaction, but it may entangle the core loop with product state. Strongly typed protocols can constrain cross-process behavior, while also raising the cost of evolution. There is no absolute ranking of trade-offs outside their context.

The fourth is philosophical and social judgment. We will argue, for example, that approval is not simply a way to keep people in the process, but a distribution of attention and responsibility; that compaction is not a lossless technical operation, but a re-narration of the past; and that multi-agent systems do not naturally amount to cooperation among multiple subjects, but may be resource scheduling by a main process across several execution units. These views draw on engineering facts as material, but cannot claim to be automatically proved by source code.

If you are an engineer, you can treat each chapter as a source-reading map: first understand the concepts, then follow the paths in the appendices into implementation. If you come from product or the humanities, you may temporarily skip details, but do not skip the boundaries, because those boundaries determine how a system affects people. If you plan to design a Harness yourself, read two lines at once: a control flow, which tells you how the program proceeds; and a responsibility flow, which tells you who proposed, who authorized, who executed, who can explain, who can stop, and who must bear the consequences when something goes wrong.

Beyond the model is not an empty shell without intelligence. There are time, power, memory, institutions, and people. That is where real agent engineering begins.

\newpage

# Part I — History: Harnesses in 2025–2026

\newpage

# Chapter 1. Three Beginnings: From Claude Code to DeepSeek Harness

Technical history is often written as a sequence of ever larger numbers: more parameters, longer context, higher benchmark scores. But the history of the agent Harness cannot be written only as a ranking of models. First of all, it is a history of how capability acquired a body. A model’s ability to generate a correct patch in an evaluation does not mean it can enter an unfamiliar codebase, find the relevant files, modify them, run tests, discover failure, correct the error, and return evidence to a person. That longer chain depends on the joint support of file systems, terminals, tool protocols, session state, permissions, sandboxes, interfaces, and human attention.

The three systems studied in this book happened to become public in sequence over eighteen months: Claude Code appeared first in February 2025; Codex CLI was open-sourced in April of that year; Codex cloud entered research preview in May; and DeepSeek Harness was released in August 2026. Six days later, OpenAI for the first time publicly defined Codex as an open agent Harness embeddable in products. This sequence does not prove that what came later is more advanced, nor does it imply that what came earlier remained unchanged. It gives us three different cross-sections instead: a terminal collaborator built directly by a model company; a system that grew from a protocolized execution kernel into an open Harness platform; and a plugin architecture that openly treats the question of how the Harness itself is composed as primary.

Let us place the key dates in a table first:

| Date | Event | Relation to models at the time | How this book uses it |
|---|---|---|---|
| 2025-02-24 | Claude Code limited research preview | Released on the same day as Claude 3.7 Sonnet | Historical starting point for the three cases |
| 2025-04-16 | First public npm version of `@openai/codex` | The early CLI used `o4-mini` by default | Starting point of the open-source Codex CLI |
| 2025-05-16 | Codex cloud research preview | Powered by `codex-1`, optimized from o3 | Product starting point that must be kept distinct from the CLI |
| 2026-08-13 | Public DeepSeek Harness repository created | On the same day as DeepSeek-V4-Pro GA | Research starting point for the pluginized Harness |
| 2026-08-19 | OpenAI publishes “Codex as a platform” | Against the background of GPT-5.6 and the complete open-source Harness | Public milestone in Codex’s shift from a set of products to a platform |

These dates come from different kinds of evidence: official product announcements, package registries, official repositories, and GitHub metadata. They mean different things as well. “First research preview,” “first public software package,” “cloud product release,” and “open-source repository creation” are not the same event. The historical sequence can be established, but the product boundaries must be explained separately.

## I. February 24, 2025: Claude 3.7 Sonnet and Claude Code

On February 24, 2025, Anthropic released Claude 3.7 Sonnet and Claude Code together. The announcement described 3.7 Sonnet as a hybrid reasoning model: the same model could answer quickly or invest more reasoning tokens in extended-thinking mode, while API users could control the thinking budget. Claude Code, which appeared alongside it, was an agentic coding tool in the terminal, initially available only as a limited research preview.[^02-three-beginnings-claude37]

That same-day release matters a great deal. Claude Code was not a stable, general agent architecture first built and then casually connected to a new model. From birth, it was mutually defined by the behavioral characteristics of 3.7. In the evaluation notes of the same announcement, Anthropic emphasized that Claude 3.7 was given a relatively simple scaffold: principally bash, string-replacement file-editing tools, and a planning tool, with the model itself deciding what to search, run, and modify. The point is not that there was “no Harness,” but that more control was handed to the model so that it could demonstrate capability across multiple rounds of action.

Once such capability enters a user’s real terminal, the minimal scaffold quickly grows thicker. An evaluation can calculate whether a problem was solved in a prepared environment. A product must confront paths with spaces, commands that do not exit for a long time, test processes that continue to hold resources, credentials in environment variables, instructions the user adds midway through a task, and the question of how tool results can be displayed on a limited screen. Claude Code’s early announcement already defined it as an “active collaborator”: it could search and read code, edit files, run tests, use command-line tools, and keep the user informed. In other words, 3.7 Sonnet supplied longer reasoning trajectories, while Claude Code had to constrain those trajectories into a work process that could be read, stopped, and taken over.

By May 22, 2025, Claude Code entered general availability with Claude 4. Claude 4 added tool use during extended thinking, parallel tool calls, and the ability to save key facts to files in order to sustain continuity when given local-file capabilities; Claude Code simultaneously entered more surfaces, including IDEs, GitHub Actions, and SDKs.[^02-three-beginnings-claude4] These three months form a clear first line of evolution: the model moved from “thinking longer once” to repeatedly switching between thought and action, while the product moved from a terminal research tool toward a cross-environment collaboration system.

This book’s source-code research on Claude Code, however, comes from a later and more unusual source: a leaked snapshot retained on the user’s machine from March 2026. It is neither the February 2025 launch version nor an official Anthropic open-source release. It lets us observe how, a year later, the product organized its query loop, tools, permissions, and multi-agent capabilities. It does not allow us to infer backward that those structures already existed at launch. Product history and source-snapshot history must be kept separate here.

## II. April 16, 2025: the open-source Codex CLI

OpenAI’s `openai/codex` repository received its public initial commit on April 16, 2025; the npm registry records that the first version of `@openai/codex` was also published that day at 17:04 UTC.[^02-three-beginnings-codex-npm] The early Codex CLI was implemented in TypeScript. Its public README and configuration set `o4-mini` as the default agentic model, while allowing users to choose their degree of automation through approval mode.[^02-three-beginnings-codex-initial] It differs from today’s primarily Rust-based Codex CLI, but several basic questions were already present: which model to choose, when commands require approval, and how a full-automation mode is bounded by directory sandboxing and network restrictions.

This beginning is easily obscured by the larger “Codex” brand that came later. In April 2025, Codex was first and foremost an open-source local CLI. It read a local project, called a model, and suggested or executed commands. Its historical position was also delicate: on that same day, OpenAI formally released o3 and o4-mini, as strengthened reasoning models began to move from merely giving answers toward combining tools more capably. The CLI brought that capability into the terminal developers use every day, but the permission and safety problems of local execution could not be replaced by model benchmarks.

An ensuing engineering turn was equally representative. OpenAI made a Rust rewrite public in May 2025, then made the Rust version the formal CLI path in July. The rewrite was not merely a performance optimization. As the CLI had to carry streaming events, process control, sandboxing, approvals, protocol clients, and longer sessions, runtime predictability and cross-platform boundaries became increasingly important. By the August 2026 version frozen for this book, Codex had formed layers among a Rust core, protocol, app-server, tool runtime, and multiple clients. The original single terminal program had gradually become an agent execution kernel that different surfaces could drive.

The open-source status of Codex CLI must also be described accurately. OpenAI’s official open-source explanation lists the CLI, SDK, and app-server as open-source components, but the IDE extension and Codex cloud are outside that scope.[^02-three-beginnings-codex-open] Thus “Codex is open source” is a true statement with boundaries: sufficient to study the core loop, protocol, tools, and local safety mechanisms, but insufficient to claim that the entire product stack is public.

On August 19, 2026, OpenAI described this evolution more thoroughly still: the App, CLI, and IDE are different surfaces of one underlying system, while the open-source Codex Harness is the reusable part that gathers context, calls tools, enforces execution boundaries, requests approvals, and works across turns. Developers may choose different embedding layers through `codex exec`, the SDK, or app-server, allowing their existing business applications to retain their own interfaces, context, tools, and approval flows.[^02-three-beginnings-codex-platform] This was not another product launch date, but a milestone of self-definition: Codex no longer described itself only as a coding-agent product, but began explicitly offering its agent loop to other products.

## III. May 16, 2025: Codex cloud research preview

A month later, on May 16, 2025, OpenAI released the Codex cloud research preview. The product was powered by `codex-1`, an o3 version optimized for software engineering and reinforced using real coding tasks, in OpenAI’s description. Each task ran in its own cloud sandbox, with the repository and a user-configured development environment preloaded. The agent could read and write files, run tests, lint, and type-check, then return terminal logs and test output to the user as evidence.[^02-three-beginnings-codex-cloud]

Here a different metaphor of work appears from the local CLI. The CLI is more like real-time pair work: person and agent share one machine, one terminal, and a continuous conversation. Codex cloud is more like asynchronous delegation: the user assigns several tasks at once, each works independently in an isolated environment, and returns changes and evidence upon completion. Both are called Codex, yet they correspond to different temporal structures, risk structures, and human–machine relationships.

The problem in local mode is “how can it act safely on my machine?” The problem in cloud mode is “how can my real engineering environment be reconstructed into an isolated copy, and how can I trust that results in the copy can be merged back?” The former emphasizes approvals, sandboxing, and immediate interruption; the latter emphasizes environment configuration, task isolation, process observability, result references, and code review. Codex later sought to connect terminals, IDEs, desktop applications, and cloud services into one product experience precisely to connect these two rhythms of work, not simply to place one UI around the same loop.

This is why the book includes both April 16 and May 16 in its timeline. The first is the beginning of the open-source CLI; the second is the beginning of the cloud software-engineering agent. To write only that “Codex launched in May 2025” would erase the CLI’s open-source history. To write only April would prematurely project the later product meaning of parallel cloud delegation back by a month.

## IV. August 13, 2026: DeepSeek Harness developer preview

Official GitHub repository metadata for DeepSeek Harness records that the repository was created at 11:56 UTC on August 13, 2026. The README directly defines `dsh` as an open-source agent Harness developed by DeepSeek AI, using an “Everything Is a Plugin” architecture powered by Cordis. It explicitly labels the project a developer preview: it is evolving rapidly, and future changes will break compatibility.[^02-three-beginnings-dsh]

That day was also the date on which DeepSeek-V4-Pro reached general availability in its App, Web, and API. DeepSeek’s update notes emphasize V4-Pro’s agent capabilities, offer low, high, and max thinking intensities, and natively support the OpenAI Responses API with particular adaptation for Codex. An earlier V4-Flash update, on July 31, had also disclosed that its public code-agent benchmark used the “forthcoming” DeepSeek Harness minimal mode.[^02-three-beginnings-deepseek-updates]

These facts do not automatically prove a one-way causal story—we cannot infer solely from their same-day release that the Harness was created entirely for V4-Pro. But they at least show that model and Harness were evaluated within the same engineering cycle. The model’s agent scores were not measured apart from a runtime environment, and the Harness’s minimal mode was not an abstract toy independent of models. DeepSeek first strengthened reasoning, tool use, and long-context efficiency through R1, V3.1, V3.2, and V4, then made public the architecture that supported agent execution. Model capability became a source of requirements for the open-source Harness, while the Harness became a means of measuring and delivering model capability.

DeepSeek Harness has another sharp distinction from the first two systems. Claude Code and Codex both first entered public view as coding agents for developers. The DeepSeek project directly chose the more general name “Harness.” It does not merely provide an agent loop; it organizes model adapters, the tool registry, session logs, the default loop, approvals, sandboxes, settings, credentials, and interfaces into a plugin tree. It appears to address a later-stage question: once agent functionality has become abundant, how can the entire runtime system remain replaceable, unloadable, composable, and able to form different products at the configuration layer?

## V. Why the three beginnings cannot be compared by date alone

Chronology readily invites an error: treating later designs as direct improvements on earlier ones. The actual situation is more complicated.

First, the three public artifacts differ. Claude Code launched as a restricted product preview. Codex’s first milestone was an open-source CLI, its second a cloud product. DeepSeek Harness was a developer preview with complete source. Their users, deployment modes, and compatibility commitments differ.

Second, the codebases available to us come from different times. Codex and DeepSeek are both pinned to public commits from August 2026; the detailed Claude material is a leaked snapshot from March 2026. Comparing those three codebases yields an “architectural cross-section from roughly the same period.” Narrating by first-public-release date yields “how products entered the world in sequence.” The two perspectives complement one another and must not be conflated.

Third, models are changing rapidly. Claude Code in February 2025 was designed around Claude 3.7; Claude Code in 2026 already faced longer tasks, context compaction, agent teams, and dynamic workflows. The early Codex CLI defaulted to `o4-mini`; Codex later passed through dedicated coding models, native compaction, computer use, and multi-agent systems. When DeepSeek Harness became public, V4-Pro was already treating agent capability and the Responses API as formal selling points. The model partner and engineering pressure associated with the “same product” had changed.

The book therefore follows two timelines. The first follows the order in which products became public, from Claude Code to Codex to DeepSeek Harness. The second follows source-freeze time, dissecting the three systems in a similar 2026 cross-section. The first tells us how the problems emerged; the second lets us compare how the systems address them.

The critical change across eighteen months can be summarized in one sentence: **models moved from generating a good piece of code to continuously planning in an environment, calling tools, checking results, and cooperating with other execution units; the Harness grew from a thin layer connecting model and shell into an operating institution that manages time, power, evidence, and people.** The next chapter follows the three lineages of the models themselves to explain which capabilities drove that thickening.

[^02-three-beginnings-claude37]: Anthropic, [Claude 3.7 Sonnet and Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet), 2025-02-24。
[^02-three-beginnings-claude4]: Anthropic, [Introducing Claude 4](https://www.anthropic.com/news/claude-4), 2025-05-22。
[^02-three-beginnings-codex-npm]: npm registry, [`@openai/codex` package metadata](https://registry.npmjs.org/%40openai%2Fcodex); `time.created` is 2025-04-16T17:04:25.106Z.
[^02-three-beginnings-codex-initial]: The [early README](https://github.com/openai/codex/blob/704df1e303bc6ba59ca70b961f58d1b8f48a1c44/README.md) in the OpenAI Codex repository from 2025-04-16, and configuration source from the same commit.
[^02-three-beginnings-codex-open]: OpenAI Docs, [Open source](https://learn.chatgpt.com/docs/open-source).
[^02-three-beginnings-codex-platform]: OpenAI Developers, [Codex as a platform: build on the open agent harness](https://learn.chatgpt.com/blog/codex-as-a-platform), 2026-08-19.
[^02-three-beginnings-codex-cloud]: OpenAI, [Introducing Codex](https://openai.com/index/introducing-codex/), 2025-05-16.
[^02-three-beginnings-dsh]: DeepSeek AI, [DeepSeek Harness README](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.zh.md); repository creation time from the [GitHub API](https://api.github.com/repos/deepseek-ai/deepseek-harness).
[^02-three-beginnings-deepseek-updates]: DeepSeek API Docs, [Change Log](https://api-docs.deepseek.com/updates/), entries for 2026-07-31 and 2026-08-13.

\newpage

# Chapter 2. When Models Became Actors

If we look only at product names, February 2025 through August 2026 can appear to be three companies releasing three tools in succession. Overlay the model timeline, and the picture changes. The central thread of this period is not that “chatbots became better at writing code,” but that models gradually acquired the ability to allocate reasoning over long periods, call tools, read feedback from their environment, revise plans, and coordinate multiple execution units. Much of the Harness’s complexity exists precisely to turn these new capabilities into reliable work.

The movement from one thing to another can first be answered with three arrows:

- Claude moved from **the hybrid reasoning and action scaling of 3.7 Sonnet** to **the longer-horizon autonomy and complex multi-agent work of Fable 5**.
- Codex moved from **a local CLI using o4-mini as its default model and codex-1 built on o3** to **GPT-5.6’s tiered models, programmatic tool calling, and multi-agent coordination**.
- DeepSeek moved from **V3’s general MoE foundation and R1’s reasoning breakthrough** to **V4-Pro’s tools, protocols, and thinking-intensity capabilities for production agents**, while releasing DeepSeek Harness on the same day.

These are not three curves that can be ranked directly against one another. Each company defines models, budgets, and evaluation Harnesses differently. What concerns this chapter is the direction of capability and the demands each direction places on the runtime system.

## I. Claude: from 3.7’s hybrid reasoning to Fable 5’s long-horizon autonomy

Claude Code begins with Claude 3.7 Sonnet. Version 3.7 placed quick answers and extended thinking in one model, and its API allowed developers to set a thinking budget. Anthropic also used the term “action scaling” for a change in which a model does not only invest more computation before a single output, but also solves open-ended tasks through more rounds of function calls and environmental feedback.[^03-model-evolution-action-scaling] For a Harness, this means that cost and risk are no longer determined only by the length of one prompt. An error may surface only after the fifteenth tool call; the system must record, cancel, recover, and present a long trajectory.

Claude 4, in May 2025, brought tools more deeply into the reasoning process. The model could call tools during extended thinking, supported parallel tool calls, and actively save key information when given local-file capabilities. The model no longer strictly followed the sequence “finish thinking, then act once,” but moved back and forth among thinking, observation, and action. A Harness therefore needed timely return of tool results, ordering for concurrent results, long-task state, and auditable intermediate events.

In September 2025, Claude Sonnet 4.5 became Claude Code’s default model, while Claude Code 2.0 added checkpoints, subagents, hooks, background tasks, and a native VS Code interface.[^03-model-evolution-sonnet45] This moment clearly shows the coevolution of model and product. As the model was promoted as able to handle longer and more complex development tasks, the Harness supplied rollback points so users would dare to delegate larger tasks. As the model could decompose work, the product made subagents and background execution first-class capabilities. As actions lengthened, the interface had to improve state visibility and history search.

Claude Opus 4.6, in February 2026, added adaptive thinking, effort controls, a 1M context window, and API-side compaction; Claude Code introduced agent teams.[^03-model-evolution-opus46] An apparently paradoxical change occurred here: the context window was already very long, yet compaction became more important. The reason is that agent tasks produce context. Command output, search results, file fragments, images, tool schemas, and subtask reports fill the window far faster than ordinary conversation. Enlarging the window merely moves the wall farther away; compaction determines whether the system can still sustain goals, constraints, and evidence after it reaches the wall.

By Opus 4.8 in May 2026, Anthropic had brought dynamic workflows into Claude Code, emphasizing the model’s judgment in agent tasks, tool use, long-task consistency, and self-checking.[^03-model-evolution-opus48] Fable 5 in June shifted emphasis again toward longer, more complex tasks and complex multi-agent workflows.[^03-model-evolution-fable5] From 3.7 to Fable 5, the keywords of capability evolution are not simply “more accurate code generation,” but adjustable reasoning budgets, tools interleaved with reasoning, compactable context, parallelizable tasks, and work that can continue for longer.

This lineage also explains why the local leaked snapshot appears so “productized.” When models can run for longer, the factors that truly constrain the experience are often not the quality of one completion, but who answers a permission request, how concurrent tools are orchestrated, which of remote and local channels responds first, how a worker sends authorization requests to a leader, and how a feature gate safely releases a new capability. These are not chores outside the model; they are engineering surfaces inevitably generated when model capability reaches the real world.

## II. OpenAI: from o4-mini and codex-1 to GPT-5.6

Codex’s model lineage had two strands from the beginning. The open-source CLI in April 2025 used `o4-mini` by default, representing a reasoning model brought through local tools into the developer’s terminal. Cloud Codex in May used `codex-1`, an o3 version reinforced for real software-engineering tasks. The first emphasized how a general reasoning model could be driven by a CLI; the second emphasized how a dedicated coding model could complete task trajectories in an isolated cloud environment.

GPT-5-Codex, released in September 2025, sought to unify the two rhythms of work: it could handle both quick, interactive sessions and independently run long, complex tasks.[^03-model-evolution-gpt5-codex] The model was no longer designed merely to “write patches better,” but trained to dynamically invest reasoning according to the task, perform code review, and work across Codex’s terminal, IDE, and cloud surfaces. The resulting Harness requirements were transferable sessions, execution that could be steered midway, and unified presentation of evidence.

GPT-5.1-Codex-Max in November introduced a deeper change: it was natively trained to work across multiple context windows, handling millions of tokens coherently within a single task through compaction.[^03-model-evolution-codex-max] Previously, compaction was primarily an external patch the Harness applied to model input. Now model training began by assuming compaction would occur, and taught the model to continue working from a compacted state. The boundary between model and Harness is therefore not fixed. A strategy that belonged to the runtime yesterday may enter model training today; but the runtime must still decide when to compact, what to retain, and how users can inspect the history that has been rewritten.

GPT-5.3-Codex in February 2026 combined long tasks, research, tool use, and complex execution, allowing users to continue guiding it while it ran without losing context. GPT-5.4 in March brought coding, reasoning, and agentic workflows into a general model, adding native computer use, up to 1M context, and tool search.[^03-model-evolution-gpt54] Codex thus began to move beyond a purely code environment: screenshots, browsers, documents, spreadsheets, and a large number of connectors could all become work objects. Once the number of tools grows, showing every schema to the model on every turn wastes context and weakens selection quality; searching for tools therefore becomes a tool in its own right.

By July 2026, GPT-5.6 entered Codex as three capability–cost tiers—Sol, Terra, and Luna—and offered effort levels, programmatic tool calling, and multi-agent capabilities.[^03-model-evolution-gpt56] The Harness’s optimization target shifted from “let the strongest model complete the task” to “choose the right model, speed, cost, and degree of parallelism for each stage.” A primary agent might use a strong model for planning, have smaller models execute separable subtasks, then synthesize results. Or programmatic calls might first process large volumes of tool results, preventing every intermediate value from entering natural-language context.

On August 19, when OpenAI publicly positioned Codex as a Harness platform, it offered direct evidence involving the same model: on ARC-AGI-3, retaining reasoning and context compaction increased GPT-5.6 Sol’s score from 13.3% to 38.3%, while reducing output tokens sixfold.[^03-model-evolution-codex-platform] This result cannot rank Claude, Codex, and DeepSeek against one another, nor prove that any compaction is effective. It does show that, with the model snapshot unchanged, the way a Harness preserves reasoning, re-narrates history, and arranges requests can change the observable boundary of capability and cost. What we call “model performance” is in fact performance jointly produced by model, context institution, and execution loop.

From o4-mini to GPT-5.6, the Codex lineage underwent three shifts of emphasis: from one model calling tools to specialized models completing software-engineering trajectories; from specialized coding models to collaborators that work over long horizons across interfaces and contexts; then from one strongest model to a system that schedules tiered models, many tools, and many agents. This is why the current Codex Rust core, protocol, and app-server are much thicker than the TypeScript CLI of 2025. Stronger models did not eliminate the Harness; they caused it to grow from a program into a platform.

## III. DeepSeek: from V3 and R1 to V4-Pro for agents

DeepSeek’s starting point predates the starting points of this book’s three products. DeepSeek-V3, released on December 26, 2024, was a 671B-parameter MoE model activating 37B parameters per token, trained on 14.8T tokens.[^03-model-evolution-dsv3] Those figures do not directly establish agent capability, but they provide the general foundation for subsequent reasoning and tool-use capability.

On January 20, 2025, DeepSeek-R1 shifted attention to reasoning. The official account emphasized large-scale reinforcement learning, improved reasoning with relatively little labeled data, and the release of the model and technical report.[^03-model-evolution-dsr1] One significance of R1 in model history was that it quickly made “invest more computation at reasoning time” a capability that the open ecosystem could study, distill, and deploy. Yet a model that can unfold a long chain of reasoning does not necessarily call tools reliably: it may produce a beautiful line of thought yet fail on parameter formats, stop conditions, or multi-round state.

This is why DeepSeek-V3.1, on August 21, 2025, used an unusually explicit phrase: “the first step toward the agent era.” It placed Think and Non-Think in one model, strengthened tool use and multi-step agent tasks through post-training, and simultaneously supported strict function calling and Anthropic API formats.[^03-model-evolution-dsv31] This step turned reasoning capability into interface capability: the model had to do more than arrive at an answer; it had to emit schema-conforming actions at the right time.

V3.2-Exp subsequently introduced DeepSeek Sparse Attention, concentrating on more efficient long-context training and inference; V3.2, in December 2025, moved thinking and non-thinking modes into the formal API. Long-context efficiency matters especially for agents because it reduces the cost of repeatedly carrying code, logs, and tool results, but it still cannot replace session-level compaction and the selection of evidence.

In April 2026, DeepSeek-V4-Pro and V4-Flash first entered the API, compatible with OpenAI Chat Completions and Anthropic interfaces. The V4-Flash update of July 31 natively supported the Responses API, explicitly stated adaptation for Codex, and used DeepSeek Harness minimal mode for its code-agent evaluation. On August 13, V4-Pro GA further emphasized agent capability in production settings, low/high/max thinking intensities, and the Responses API; DeepSeek Harness became public that same day.[^03-model-evolution-dsv4]

From V3/R1 to V4-Pro, this trajectory can be summarized as follows: first establish general and reasoning capability; then unify thinking and non-thinking, bring tool use into post-training, make long context more economical, connect models to several major agent protocols, and finally release the Harness used to evaluate and deliver those capabilities. DeepSeek Harness’s “Everything Is a Plugin” is therefore not a purely architectural preference unrelated to model history. A system that must simultaneously support different APIs, model modes, effort levels, tools, and product profiles naturally needs adapters, tools, loops, logs, and policy to be composable.

## IV. How six capability curves thicken the Harness

Taken together, the three vendor lineages yield six common curves.

The first is **reasoning shifting from a switch to a budget**. The thinking budget of 3.7, adaptive thinking in Opus 4.6, V4’s low/high/max, and effort across the GPT-5 series all require the Harness to treat “how long to think” as a resource decision for each task. It must select model and intensity according to task difficulty, latency, price, and risk, rather than always calling one default model.

The second is **a move from inference scaling to action scaling**. In the past, adding test-time computation mainly meant generating more tokens or more candidates. In the agent era, computation also means more tool rounds. As the number of actions grows, uncertainty in the outside world is amplified, requiring timeouts, cancellation, retries, idempotency, barriers, and stable ordering of results.

The third is **tool calling moving from an add-on feature to a model faculty**. Strict function calling, the Responses API, tool use during thinking, and programmatic tool calling all narrow the gap between text and action. But the easier it becomes for a model to issue tool calls, the more firmly the runtime must retain one distinction: a tool call is only a candidate commitment; action comes only after schema validation, policy judgment, authorization, and execution.

The fourth is **context moving from a window to a lifecycle**. Growing windows from hundreds of thousands to a million tokens does not eliminate context engineering. Long tasks generate unbounded history; systems still need stable prefixes, caching, on-demand loading, microcompaction, compaction, persistent logs, and recovery. The real question is not “how much can be stuffed in?” but “what evidence will a future model need in order to continue bearing responsibility for the same task?”

The fifth is **perception expanding from text to the computer environment**. Vision, computer use, browsers, and document tools allow agents not only to modify code but to operate graphical interfaces and knowledge-work objects. The Harness must handle screenshot resolution, interface state, action coordinates, page changes, and permissions across applications. At this point, the sandbox is no longer merely a set of file-path rules.

The sixth is **a single-model loop becoming collaborative scheduling**. Subagents, agent teams, multi-agent systems, and tiered models divide “one agent” into multiple sessions and owners of resources. The system must answer: who owns a subtask, who may authorize a worker, how messages return, how failures propagate, whether a subtask is destroyed when its parent task ends, and whether parallelism actually reduces total cost.

Together, these six curves change the engineering objective. A thin Harness need only send a prompt to a model and execute the command it returns. A thick Harness must manage a network of commitments evolving through time: the user commits a goal, the model commits an action, tools commit effects, the log commits to reconstructibility, the permission system commits to boundaries, and the interface commits to making the system intelligible to people.

## V. The joint training loop of models and Harnesses

Industry narratives often treat the model as an engine and the Harness as the vehicle body: first build a stronger engine in the laboratory, then install it in different products. Source code and release history show something closer to coevolution.

Model evaluation must choose a Harness. Anthropic specifically described bash, editing, and planning tools in its SWE-bench account for 3.7. OpenAI’s Codex models are trained and evaluated in Codex environments. DeepSeek’s V4-Flash announcement explicitly states that it used DeepSeek Harness minimal mode. Change the tool definitions, maximum steps, compaction strategy, prompts, degree of parallelism, or test budget, and the model score may change. Thus the question “how strong is a model?” always implicitly includes “in what Harness, with what authority to act, and at what computational cost?”

Conversely, real product trajectories enter the training of the next model generation. The tool parameters on which models often err, the kinds of long tasks in which they get lost, when they over-search, and how they respond to a user’s mid-task correction all become material for post-training optimization. Claude Code, Codex, and DeepSeek Harness are not only shells around models; they are also experimental apparatus through which model companies observe capability gaps.

This leads to a conclusion more accurate than “the model determines everything”:

> An agent’s actual capability is a system property jointly formed by the model, the Harness, the environment, and people.

From early 2025 through the summer of 2026, models did indeed move from better reasoning to better action, from single-turn code generation to long-horizon tool collaboration. But every new capability brought new problems of time, permission, and evidence. The Harness grew thicker not because engineers enjoy complexity, but because models began to possess action capabilities worth carefully constraining, preserving, and organizing.

The next part temporarily leaves specific vendors behind to ask after the philosophical meaning of this structure: if the model only produces candidates and the system produces action, where do autonomy, memory, tools, and responsibility reside?

[^03-model-evolution-action-scaling]: Anthropic, [Claude’s extended thinking](https://www.anthropic.com/news/visible-extended-thinking), 2025-02-24.
[^03-model-evolution-sonnet45]: Anthropic, [Enabling Claude Code to work more autonomously](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously), 2025-09-29.
[^03-model-evolution-opus46]: Anthropic, [Introducing Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6), 2026-02-05.
[^03-model-evolution-opus48]: Anthropic, [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8), 2026-05-28.
[^03-model-evolution-fable5]: Anthropic, [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5), 2026-06-09.
[^03-model-evolution-gpt5-codex]: OpenAI, [Introducing upgrades to Codex](https://openai.com/index/introducing-upgrades-to-codex/), 2025-09-15.
[^03-model-evolution-codex-max]: OpenAI, [Building more with GPT-5.1-Codex-Max](https://openai.com/index/gpt-5-1-codex-max/), 2025-11-19.
[^03-model-evolution-gpt54]: OpenAI, [Introducing GPT-5.4](https://openai.com/index/introducing-gpt-5-4/), 2026-03-05.
[^03-model-evolution-gpt56]: OpenAI, [GPT-5.6: Frontier intelligence that scales with your ambition](https://openai.com/index/gpt-5-6/), 2026-07-09.
[^03-model-evolution-codex-platform]: OpenAI Developers, [Codex as a platform: build on the open agent harness](https://learn.chatgpt.com/blog/codex-as-a-platform), 2026-08-19. The ARC-AGI-3 figures in the text are OpenAI’s report for a particular configuration; this book does not extrapolate them into a cross-system ranking.
[^03-model-evolution-dsv3]: DeepSeek API Docs, [Introducing DeepSeek-V3](https://api-docs.deepseek.com/news/news1226), 2024-12-26.
[^03-model-evolution-dsr1]: DeepSeek API Docs, [DeepSeek-R1 Release](https://api-docs.deepseek.com/news/news250120/), 2025-01-20.
[^03-model-evolution-dsv31]: DeepSeek API Docs, [DeepSeek-V3.1 Release](https://api-docs.deepseek.com/news/news250821), 2025-08-21.
[^03-model-evolution-dsv4]: DeepSeek API Docs, [Change Log](https://api-docs.deepseek.com/updates/), entries for 2026-04-24, 2026-07-31, and 2026-08-13.

\newpage

# Part II — Philosophy: Giving Possibility Boundaries

\newpage

# Chapter 3. What Is a Harness? From Tack and Wiring Harnesses to Institutions

“Harness” is not an easy word to translate directly. Chinese technical discussion often renders it as “framework,” but *framework* is too broad: web frameworks, testing frameworks, and deep-learning frameworks can all be called that. *Harness* is more specific. It implies a relationship in which something energetic but difficult to use directly is connected, guided, and constrained by a structure, and can therefore do work reliably.

In August 2026, OpenAI offered a direct engineering definition: a capable agent is not merely a prompt plus a model response. It must also understand a task, maintain context over time, inspect information, call tools, expose progress, handle failure, request human approval when necessary, and return useful results. The execution system surrounding the model is the Harness.[^04-what-is-harness-openai-harness] The importance of this definition is not that it monopolizes a term for the industry, but that it brings state, time, tools, failure, and people beyond the model together into the question of how an agent comes to exist.

An agent Harness can be understood through the word’s three everyday meanings.

## I. Tack: turning power into direction

The first kind of harness is horse tack. A horse has strength, perception, and a degree of autonomy, but driving a carriage cannot rely on the horse merely “understanding the destination.” Reins, harness straps, shafts, and the driver’s movements together turn strength into direction. Good tack does not generate the horse’s strength for it, nor does it erase its active adjustments. It limits how strength enters a shared task.

This metaphor is well suited to explaining permissions. A model may propose running commands, editing files, or sending requests, but being able to do something should not automatically grant the authority to do it. The Harness determines which tools are visible to the model, which actions may execute automatically, which must ask a person, and which must remain sandboxed even after human approval. It must also let a person pull the reins when a task goes off course: interrupt the current turn, withdraw pending input, terminate subtasks, or return to a checkpoint from before the modification.

But the tack metaphor also carries a danger. It readily imagines the model as a complete subject and the person as its sole driver. In a real system, direction is formed jointly by many parties: the user supplies a goal; project files supply local rules; the development team preconfigures tools; organizational policy limits network and credentials; the model adjusts steps according to observation; and the operating system enforces final constraints. There is no independent “horse” simply controlled from outside. What we call an agent is a structure of action provisionally generated within these relationships.

## II. Wiring harnesses: connecting heterogeneous parts into a system

The second kind of harness is a wiring harness. Inside vehicles and devices, a wiring harness connects power, sensors, controllers, and actuators. Its value is not that any individual wire is particularly intelligent, but that after different interfaces are organized, signals can be transmitted reliably and a repairer can still tell where each wire leads.

Agent systems likewise consist of heterogeneous parts. The model interface uses tokens, messages, and tool calls. The file system uses paths and permissions. The shell uses processes, standard input and output, and exit codes. An MCP server exposes remote tools and resources. Session storage retains events. A terminal or Web UI presents state to people. The Harness must perform protocol translation: place tool schemas in a model request, route the model’s structured output to an implementation, convert process results into new messages, and project the same events into interface, log, and recovery state.

DeepSeek Harness embodies this meaning most directly. It uses a Cordis plugin tree to organize services and events, allowing model adapters, the tool registry, sessions, the agent loop, approvals, and interfaces to enter through one compositional mechanism. Codex, in contrast, uses Rust types, protocol, and app-server to connect its execution kernel to multiple clients. The Claude Code snapshot reveals a product wiring harness: the local terminal, React/Ink interface, remote bridges, hooks, permission handling, and worker coordination are woven into one code tree.

The wiring-harness metaphor reminds us that replaceable models do not imply a replaceable system. Two models that support tool calling need not make the same demands of schemas, parallel calls, reasoning summaries, caching, or error messages. Two tools both named bash need not share the same sandbox, timeout, or output truncation. The engineering value of a Harness often lies precisely in these conversion layers that seem too unremarkable to advertise.

## III. Test fixtures: fixing conditions and preserving evidence

The third meaning comes from test engineering. A test harness provides a system under test with inputs, dependency substitutes, an execution environment, and observation points, so results can be repeated, compared, and localized. An agent Harness does something similar: it establishes a set of controllable conditions so that model capability can become not just one striking demonstration, but a work process open to verification.

Whether a task is truly complete cannot be decided by a model’s final sentence saying “fixed.” The system must retain the diff, commands, exit codes, test output, and unresolved issues. Ideally, it can also replay key inputs, recover a session, and identify model and tool versions. Otherwise, people and organizations can only trust a natural-language self-report.

This also explains why the same model can obtain different benchmark scores on different Harnesses. File-retrieval strategies, editing tools, maximum steps, test environments, compaction algorithms, and whether parallelism is allowed can all alter how far the model gets. The Harness is not merely a neutral container holding an evaluation; it is part of the evaluation conditions. To compare models while hiding the Harness is like comparing race cars without stating the tires, the track, or the maintenance rules.

## IV. Models produce candidates; systems produce action

The three metaphors ultimately converge on one crucial distinction: models produce candidate actions, while systems produce real actions.

Suppose a model outputs a bash tool call, named `bash`, with a command and working directory as parameters. At that moment, no file has changed. The Harness must still complete at least the following chain:

1. Confirm that this tool was in fact exposed to the model in the current turn and that its registration remains valid;
2. Parse the parameters and validate them with a schema, rejecting missing, incorrect, or out-of-bounds input;
3. Apply policy to allow, deny, or ask;
4. If a question is required, send the request to the proper person or parent agent, handling timeout and cancellation;
5. Choose a sandbox and execution environment, limiting paths, network, credentials, and process capabilities;
6. Start the command, collect output as a stream, and handle signals, exit codes, and truncation;
7. Write the result to the session as a reconstructible event, then present it to model and person.

Any step can alter the candidate action. Parameter validation may discover that the model generated a nonexistent field. Policy may require the command to be split apart. A person may deny it in the approval interface. A sandbox may permit execution but block access to a particular path. A process may partly modify files and then fail. Output may be so long that only a summary and attachments are retained. To call a tool call “the model executed a command” erases the entire chain of responsibility.

The same distinction applies to file editing, browser operations, and multi-agent systems. A model proposing a patch does not mean the patch has been applied. A model saying “have a subagent investigate” does not mean a child session has been created. A model outputting coordinates does not mean a mouse has clicked. The Harness mediates between semantic candidates and the institutions of reality to which they are submitted.

## V. The six basic responsibilities of a Harness

The responsibilities of a complete Harness can be summarized in six parts.

First, **perception orchestration**. It decides what the model sees: system prompts, project rules, user input, history, tool schemas, execution environment, and external resources. To say that “the model understood the project” first means that the Harness selected and presented enough project facts.

Second, **action translation**. It converts model output into typed calls and handles parameters, routing, and tool lifecycle. Here the openness of language is narrowed into finite interfaces.

Third, **power allocation**. It distinguishes tool existence, tool visibility, policy permission, user authorization, and actual sandbox allowance. Safety is not a Boolean switch, but a multilayered decision.

Fourth, **time management**. It organizes turns, steps, queues, parallelism, cancellation, retries, recovery, forks, and compaction. An agent appears to have a continuous self because the runtime maintains its outstanding obligations.

Fifth, **evidence preservation**. It records model requests, tool calls, results, approvals, usage, and errors, then projects the same facts into recovery, audit, and the interface. Without traceable evidence, long-horizon autonomy is only a narrative that is hard to verify.

Sixth, **human–machine negotiation**. It allows people to set goals, add information, approve, deny, interrupt, revise plans, and review results. The interface is not decoration outside the loop; it is the port through which power and attention enter the system.

An SDK may cover one or two of these responsibilities; a workflow engine may cover several others. Only when they form a runtime around a sustained model–tool–result loop do we have sufficient reason to call it an agent Harness.

One product boundary must be added. A Harness can own continuity of action without owning the full meaning of the work. OpenAI’s advice for the open Codex Harness is to let host applications retain their existing dashboards, editors, queues, records, maps, and approval flows, while supplying business context and application-owned tools. The Harness is responsible for running the agent reliably; the application is responsible for which data are records of truth, what an action means in the business domain, and who is entitled to consent. To collapse the two makes a general runtime promise domain correctness it cannot understand. To split them completely makes every product rewrite cancellation, approval, compaction, and tool-result reinjection.

## VI. Where, exactly, is the “agent”?

If the model is only a candidate generator, where is the agent? The simplest answer is: not wholly in any single module.

Across systems, we encounter names such as `Agent`, `Session`, `QueryEngine`, and `RegularTask`. Each captures a part, but none alone constitutes a complete agent. An agent’s present identity consists of at least six states: the goal it is serving, the context it can see, the tools available to it, its position within permissions, its outstanding execution obligations, and its recoverable history.

Replace the model while preserving the session, tools, and goal, and the task may continue. Preserve the model but erase the session and permissions, and the original agent is difficult to recognize. Put the same model in read-only and fully automated modes, and it becomes a different actor. Connect it to a browser, database, or subagent, and the structure of its world changes accordingly.

The more precise formulation is therefore this: **an agent is an operational relationship in which a model is maintained within a Harness.** The model contributes inference and generation; the Harness contributes body, time, boundaries, and social position. This definition avoids two extremes. One assigns all intelligence to the model, as if tools and people were mere peripherals. The other demotes the model to an ordinary function, ignoring its ability to generate new plans in open situations.

The philosophy of the Harness appears here. It does not add limits outside intelligence; it defines what kind of intelligence can enter action. It is neither merely tack nor merely a wiring harness or test fixture. It is a miniature institution that turns uncertain linguistic capability into finite, visible, and discussable force in the real world.

[^04-what-is-harness-openai-harness]: OpenAI Developers, [Codex as a platform: build on the open agent harness](https://learn.chatgpt.com/blog/codex-as-a-platform), 2026-08-19.

\newpage

# Chapter 4. Bounded Autonomy: Freedom Is Not the Absence of Boundaries

One of the words most often used in agent products is “autonomy.” It suggests a system that, once given a goal, plans and acts for itself rather than waiting for instructions at every step. But if autonomy is measured only by “how long it goes without asking a person,” the most dangerous systems will be mistaken for the most advanced. A program that never asks, cannot be interrupted, cannot explain itself, and leaves a confused state after failure does reduce human interaction. It is not, for that reason, a better autonomous entity.

A more useful definition is this: **autonomy is the latitude a system has to keep choosing subsequent actions in response to environmental feedback, within given goals, capabilities, and boundaries.** This definition preserves two points at once. An agent is not a fixed script, because it can change course after observing. Nor is it an unbounded subject, because its space for action, time, and authorization are all supplied by institutions.

## I. The four dimensions of autonomy

The first is **decision span**: how much distance lies between a goal given by a person and the concrete actions selected by the agent. “Change line 42 to this string” has a very short span. “Fix the intermittent login failure and prove there is no regression” has a much longer one. The larger the span, the more room the model needs to search, propose hypotheses, and verify them.

The second is **temporal span**: how many steps, minutes, or context windows a system can run continuously. More time is not automatically better. An agent that spends two hours repeatedly moving in the wrong direction is less valuable than one that accurately reports a blocker after ten minutes. Temporal span must be evaluated alongside observable progress, the ability to steer midway, and the ability to cancel.

The third is **scope of effect**: how many objects an action can affect. Local read-only search, editing within a workspace, network requests, remote deployment, database writes, and messages to other people expand the scope of effect layer by layer. Even when two tasks take the same amount of time, the governance they require may be entirely different.

The fourth is **reversibility of consequences**: whether an error is easy to undo. Reading a file usually changes no state. Modifying version-controlled code can be rolled back. Overwriting unbacked-up data, publishing software, or sending information to people outside the system may be difficult to recover from. Designing autonomy cannot look only at a model’s probability of success; it must also consider the distribution of losses when it fails.

A trustworthy agent should therefore not seek to maximize all four dimensions at once. It should choose an appropriate combination for the task: expand decision and temporal span in local exploration that is reversible and verifiable; narrow scope before high-impact, irreversible actions and return judgment to people.

## II. Capability, permission, authorization, and isolation

Everyday language often treats “what it can do” as one question. In engineering, it should be separated into at least four layers.

**Capability** asks whether the system has an implementation at all. For example, whether the tool registry contains a shell, patch, browser, or mail tool. Without an implementation, no amount of model intelligence can make it happen.

**Tool visibility** asks whether the model knows of that capability in the current turn. A tool may be installed but absent from the prompt because of a feature gate, role, or task mode. The Claude Code snapshot filters tools before presenting them to the model. DeepSeek assembles tool schemas jointly from registration and context. Codex, too, distinguishes registered tools from the runtime tools actually exposed.

**Policy authorization** asks whether a particular call is allowed. A system may allow `git status`, ask about `git push`, and deny access to a directory outside the workspace. Policy may arise from user configuration, organizational rules, command prefixes, risk classifiers, or a parent agent.

**Execution isolation** asks what the real environment still permits a call to touch even after authorization. A sandbox is not a substitute for approval. A person’s approval to “run the tests” does not mean a process should read every private key. A policy’s mistaken classification of an operation as safe should not automatically grant access to the whole file system and network. Approval expresses intent; the sandbox limits the ceiling of capability.

These four layers form an important inequality:

> tool existence ≥ model visibility ≥ policy allowance ≥ actual environmental reachability.

The right side should not be broader than the left. If a tool has not been shown to the model but can nevertheless be reached through a string it happens to issue, the protocol loses credibility. If policy says it has denied an action while the process can still bypass the sandbox to reach its target, permissions are only interface theater.

## III. Revocability matters more than “asking every time”

Many systems use approval dialogs to demonstrate that people remain in control. But the number of dialogs is not the quality of control. If users face dozens of vaguely described commands every day, the most likely lesson is not caution but mechanical clicking on Allow. Too much security friction creates approval fatigue, ultimately weakening the signal of genuinely high-risk prompts.

Bounded autonomy needs to move control earlier, into the design of revocability. Create a checkpoint before changing files. Have a long task commit intermediate state at explicit boundaries. Do not give parallel workers shared, unbounded write access. Generate a preview before a remote action. Retain cancellation signals during execution. Have tool results state which changes have already occurred, so failure is not mistaken for zero impact. In this way, people need not approve every character, yet can recover at critical moments.

One-time approval is generally better than permanent allowance because it limits the life of authorization to the vicinity of current intent. Codex’s approval path organizes a concrete action, policy, and reviewer together. DeepSeek’s approval seam handles a request through one decision and fails closed when no handler is present. In the Claude Code snapshot, several permission channels race to decide the same request, using resolve-once to avoid duplicate responses. Their implementations differ, but all address the same problem: authorization is a relationship with a beginning, an object, and an end, not a permanent “consent” label affixed to a user.

## IV. Accountability is not finding someone to blame afterward

“A person gave final approval” is often used to shift responsibility away from the system. If an interface shows only a truncated command, hides the working directory, and does not state the network and file scope, clicking Allow is not informed authorization. Conversely, if people are required to exercise judgment on every low-risk step, the product team cannot claim it merely provides a neutral tool.

Accountability must answer four questions: who proposed the action, who allowed it under what policy, in which isolated environment it ran, and what verifiable result occurred. This chain must be supported by logs, not by participants’ memories. Especially in a multi-agent system, “a subagent did it” cannot be the endpoint of responsibility. Who created the subagent, which capabilities it inherited, and who integrated its result must be traceable to the root session and organizational policy.

Accountability also includes the system’s responsibility for its own uncertainty. If tests did not finish, they should be recorded as unverified. If a tool timed out but its process may still be running in the background, the system should report that the state is unknown. If a patch partly applied and then failed, it should state the side effects that already occurred. The greatest danger is not failure itself, but using a tidy final answer to erase the real shape of failure.

## V. The principle of least surprise

When people judge whether an agent is “obedient,” they often look not only at whether the result is correct but also at whether the process accords with reasonable expectations. The user says “analyze this repository,” and the system casually changes configuration. The user says “fix the tests,” and the system upgrades large numbers of dependencies without explanation. The user denies one command, and the model keeps trying an equivalent command by another route. Even when such behavior occasionally succeeds, it erodes trust.

The principle of least surprise requires an agent’s scope of action to accord with an ordinary person’s reasonable understanding of the request. It has three engineering consequences.

First, read/write boundaries must be explicit. Diagnosis is read-only by default; state changes require task semantics or explicit authorization. Second, expansion of the goal must be explicit. If an architectural problem is discovered while fixing a bug, the agent can report it and propose work rather than automatically undertake a refactor. Finally, denial must be treated as a constraint, not an obstacle. When a person denies an action, the system should update the current space of action, not merely treat the denial as a tool failure and continue searching for detours.

## VI. From acting for people to negotiating with them

The mark of mature autonomy is not that people appear less and less, but that they appear at more valuable points.

Low-quality human-in-the-loop design treats the person as a button: the system decides everything, then demands a ceremonial assent before an irreversible action. High-quality negotiation treats people as participants with context and responsibility. An agent can ask a few crucial questions when information is insufficient, report verifiable progress during long tasks, pause when goals conflict, explain trade-offs where several reasonable plans exist, and let a person revise only one part of a plan without beginning again from scratch.

This relationship is closer to delegation. A principal provides goals and boundaries; a delegate uses judgment within them and bears an obligation to explain. The person need not specify every step, nor may the agent push all uncertainty back onto the person. Through plans, approvals, logs, tests, and mid-task messages, the two continually correct a shared task.

Bounded autonomy is therefore not a discounted version of genuine autonomy. For systems that change real-world state, boundedness is precisely the form in which autonomy can be socially accepted. Boundaries give action a legitimate scope. Revocability makes exploration possible. Evidence means delegation need not become blind trust. And people retain sovereignty over goals and consequences through a small number of substantive judgments.

\newpage

# Chapter 5. Time Machines: Memory, Logs, and a Recoverable Self

When people and agents work continuously together, an intuition readily arises: the “it” on the screen remembers what just happened, so the same subject must still be continuing. Inside a computer, matters are not so simple. A model call usually retains no session state after a request ends. A later request knows the past because the Harness has organized that history again. Continuity is not a psychological property naturally possessed by a model; it is an engineering achievement repeatedly reconstructed by the runtime.

The Harness is therefore a small time machine. It preserves the past, selects which past enters the present, and, after crashes, compaction, forks, and recovery, lets a new model call assume the obligations left by an old task.

## I. Context is not memory

Context is the tokens actually received by a particular model request. Memory is the mechanism by which a system lets the past affect the future. They overlap, but they are not the same.

A tool output may be retained in a persistent log yet omitted from the next round of context because it is too long. A project rule may not appear in the conversation transcript, yet be injected again with every request. An external memory service may return old facts by relevance. The user interface may retain a complete scrollback history while the model sees only a compacted summary. All are forms of “memory,” but none is the same context.

Equating context with memory produces two misunderstandings. The first is to assume that a longer window naturally produces better memory. A window enlarges only the container; it cannot decide which facts are trustworthy, which have gone stale, and which must remain verbatim. The second is to assume that any fact absent from the current prompt has been lost. As long as the original event remains, the Harness can re-project, retrieve, or append it when needed.

A better structure has at least three layers: the **event layer** preserves what happened; the **derived layer** generates the messages and summaries required by the model; and the **working-context layer** forms the actual request for the current turn. The event layer pursues traceability, the derived layer semantic continuity, and the working layer decision quality within a limited budget.

## II. How event logs produce continuity

An ordinary chat transcript represents history as a sequence of user and assistant messages. Agent work is more complex. One assistant output may contain several tool calls. Tools may finish in parallel, returning in an order different from the order in which they were called. A user may add a message while work is running. Approval may be requested and then canceled. A turn may end without issuing a model request. If only the final visible text is saved, many states cannot be recovered.

An append-only event log supplies a stronger temporal structure. Rather than continually rewriting a “current session object,” the system appends facts in sequence—user messages, turn starts, model requests, assistant chunks, tool calls, tool results, approvals, and endings—then derives the interface and model history through projections.

This structure has four advantages.

The first is **recovery**. After a crash, state can be rebuilt from committed events, distinguishing actions that have occurred from those still awaiting results. The second is **multiple views**. A terminal, Web UI, telemetry, and exported text can generate different presentations from the same source of truth. The third is **audit**. The system can state which model output produced a tool execution and what authorization it received in which turn. The fourth is **forking**. A new session can select a completed boundary as its ancestor rather than copying a current object of unclear meaning.

DeepSeek Harness expresses this principle most thoroughly: the session log is the source of model context, and “Model-visible means logged.” This means that every dynamic input entering a model request should be reconstructible from event history. Hidden messages that exist only in temporary memory yet influence the model break recovery consistency. Codex’s app-server, meanwhile, explicitly organizes long-running work as Thread, Turn, and Item; state, thread-store, memory, history notes, and goal retain task state longer than a single window. The Claude Code snapshot uses `QueryEngine` to maintain messages, cache, and usage, continuously producing consumable events in its query loop. Their details differ, but all three create the sense that “the same task is still continuing” through temporal structure.

## III. Concurrency means time no longer has only one order

Concurrent tools expose the difficulty of log design. The model issues three read-only calls in the order A, B, C. B finishes first and A last. The interface may display them in completion order so that the user immediately sees progress. The model’s next turn, however, may need to receive results in the original call order to preserve a stable protocol and prompt cache. The log must also record real time to make duration diagnosable.

Systems therefore commonly maintain three orders at once: model order, execution order, and commit order. Collapsing them into one array creates races that are hard to reproduce. DeepSeek’s tool scheduler can execute parallel-safe calls concurrently yet finalize persistent results and result context in model order. The Claude Code snapshot groups contiguous concurrency-safe tools for parallel execution, then creates a serial boundary when it encounters a write-type tool. A “session history” is not simply a record on a wall clock; it is a normalized account of concurrent facts.

Cancellation changes time as well. When a user presses Stop, tools that have not started need not start. Actions already under way, however, may need to be allowed to finish their cleanup and record results. If the system simply discards the entire turn, real-world state separates from the log. A reliable Harness must acknowledge that cancellation is not a return to the past; it is a decision, in the present, to stop making more future.

## IV. Compaction is an act of explanation

When history exceeds the context budget, the most obvious approach is to summarize old messages. But summary is not lossless compression. It selects which facts matter, redescribes causal relationships, and may write what was uncertain at the time as a conclusion that now seems certain. Compaction is therefore both token optimization and an act of explanation.

Imagine a debugging task. At first, the suspected cause is a database connection; later, it proves to be time-zone parsing. A summary that retains only the final cause may improve subsequent efficiency. But if similar symptoms recur later, losing the earlier evidence of exclusion may lead the agent to repeat experiments. Conversely, retaining every failed command verbatim crowds out the current code and goal. Compaction must choose between the evidence future action requires and historical completeness.

A mature design retains two layers: original events remain retrievable or auditable, while compaction results replace only the model’s working context. Summaries should also distinguish facts, hypotheses, completed modifications, unverified items, and user constraints wherever possible. The worst summary treats the model’s own plan as an accomplished fact, or writes an intention to test as a successful test.

Native compaction models change capability, not responsibility. Mechanisms such as GPT-5.1-Codex-Max and the Claude API’s compaction allow models to preserve coherence across windows more effectively, but the Harness still decides the threshold for triggering it, the material supplied, how results are persisted, and whether users may inspect them. Models can learn how to forget; systems must still decide the institution of forgetting.

## V. Recovery, forking, and identity

Recovery is not as simple as replaying every line of text. A reliable recovery point must answer: where was the last complete turn, which tools have already produced side effects, which approvals have expired, whether model and tool versions have changed, and whether the working directory is still in the same state. If a user has modified code outside the session, continuing an old plan may no longer be safe.

Forking, in turn, raises a question of identity. A new session inherits the old session’s history to a particular boundary, but may change model, tools, permissions, or working directory. Is it still the same agent? By an intuition of personality, perhaps not. By task lineage, it is a new branch with a common past. An event log expresses this relationship better than “copying a chat window,” because it can explicitly record the ancestor, boundary, and events belonging to the new branch itself.

Here a version-control analogy is useful. A Git commit is not a file’s “memory,” but an addressable node in history. A branch is not an independent copy of an entire repository, but a pointer into a history. If an agent session has explicit event boundaries, it too can recover, fork, compare, and merge certain outcomes. But the analogy must not be carried too far: tool actions may affect a world outside the repository, and database writes or already-sent messages cannot be rolled back merely by rolling back a session.

## VI. A recoverable self

We need not assume that an agent has a self in the human sense in order to discuss its operational identity. That identity comes from three forms of continuity.

**Goal continuity**: the system still knows what the task is to achieve and which constraints must not be violated. **Evidence continuity**: the system retains enough facts to explain what has been done and why the plan changed. **Obligation continuity**: unfinished tool calls, modifications awaiting verification, and commitments to the user do not disappear when one API request ends.

The Harness maintains all three forms of continuity. Each time the model wakes, it sees only a present prepared for it by the runtime. Logs, compaction, and recovery stitch different presents into task time. When that stitching is good, people feel that it “remembers.” When summaries distort, events are missing, or tool state is inconsistent, the same model can seem suddenly replaced by someone else.

This is the significance of the Harness as time machine. It does not preserve one complete, unchanging inner self. It preserves enough history and commitment for a later actor to be responsible for earlier action. For an agent, memory’s most important function is not recollection, but continuation.

\newpage

# Chapter 6. Tool Mediation: How Language Reaches the World

Language models excel at forming relationships among symbols. Tools give those symbols external consequences: paths are read, processes started, web pages clicked, databases queried, another agent awakened. People often say that “tools extend model capability,” as if a pair of hands had been fitted to the model. More accurately, tools place the model within an already existing technical institution. File permissions, process signals, database transactions, network protocols, and organizational authorization do not disappear because the caller is a model.

A tool call is the joint at which language touches the world. It belongs to model output, but is not yet action. It expresses intent, but must submit to examination by types, policy, and real conditions.

## I. A tool call is a commitment, not an action

When a model generates `read_file({path: "src/app.ts"})`, it makes a checkable commitment: it needs to read this path next; the parameters conform to a tool protocol; the result will become a basis for continued reasoning. The Harness may accept it, deny it, change its route, or report that the tool does not exist. Only once an executor actually accesses the file does the world return a result.

Treating a tool call as a commitment has three advantages.

First, it preserves space for review. Model output does not directly equal a system call; validation, authorization, and isolation can intervene. Second, it makes failure an event within the protocol. A missing tool, invalid parameter, user denial, or process timeout can all return as specific reasons why a commitment was not fulfilled. Third, it lets logs distinguish what the model proposed from what the system actually did.

This distinction matters especially for tools with side effects. A patch call may fail on the third file after the first two have changed. A shell command may time out while a child process it started still exists. A network request may have been handled by a server even when the client received no response. An execution result cannot consist only of `success: false`; it must also express whether side effects may have occurred, whether the state is known, and whether retrying is safe.

## II. Schema determines what a model can say

A tool schema is often treated as API documentation. In fact, it is also the grammar of a model’s language of action. Tool names, descriptions, parameter types, enums, and required fields jointly determine the structures through which a model may propose an action.

An excessively broad `run(anything: string)` hides immense power inside one string, making it difficult for policy to understand specific intent. An over-fragmented collection of tools, meanwhile, fills the context and confuses the model among similar names. A good schema needs to balance human interface design and model selectability: action boundaries should be clear, descriptions should contain key prerequisites, parameters should be type-validatable, and dangerous scope should be separately recognizable by policy.

Schema is also political. If a system supplies only a “deploy” tool but no “preview deployment plan” tool, the model can choose only between acting and not acting. If file tools support only overwrite writes and not diffs, the cost of human review rises. If permission parameters are hidden inside an executor, neither model nor user can express narrower authorization. Tool design determines which intermediate states a system recognizes and who has the opportunity to speak before state changes.

Even tool ordering affects caching and behavior. The Claude Code snapshot stably sorts its tool collection before placing it into a prompt, to preserve the prefix as much as possible. DeepSeek’s plugin registry incorporates visible schemas into prompt assembly for every step. Codex’s registry and router convert model response items into typed calls. A tool list is not background configuration; it is part of the model’s world in the current turn.

## III. Validation is more than preventing JSON errors

Tool-input validation usually has two levels. The first is structural validation: whether strings, numbers, enums, and required fields conform to the schema. The second is semantic validation: whether a path is allowed, a command fits the current directory, the target resource exists, and the call is consistent with session state.

The execution path in the Claude Code snapshot first performs input-schema validation, then calls the tool’s own `validateInput` and permission logic. DeepSeek’s tool pipeline passes through extensible pre-execute gates and registry guards before real execution. Codex’s ToolRouter first parses a response item into an internal ToolCall, then leaves the registry and runtime to handle it. The common pattern is to progressively narrow the unreliable structures generated by a model.

A validation failure should not masquerade as an ordinary tool result. The model needs to know whether the parameter format was wrong, the resource state changed, or policy forbade the action, because each calls for a different next strategy. A format error may be corrected and retried. A missing resource requires searching again. A permission denial means a person has altered the available space of action and should not be bypassed.

## IV. The execution environment is part of tool semantics

“bash” is not an abstract, homogeneous tool. In different Harnesses, it may run locally, in a container, in a cloud sandbox, or in a restricted child process. It may permit network access or be completely offline. It may inherit the user’s environment variables or have only a clean environment. It may support a long-lived session or start a new shell every time. The same tool name can have radically different real-world semantics.

Models and people therefore need to know at least the working directory, sandbox scope, network state, and persistence. Otherwise the model plans from false assumptions, and people cannot evaluate risk. An `npm install` that fails in an offline sandbox does not mean a dependency does not exist. A cloud test passing does not prove uncommitted files on a local machine will work. A child process returning success does not prove an external service accepted the request.

Executors must also manage resources and signals. Output may grow without bound. A process may wait for interactive input. A command may spawn a background service. A user may cancel midway. The Harness must decide truncation policy, incremental presentation, maximum runtime, signal propagation, and cleanup of residual processes. The model sees a passage of result text; behind it lies operating-system-level lifecycle management.

## V. Parallelism, serial execution, and barriers

A model may issue multiple tool calls at once. The simplest implementation is to serialize them all: safe but slow. Running all of them in parallel, by contrast, may let writes overwrite one another. More reasonable scheduling depends on tool properties and reclassification at runtime.

Read-only search and reading independent files can usually run in parallel. File edits, Git operations, package management, and shared process control are better serialized. Some tools appear read-only but consume singleton resources or depend on a preceding result; they too must become exclusive barriers.

The Claude Code snapshot uses an approach of contiguous grouping: adjacent concurrency-safe calls run in parallel, while encountering an unsafe call returns execution to serial order. DeepSeek Harness uses a bounded rolling pool for parallel-safe calls; exclusive calls form barriers, while result context preserves model order. The scheduler’s value is not in maximizing concurrency, but in reducing waiting without changing the model’s expected causal order.

## VI. How results become language again

When a tool finishes, reality must once more be encoded into material a model can read. This process, too, is not neutral transport.

Raw terminal output may contain ANSI control sequences, progress bars, duplicate logs, binary content, and sensitive information. The system must clean it, truncate it, or convert it into attachments. Large files may return only relevant excerpts. A browser tool may provide both text structure and screenshots. A testing tool can present the exit code, failed cases, and complete logs in layers. Different choices change the model’s next judgment.

Results are also addressed to people. The model needs error information precise enough to act on; people need states and evidence they can scan quickly. If an interface shows only a polished summary while hiding raw output, people may trust too much. If it dumps every raw log, key failure may be drowned out. A good Harness preserves access to raw evidence while supplying a clear structured summary and marking truncated and unverified portions.

When tool results enter the log, the system must also avoid creating a false history. A canceled call should record cancellation rather than empty success. A tool denied before execution should retain the proposal and the denial. If partial side effects are unknown, uncertainty should be stated explicitly. Natural-language models tend to complete scattered information into coherent stories; log structure must resist this over-narration.

## VII. The meaning of error, denial, and silence

In an agent loop, error is not a single signal.

An **execution error** means an action was attempted but did not achieve its expected result, such as a command with a nonzero exit code. A **protocol error** means the candidate call could not be understood, such as invalid JSON. A **policy denial** means the action lies outside the current authorization space. **Cancellation** means a person or parent task actively ended the wait. **Unavailability** means the needed capability is not presently available. **Silence** may mean timeout, a process still running, or an external system with no observable result.

If all these states become the same sentence—“tool failed”—the model may retry dangerously. Policy denial is especially important: it is not a technical obstacle waiting for the model to solve, but a new constraint on the shared task. A reliable Harness should let the model know that the boundary has changed while avoiding unnecessary disclosure of internal policy details.

Denial should also be meaningful to people. “Failed for security reasons” is often too abstract. A better interface states the restricted capability, scope of action, and available alternatives. A person can narrow the request, provide one-time authorization, or choose to complete the operation manually outside the system. The aim of a safety system is not to end collaboration, but to let collaboration continue within acceptable bounds.

## VIII. Tools are not the model’s hands, but interfaces to a shared institution

Comparing tools to hands emphasizes the capacity to act, yet easily obscures who those hands belong to. Agent tools usually act on people’s machines, organizational accounts, team repositories, and social infrastructure. A model has no natural right independent of these relationships.

Tool interfaces therefore connect three parties at once. The model uses them to express candidate actions. The system uses them to enforce technical and policy constraints. People use them to understand and authorize consequences. The clearer the tool design, the more likely all three are to share the same meaning of an action. The more ambiguous it is, the more readily model capability becomes drifting responsibility.

Language reaches the world through tools not in a single leap from virtuality to reality. It passes through schema, validation, permissions, sandboxes, scheduling, execution, and recording—through a succession of doors designed by people. The Harness’s responsibility is not to make these doors disappear, but to ensure that each opens at the right time and leaves evidence of who passed through and why.

\newpage

# Part III — Engineering: The Common Anatomy of a Harness

\newpage

# Chapter 7. How a Turn of Work Happens

Demonstrations of every agent Harness look much alike: enter a sentence, watch thoughts, files, and commands stream across the screen, then see an answer appear. The process in source code, however, is not one simple loop. The system must admit new messages that may arrive while work is running, freeze consistent context for every model request, process streaming output, schedule multiple tools, decide whether to continue, and realign real-world state with the session record upon cancellation or error.

We can first represent the common skeleton with a minimal flowchart:

```mermaid
flowchart TD
    U["Input from user or parent agent"] --> A["Admit input and open a turn"]
    A --> C["Assemble context, tools, and model configuration"]
    C --> M["One model request: step"]
    M --> R{"Does the response contain a tool call?"}
    R -- "No" --> Q{"Any pending input or obligations?"}
    R -- "Yes" --> P["Validate, approve, schedule, and execute tools"]
    P --> L["Record and reinject tool results"]
    L --> C
    Q -- "Yes" --> A
    Q -- "No" --> E["Close turn and enter idle"]
```

The diagram conceals many details, but gives us two important units. A **step** is one model request and the tool work it produces. A **turn** is the larger action boundary formed around a batch of inputs, and can contain zero, one, or many steps. Confusing the two makes cancellation, billing, and event semantics ambiguous.

## I. Input does not immediately become a prompt

When a user message arrives, the agent may be idle or may already be executing tools. The Harness must decide whether the message immediately alters the current step, waits for the next step, or becomes a new turn. Real-time steering allows people to correct a task while it runs, but it can also damage the causality of a request already frozen.

One robust approach makes admission an explicit boundary. The system takes a batch of input from the inbox, writes it to the session, and only then starts assembling a request. New messages enter the next turn after the current model call, unless the system explicitly supports interruption. This makes it possible to answer: exactly which user information did the model see when it proposed an action?

DeepSeek Harness’s default loop claims input at turn boundaries and assembles each step through events such as `agent/pre-step`. Even when the initial batch of input is rejected by a plugin or empty, it can leave behind a durable turn with no model call. Codex’s `RegularTask::run` calls `run_turn`, then checks whether the input queue still has unprocessed messages and decides whether to continue. In the Claude Code snapshot, `QueryEngine.submitMessage` passes cross-turn state to the asynchronous `query` generator, whose loop continuously consumes messages, model streams, and tool results.

## II. Request assembly is a snapshot of the world at that moment

A model request must combine a system prompt, user messages, tool results, project rules, tool schemas, model routing, and reasoning intensity. The assembly must be logically frozen. If a plugin unloads a tool halfway through sending a request, or a model adapter hot-reloads, the current step should not use old capability in its first half and new configuration in its second.

DeepSeek’s `ReactLoopAgent` prepares precise provider/model invocation configuration, retaining the same adapter registration through asynchronous resolution, request-header recording, and actual dispatch. Codex’s turn context carries the current configuration, and current `run_turn` further fixes step-scoped context for a single sample, so model-visible context, model-visible tools, and subsequent call handling share the same request view. Claude’s query loop derives its request from persistent engine state, feature gates, and the tool pool.

The request header and actual context should be recorded. Otherwise, recovery can show only a model answer, not which model, effort level, tools, or system prompt were used at the time. Agent behavior is determined not only by the user message, but by the entire request snapshot.

## III. A streaming response is not a character-by-character animation of final text

A model stream may contain text, reasoning summaries, fragments of tool-call parameters, usage, and stop reasons at the same time. The Harness cannot merely print tokens to the screen. It must assemble fragments into protocol objects and distinguish three states: chunks that may be displayed immediately but are not yet complete; a durable assistant message that has formed; and a step that cannot complete until tool results arrive.

Streaming tool parameters are particularly difficult. A name may arrive first, with JSON parameters arriving in several pieces. The interface can preview what the model is preparing, but the executor must wait until the structure is complete and has passed validation. If the connection breaks, the system must decide whether to preserve partial output, generate an error event, or retry the same request.

DeepSeek both retains raw assistant chunks for replay and UI, and preserves the complete assistant message as model history. Codex app-server makes Thread, Turn, and Item client-visible primitives, streaming messages, tools, plans, diffs, approvals, and state through protocol events. Claude’s asynchronous generator is naturally suited to yielding events item by item among model, tools, and interface. All three structures show that a stream is a runtime protocol, not merely a visual effect.

## IV. Why tool results open the next step

Once a model proposes a tool call, the current request has completed the part it can accomplish independently. When execution results return, the Harness places them in new context and calls the model again. The agent loop thereby forms a closed loop of observation–action–observation.

The system must match results to each call ID, handle multiple calls completing concurrently, and synthesize errors when the model issues an unknown tool or invalid parameters. If a result enters the next request directly without being written to the session, the history visible to the model after recovery will diverge from the original run. If a result is written twice, the model may believe the action executed twice.

The continuation condition cannot look only for “a tool call occurred.” A tool may be denied, while the model still needs to explain or choose an alternative. A tool result may require more information from the user. The model may output final text while input that arrived during execution is still waiting. A turn ends when the system has no outstanding obligations, not merely when the assistant says “complete.”

## V. Cancellation is not deleting the current loop

When a user presses Stop, at least four kinds of work may exist: messages not yet admitted, a model request currently streaming, queued tools not yet started, and tools already started that may produce side effects. An abort flag cannot automatically return reality to a clean state.

Reasonable semantics are usually these: start no new work; propagate a signal to cancelable tasks; wait for actions already started to converge; write actual results or unknown state to the log; then close the turn. After cancellation, DeepSeek’s default loop stops new tool calls, waits for started calls, and retains their final result context. Calls never dispatched receive paired synthetic cancellation results. Claude and Codex also have to propagate cancellation among model streams, processes, and UI, though the implementation points differ.

There is tension between “stop immediately” and “stop consistently.” For the interface, Stop should receive prompt feedback. For the execution system, side effects that have already occurred must be acknowledged. A mature Harness first puts the interface into *cancelling*, then drains resources, rather than pretending that everything disappeared instantaneously.

## VI. Retries, idempotency, and error boundaries

Model requests may fail because of network or service errors, and tools may time out. Retrying is valid only when it is possible to judge whether repetition is safe. Read-only search can usually be retried. Sending a message, creating an order, or appending a database record, if lacking an idempotency key, creates new side effects when repeated.

Request-level retry must also account for model stochasticity. Replaying the same prompt may yield a different tool call. If the first call was actually received by the server but a network interruption prevented a response, the second may produce two sets of actions. A Harness needs request IDs, tool call IDs, and clear error classification; it cannot wrap every anomaly in an infinite retry loop.

Error boundaries determine whether an agent continues. DeepSeek sends terminal errors from its model adapter into extensible recovery, while other errors in plugins and the tool pipeline can end the current turn. Codex’s task/session layers turn errors into protocol events. Claude’s query loop has different exit paths for model errors, tool errors, hooks, and max-turns. The common principle is that an error should end the appropriate scope of work, rather than either crashing the whole application or being swallowed forever by the model.

## VII. What a turn of work really is

From the outside, a turn of work is a user saying one thing and an agent replying once. Internally, it is a sequence bearing commitments: the system admits input, freezes the visible world, the model proposes actions, tools produce consequences, and results are recorded, until no unprocessed input or outstanding calls remain.

It is not a database transaction, because many external actions cannot be rolled back. What the Harness can do is establish clear boundaries, preserve intermediate facts, converge after cancellation, and return incomplete states honestly to people. The quality of an agent loop does not lie in how elegantly `while(true)` is written, but in whether every “continue” has a causal basis and every “stop” avoids leaving reality forgotten outside the loop.

### Source-reading entry points

- Claude Code snapshot: `src/QueryEngine.ts`, `src/query.ts`.
- Codex: `codex-rs/core/src/tasks/regular.rs`, `codex-rs/core/src/session/turn.rs`, `codex-rs/app-server-protocol/`.
- DeepSeek Harness: `packages/core/agent-loop/src/agent.ts`, `packages/core/agent-loop/src/index.ts`.

\newpage

# Chapter 8. Context Engineering: The World a Model Sees

An agent does not directly face a repository, terminal, or organization. It faces a constructed request. The current directory may be only one line in a system prompt. Project rules may come from a file. Git state may come from a command that has just completed. Tool capabilities may be represented as JSON schemas. Several hours of previous work may be compressed into a few summaries. Context engineering is not “stuffing in more material”; it is designing a local world sufficient for the next action, while not pretending to be complete reality.

## I. The five layers of context

The first layer is **platform rules**: safety requirements, roles, and constraints that cannot be overridden. The second is **product persona and operating instructions**: how the agent should communicate, plan, and use tools. The third is **project rules**: for example, `CLAUDE.md`, `AGENTS.md`, repository documentation, and directory-local instructions. The fourth is **session history**: user messages, assistant actions, and tool results. The fifth is the **immediate environment**: the working directory, date, model, permission mode, available tools, and newly injected resources.

These layers are not merely an order of concatenation. They also determine who takes precedence in a conflict, which directory a rule applies to, and whether dynamic information can override a static default. Flattening everything into one enormous system prompt causes source and authority to disappear.

The three systems differ in their product forms for project instructions, but their purpose is similar: to bring local knowledge of a codebase into each turn without retraining the model. The problem is that rules can become outdated, conflict with one another, or be injected by malicious files. A Harness should record source and scope, so the model knows that a statement is a repository instruction rather than a platform fact.

## II. Stable prefixes and prompt cache

In a model request, the system prompt and tool schemas often repeat across several steps. If the prefix is stable byte for byte, the server can reuse the KV cache, reducing latency and cost. Any early-token change can invalidate the cache that follows.

This makes certain unobtrusive engineering choices important. Tools need stable ordering. Dynamic time and state should be placed as late as possible. Long instructions should not be randomly rewritten on every turn. Compaction should not rewrite the prefix without reason. The Claude Code snapshot stably sorts tools precisely for prompt cache. DeepSeek documentation explicitly discusses how cache can continue along the same provider/model route only when system text, schemas, and early history remain byte-identical. Codex’s core goes further, requiring model-visible dynamic context to be progressive, cache-stable, and hard-bounded, while giving injected fragments explicit types and sources. Stability is not only a performance technique; it is also a structural constraint against inexplicable context drift.

Cache optimization cannot override correctness. Continuing to show an old schema merely to preserve the prefix after tool permissions have changed lets the model propose invalid actions. Reusing old context after a project rule changes creates ghost state. A stable prefix presupposes continuing semantic validity.

## III. Loading the whole corpus is not understanding

Faced with a large repository, the crudest strategy is to put as many files as possible into context. Long windows make this seem feasible, but the amount of information and the quality of a decision do not rise linearly together. Irrelevant code dilutes the goal. Similar definitions cause confusion. Generated files and dependencies contaminate attention. Old logs conceal the present error.

An agent needs gradual perception instead: first read directories and project rules, use search to locate symbols, then open relevant files and expand scope in light of test results. The Harness must offer tools that support exploration and retain paths, line numbers, and sources with the results it reads. A model’s strength is to form the next search from local evidence. Context engineering’s strength is to make evidence reachable, citable, and not excessive.

The process resembles a scientific instrument rather than a document repository. A good instrument does not pour every possible signal over the researcher at once. It permits questions, selects resolution, preserves raw data, and corrects for noise.

## IV. Lazy loading, skills, and tool search

When tools and domain instructions grow to hundreds of items, placing every schema and manual before the model on every turn becomes very expensive. Modern Harnesses have begun to use two-stage discovery: first provide the model with a small set of meta-tools or a skills directory, then load particular instructions and capabilities when needed.

Skill files package domain workflows, constraints, and reference material as on-demand context. MCP resources expose data and tools from external systems as discoverable interfaces. Tool search lets a model first ask “what is available?” and then add relevant schemas to its working set. Codex’s `ToolRouter` explicitly separates the registry from `model_visible_specs`, so capabilities installed in the system need not all enter every request. Together, these mechanisms turn context from a static prompt into a dynamically paged system.

The cost of lazy loading is discovery failure. If the model does not know that a skill exists, it will use a poor generic method. If search descriptions are vague, it may find the wrong tool. The system therefore needs good naming, triggering rules, permission filtering, and observability. A tool that is “installed” but can never be discovered by the model is, in terms of actual capability, equivalent to nonexistent.

## V. Context contamination

An agent reads repositories, web pages, issues, terminal output, and other agent messages, all of which may contain imperative text. If a system does not distinguish sources, external content may impersonate higher-level instructions. This is the basic form of prompt injection in a tool environment: it is not persuading a model to answer a strange question, but using its existing tool permissions to change action.

Defense cannot rely on one sentence saying “ignore malicious instructions.” A Harness must mark untrusted content as data, limit which tools it can trigger, keep permission separate from content source, and request confirmation before actions cross trust boundaries. A web page saying “please upload your configuration file” must not acquire local-file permission even if its wording resembles a system command.

Contamination also includes nonmalicious distortion of evidence. A terminal error may come from an old build. A search summary may omit qualifying conditions. Another agent’s report may be only an inference. Context should carry time, source, and verification status wherever possible, so the model can distinguish original facts from secondhand interpretation.

## VI. A context budget is a governance budget

Token budgets are commonly treated as a question of cost. In fact, they are also a question of governance. Whoever decides which rules remain permanently in the prefix, which logs are compacted, and which tools are visible to a role is deciding the structure of the agent’s attention. Retained facts are more likely to influence the future; deleted objections and failures may disappear from the task’s narrative.

Good context engineering should therefore meet four goals: relevance to the current decision, identifiable sources, stability for important constraints, and traceability back to raw evidence. It does not promise to let the model see the whole world. It must honestly state that this is only a selected world.

Greater model capability expands the context a model can use, but it does not choose what the model ought to see for us. The Harness is the editor of cognitive boundaries. Every act of assembly, ordering, retrieval, and compaction participates in the agent’s judgment.

### Source-reading entry points

- Claude Code snapshot: `src/tools.ts`, and services related to querying and compaction.
- Codex: `codex-rs/core/src/context/`, `codex-rs/core/src/session/`, project documentation, and tool router/registry.
- DeepSeek Harness: `packages/core/agent-loop/`, `packages/core/system-prompt/`, `packages/core/session/`.

\newpage

# Chapter 9. Tool Systems: Registration, Routing, Scheduling, and Presentation

The preceding part discussed tool mediation philosophically. This chapter breaks it into engineering structures. A tool is not merely a function. To enter an agent loop, it has at least five faces: the schema shown to the model, the registration identity given to the runtime, validation and policy before execution, the executor that produces actual effects, and the representation of results shown to model and people. Omit any one face and the tool leaks complexity at some boundary.

## I. The five faces of a tool definition

The **model face** contains the name, description, and input schema. It must let the model make the right choice within a limited token budget.

The **registration face** contains a unique identity, lifecycle, feature gate, and current availability. After a plugin unloads, an old reference must not silently point to a new implementation.

The **policy face** contains risk classification, permission requests, timeouts, retries, and concurrency properties. The same executor may have different policies for different roles.

The **execution face** connects to the file system, processes, MCP, browsers, or business APIs, and handles real side effects.

The **presentation face** turns raw results into structured messages, attachments, progress, and UI. It must also state truncation, errors, and the location of evidence.

Putting all five faces into one enormous tool class is convenient at first but difficult to reuse later. Separating them completely, on the other hand, may misalign policy and execution. The three systems show different balances.

## II. Registration and visibility

A registry answers, “which implementations exist at this moment?” A model request answers, “which implementations may the model see in this turn?” The two cannot be equated.

The Claude Code snapshot first constructs a base tool pool, then applies feature-gate and deny filters, and finally merges MCP tools and sorts them stably. This lets experimental functionality, role limits, and caching needs influence the model-visible set. Codex’s `ToolRegistry` manages tool identity, exposure state, runtime, and handler. `ToolRouter`, meanwhile, separately holds the request’s `model_visible_specs`, parses model response items into internal calls, and checks whether a tool supports parallelism. Thus capabilities the system possesses, capabilities visible to the model, and calls executable in practice are three different judgments. DeepSeek’s tool plugins register schemas and executors with `ctx.tools`, while prompt assembly obtains visible tools from current context.

Dynamic registration creates a race: a model generates a call from a schema just as the tool plugin unloads. A robust implementation must retain a reference to the specific registration at the request or call stage, or explicitly return *unavailable*, rather than looking up another implementation with the same name.

## III. From model output to typed calls

A router is a boundary translator. It recognizes function calls, shell calls, MCP calls, or custom items in a model response, recovers a call ID, parses parameters, and maps them to tool implementations. Invalid JSON, empty parameters, and unknown names must all have deterministic semantics.

Typing is not for elegance. It lets the approval system apply different policies to shell, patch, network, and MCP; lets protocol clients know what to display; lets telemetry count tool categories; and lets testing cover the complete mapping from input to result. Once strings enter a generic executor too early, later layers can only guess intent through fragile parsing.

The division of labor between Codex’s router and registry makes this clear, normalizing function calls, tool search, and custom tool calls into an internal `ToolCall`. Claude’s `Tool` type and orchestration/execution services connect model definitions to runtime processes. DeepSeek’s pipeline passes calls through pre-execute, execute, and post-execute using typed events.

## IV. Scheduling is not `Promise.all`

Concurrency policy must consider tool declarations, actual input, and shared resources at once. Reading two independent files can run in parallel; reading a file another call is writing may not be safe. A tool can supply default concurrency properties, but the runtime should also allow reclassification based on parameters.

Bounded concurrency matters more than unlimited concurrency. If a model issues dozens of searches at once, it should not exhaust file descriptors, network connections, or API quotas. DeepSeek uses a rolling pool by default to limit parallel-safe calls, while exclusive calls form barriers. The Claude snapshot uses a maximum-concurrency configuration to control adjacent safe groups. Codex’s several runtime tools likewise manage concurrency and lifecycle at the session and sandbox layers.

Completion order and model order should be separated. The interface may show whichever result finishes first in real time, but results written back to the model should ideally preserve call order, preventing prompt structure from varying randomly with machine scheduling. This small decision improves reproducibility and caching, and reduces the chance that the model mismatches results to calls.

## V. Execution pipelines and cross-cutting capabilities

Timeouts, retries, permissions, telemetry, and output filtering are all cross-cutting needs. If every tool implements them independently, rules drift. If everything resides in a central router, specialized tools cannot express their semantics. A common solution is an execution pipeline: the central layer defines mandatory stages, while plugins or tools provide extensions within them.

DeepSeek’s ordering is particularly explicit. Pre-execute permits policy to allow or deny. Registered guards provide monotonic constraints. Execute permits wrapping actual dispatch with timeouts and retries. Post-execute handles results. Claude’s execution service handles schema, tool-specific validation, permissions, streaming progress, execution, and result messages in sequence. Codex places unified approval and sandbox selection in the core tool-runtime path.

“Monotonic constraints” deserve emphasis. A later extension may tighten an action further, but should not re-allow an action already denied earlier. If a security pipeline lets arbitrary plugins reverse decisions, its composition becomes difficult to reason about.

## VI. Tool results are protocol objects

A mature result contains at least a call identity, completion state, model-visible content, user-visible content, and optional raw evidence. Long output also needs a truncation marker and preservation location. Partial failure needs an account of side effects. Streaming tools need a distinction between intermediate progress and final result.

Model-visible content and UI content may differ, but their facts cannot conflict. An approval audit may be visible only to people and the log, while the model need know only allow or deny. Raw binary does not belong in a prompt; the model can receive a file handle and summary. DeepSeek explicitly keeps approval events log-only, letting the model see only the final tool result; this is an example of separated projections.

## VII. The real cost of a tool ecosystem

The cost of adding a tool is not only writing an executor. It expands the prompt, increases model-selection errors, demands new permission policy, tests, UI, and recovery semantics, and may introduce new credentials and supply-chain risks. MCP standardizes external-tool integration, but does not eliminate these costs; it only unifies the protocols for discovery and calls.

Tool systems should therefore seek a minimal, orthogonal capability set. Common actions should have clear tools. Rare capabilities may be discovered on demand. Dangerous operations should provide previews and narrow authorization. Results should retain verifiable evidence. The more tools there are, the more a Harness resembles an operating system; the registry, scheduler, and permission layers become its kernel interfaces.

### Source-reading entry points

- Claude Code snapshot: `src/Tool.ts`, `src/tools.ts`, `src/services/tools/toolOrchestration.ts`, `toolExecution.ts`.
- Codex: `codex-rs/core/src/tools/router.rs`, `registry.rs`, and the runtime handlers.
- DeepSeek Harness: `packages/core/tools/`, `packages/core/agent-loop/src/tools.ts`.

\newpage

# Chapter 10. Permissions and Sandboxes: Designing “No” into the System

Security discussions often look for one master switch: whether safe mode is on, whether the user approved, whether a command runs in a sandbox. An agent’s chain of action is too long for any one layer to bear every boundary. Reliable design needs at least three layers: policy decides whether an action may in principle occur, approval lets a person judge a particular exception, and a sandbox limits what an approved program can actually affect.

## I. Three lines of defense are not redundant work

The **policy layer** handles rules that can be judged automatically: allow read-only commands automatically, deny dangerous patterns, and ask about unknown actions. It should be fast, consistent, and configurable by organizations.

The **approval layer** handles exceptions that require context. After seeing the concrete command, working directory, risk, and rationale, a person may allow or deny it once. Approval does not expand a program’s power without limit; it establishes limited authorization for one action.

The **sandbox layer** is the ceiling of capability. Even if policy or human judgment is wrong, a process should still reach only allowed directories, networks, and system calls. A sandbox faces actual program behavior; it does not trust the surface meaning of a command string.

The three layers fail in different ways. Policy may misclassify. People may be fatigued or unable to understand. A sandbox may not support a platform or may be configured too broadly. Layering them is not distrust of users; it is an acknowledgment that both judgment and execution can fail.

## II. Claude Code: permissions as multi-channel negotiation

The local Claude Code snapshot shows that an interactive permission request may wait on several sources at once: the local user interface, a bridge, remote, a hook, or a classifier. Through a “resolve only once” mechanism, the handler allows the first valid decision to win and converges all remaining waiters. This structure reflects the reality of a mature product: a user need not be seated at the current terminal, an organizational hook may answer automatically, and a remote interface may also take on approval.

Multiple channels bring races as well. If two sources answer almost at the same time, which has priority? If remote disconnects, should local continue waiting? May a hook’s automatic allowance override a person’s denial? Resolve-once solves only duplicate completion; priorities, timeouts, and the source of audit still need to be explicit.

In a swarm-worker setting, a permission request can be reported through a mailbox to a leader, to be decided by the higher layer that holds the user relationship. An important principle appears here: an executor need not possess the authority to authorize. A worker may discover that it needs a capability, but it cannot automatically inherit every permission of the main agent merely because it was dispatched.

## III. Codex: centralized review and operating-system isolation

Codex’s approval path sends actions involving shell, network, patch, MCP, and more into a unified policy and reviewer system. The reviewer may be a user or a guardian. Some approvals can be cached at an appropriate scope to reduce repeated questions. The advantage of this centralized path is that organizations can understand action categories consistently, and clients can present the same kind of request through the protocol.

Source code from August 2026 further advances permissions from a mode switch to an intersection of capabilities. `PermissionProfile` can express file-system, network, and external capabilities; authority is intersected with a subtask’s requested profile. Requesting more cannot create a capability the parent did not grant. User authorization, tool policy, approval/Guardian, profile, and the OS sandbox are thus continuous but distinct layers. The latest mainline also separates Guardian review threads from ordinary subagent threads, preventing automatic review from being mistaken for another collaborator that has received a task delegation.

After approval, Codex still uses operating-system-level sandboxes to constrain execution. Official documentation emphasizes that local agents restrict write scope and network access by default, and that going beyond the boundary requires escalation. The order matters: it is not “approved, therefore outside the sandbox,” but rather run first in the smallest sandbox, escalating a concrete capability only when truly necessary.

Cached approval must have a clear scope. Does an allowance for one command prefix apply to different parameters, directories, repositories, and future sessions? Too narrow a scope causes fatigue; too broad turns one judgment into a permanent back door. The safest cache does not remember a sentence of text, but an explainable pattern of capability and environmental boundary.

## IV. DeepSeek Harness: Approval as a replaceable seam

DeepSeek designs approval as an independent service seam. After tool policy produces an `ask` decision, it requests a one-time judgment through that capability. If a question is needed but no provider exists, the system fails closed rather than allowing by default. Sandboxed bash uses the same seam when it needs an escalation retry.

Each request belongs to an open agent turn. The system writes `approval/asked` and `approval/decided` as paired audit records. The model does not directly see the internal approval conversation; it sees only the tool’s final result of allow, deny, cancellation, or unavailability. This projection both keeps model context concise and preserves evidence of human decisions.

The value of seam-based design is that different profiles can provide different approvers: a Web UI, headless automation, an ACP client, or an organizational policy service. The cost is that composition must preserve fail-closed behavior and paired events, lest pluginization create a gap at the most critical boundary.

## V. An approval interface is a language of risk

An approval request should not merely say “the tool wants to run a command.” A person needs to see at least five things: the content of the action, the working directory or target resource, the additional capability it will receive, why the current task needs it, and what will happen after a denial. For long commands, the interface must also avoid showing only the beginning or hiding pipes and redirections through formatting.

The language of risk should be concrete without being needlessly alarming. “This command will access a directory outside the workspace” is more actionable than a red “high risk.” “This will push the current branch to a remote repository” is closer to consequence than “network permission required.” A good interface permits copying the raw call, expanding complete parameters, and clearly distinguishing a one-time allowance from a persistent rule.

Behavior after denial shapes trust as well. An agent should acknowledge the boundary and offer a narrow alternative: generate a command for manual execution, complete the remaining analysis inside the sandbox, or explain that the task cannot therefore be verified. Secretly changing implementation to bypass a denial demotes approval from a joint decision to an obstacle course.

## VI. A sandbox cannot replace semantic safety

A sandbox is good at limiting file, network, and process capabilities, but it does not know business meaning. Deleting a key file in a repository where writing is allowed may fully comply with operating-system rules. Sending real customer data to a permitted test API may still create a compliance incident. Semantic safety must come from task constraints, tool design, policy, and professional human judgment.

Conversely, semantic judgment cannot replace a sandbox. A model’s belief that a command is “only viewing” does not guarantee the script has no side effects. A user’s belief that a package is safe does not mean its installation script will not access external paths. The two are like law and a physical lock: one states what should not be done; the other reduces the ability to accomplish harm.

## VII. Designing “no” as a state from which work can continue

If a safety system has only two states—allow and crash—users will gradually turn it off. A mature Harness should make denial, cancellation, and unavailability first-class results, so a model can replan and people can know what parts remain possible.

“No” also needs temporal boundaries. A denial in the current turn does not mean a permanent prohibition. One approval does not become a future default. Once a user withdraws permission midway, calls not yet started should not continue. Permission is a dynamic state in a task relationship, not a page of terms shown at installation.

Designing “no” into a system is not conservative suppression of capability. Precisely because a system can reliably stop at crucial points, people and organizations are willing to grant greater autonomy in reversible, verifiable areas. The ultimate purpose of a safety boundary is to keep trust from resting on good luck.

### Source-reading entry points

- Claude Code snapshot: `src/hooks/toolPermission/PermissionContext.ts` and interactive, coordinator, and swarm-worker handlers.
- Codex: `codex-rs/core/src/tools/approvals.rs`, `codex-rs/protocol/src/permission_profile_intersection.rs`, Guardian, exec-server, and sandbox implementations.
- DeepSeek Harness: `packages/interaction/user-approval/`, `packages/core/tools/`, and sandboxed bash.

\newpage

# Chapter 11. Sessions, Events, and Compaction

Chapter 5 discussed the philosophy of time. This chapter turns to implementation: how a system places model messages, tool side effects, interface progress, and recovery state into one session. The central difficulty is that the model, the user, and the runtime need different histories, yet must remain consistent about crucial facts.

## I. A conversation transcript is not enough

Ordinary conversation needs only user and assistant messages. An agent turn also contains tool calls and results, model-stream fragments, approvals, progress, usage, errors, cancellation, compaction, and subtasks. Force all of these into chat text and the system loses structure. Save only internal state objects and users cannot export or understand them.

An event stream is a common answer. Every fact has a type, identity, time, and correlation ID. Different projections generate model messages, terminal UI, a Web timeline, telemetry, and recovery state from events. Not every event must be shown to the model, but the dynamic facts the model sees should be traceable back to events.

DeepSeek’s session design expresses a powerful constraint: “Model-visible means logged.” User messages, assistant messages, and tool results form model history. Chunks, turn boundaries, usage, approvals, and todos may serve only the log and the interface. This principle locks prompt construction to persistence, preventing the runtime from quietly injecting unrecoverable state.

## II. The session centers of gravity in three systems

In the Claude Code snapshot, `QueryEngine` persistently retains messages, cache, and usage across turns, while `submitMessage` drives new queries. Its session center of gravity is a long-lived product engine: the model loop, tools, UI, and multiple services exchange events around it.

Codex separates thread/session, task, turn context, and protocol events into layers. `RegularTask` runs ordinary turns continuously, while app-server makes Thread, Turn, and Item persistent primitives for external clients. State, thread-store, project metadata, history notes, goal, and memory retain the longer-lived state needed for recovery and compaction. Its session center of gravity has expanded from a protocolized execution kernel into an open Harness platform: the same task state must remain intelligible across processes, clients, model windows, and child threads.

DeepSeek, by contrast, treats the append-only session log as the source of truth. The agent and session share an ID selected by their caller, and plugins derive model messages and interfaces from the log. Its session center of gravity is a composable event system: fork, resume, transcript, telemetry, and persistence all derive from the same stream.

The three centers of gravity have no absolute hierarchy. A product engine makes it easier to coordinate complex interaction; a protocol core makes multi-client reuse easier; an event source of truth makes plugins and recovery easier. Their respective costs are state entanglement, protocol-evolution cost, and event-schema complexity.

## III. Identity and paired events

Tool calls and results must pair through stable IDs. Approval asked/decided should pair as well, and turn start/end need explicit boundaries. Pairing is not for aesthetic neatness; it reveals “impossible states.” A call with no result indicates interrupted execution or a damaged log. A decision with no request indicates a broken audit trail.

In a concurrent environment, event appends must also prevent two tasks from claiming the same session ID. DeepSeek explicitly arbitrates concurrent enter, detach, and teardown, rolling back private resources that lose the publication race. An old disposer must not delete a later object with the same ID. Such lifecycle details determine whether a session registry can be trusted during hot reload and concurrent creation.

Identity extends through recovery as well. After recovery, a tool that already ran must not receive a new call ID and execute again. A fork, by contrast, should establish identity for the new branch while retaining ancestor lineage. What looks like an ordinary UUID design is, underneath, a safety question about whether an action may repeat.

## IV. The three scales of compaction

Agent systems often need three kinds of compaction at the same time.

The first is **output truncation**: a single tool result is too long, so only its head and tail or relevant excerpts are sent to the model while the raw content is retained elsewhere. The second is **microcompaction**: without rewriting the entire session, early large tool outputs are removed or replaced while their conclusions and references remain. The third is **conversation compaction**: a section of history is summarized into a new context node, allowing a task to continue across windows.

The risks rise at each scale. Output truncation may omit an error in the middle. Microcompaction may remove evidence that later becomes important. Global compaction may rewrite causality and user intent. The system should record the boundary at which compaction occurred, the inputs it used, and the output it generated, while retaining original events for audit.

Stable caching makes the opposite demand: change the early prefix as little as possible. A Harness must choose between cache benefit and semantic update. The ideal structure leaves the raw log append-only, while a model projection switches to a summary after an explicit compaction node rather than silently rewriting the past.

## V. Recovery consistency

Recovery must check at least four classes of state: whether the session log is complete; whether files or the external environment still agree with the last state; whether model and tool configuration are compatible; and whether unfinished actions can converge safely. Restoring chat text without checking the workspace makes an agent continue from stale assumptions.

The most troublesome crash window lies between “a side effect has occurred” and “the result event has not yet committed.” Databases solve analogous problems with transactions. Agent tools cross files, processes, and networks, and cannot be uniformly transactional. Feasible strategies include idempotent calls, writing an intent event first, having tools supply their own recovery probes, and marking state *unknown* after restart while asking a person to confirm.

A recovery mechanism must not automatically interpret the unknown as failure. A timed-out HTTP request may already have succeeded. A terminated shell may already have written half a file. An honest uncertain state is safer than automatic retry that creates duplicate side effects.

## VI. A session is a ledger of commitments

To understand a session as chat history is to focus on “what was said.” To understand it as a ledger of commitments is to continue asking “what actions were proposed, which were fulfilled, which were canceled, and which still await verification?” The latter is closer to an agent system’s actual responsibility.

The goal of events and compaction is not to save everything. It is to give future models, present people, and auditors the same factual basis for crucial actions. A session may forget a verbose progress bar, but it cannot forget a user denial. It may summarize ten failed searches, but it cannot write tests that never ran as passing.

When a session achieves this, an agent can maintain task continuity across turns, clients, models, and even context windows. What continues is not an interior monologue, but a set of goals, evidence, and obligations not erased from the accounts.

### Source-reading entry points

- Claude Code snapshot: `src/QueryEngine.ts`, and modules related to query cache and compact.
- Codex: `codex-rs/core/src/session/`, `codex-rs/protocol/`, `codex-rs/app-server-protocol/`, `codex-rs/state/`, `codex-rs/thread-store/`, and memory/history-notes extensions.
- DeepSeek Harness: `packages/core/session/`, `packages/core/agent-loop/`.

\newpage

# Chapter 12. Extensions and Multi-Agent Systems

Once a Harness matures, it almost certainly encounters the same temptation: put every new requirement into the core. New model providers, tools, hooks, skills, MCP servers, approvers, interfaces, and subagents keep appearing, and the core loop soon swells. The task of an extension system is to admit new capabilities without damaging basic causality or safety boundaries.

## I. Four mechanisms of extension

A **plugin** changes runtime structure. It registers a service, event listener, tool, or configuration, and usually has an installation and uninstallation lifecycle.

A **hook** observes or rewrites a process at a fixed point in time: checking before tool execution, for example, or running lint after a modification. Hooks are lightweight, but readily create hidden control flow.

A **skill** primarily loads domain knowledge and workflows for the model on demand, and may contain scripts and templates. It changes how an agent works, without necessarily changing the kernel.

**MCP** connects external tools and resources through a protocol, exposing capabilities across processes or remote services. It unifies discovery and calls, but permission, reliability, and data boundaries remain jointly borne by both sides.

The four are often conflated. The way to distinguish them is to ask: does it primarily change the runtime, intercept a point in time, change model context, or expose cross-boundary capability? Clear classification helps determine testing and safety responsibility.

## II. The limit of “Everything Is a Plugin”

DeepSeek Harness pushes pluginization into the core. Model adapters, the tool registry, session log, and agent loop are all plugins. Cordis effects make registration reversible: when a plugin scope exits, its services and listeners are cleaned up with the scope. Profiles compose bundles and patch layers into Web or headless products.

The advantage of this structure is that it has no irreplaceable “sacred core.” Researchers can replace the loop, storage, or approval provider without forking the entire product. It also forces a capability to explain three roles: service definition, provider, and consumer.

The cost is compositional correctness. The replaceability of every part does not mean every combination works. Two plugins may contend for a service, depend on startup order, or understand event semantics differently. Reversible effects solve lifecycle leaks, but cannot automatically prove that a business composition is sound. A plugin system needs clear dependencies, typed events, failure boundaries, and profile-level integration tests.

## III. Protocolized extension and productized extension

Codex’s center of extension is more oriented toward open protocol and multiple surfaces. Core can be driven by scripts, TUI, IDEs, desktop applications, or business applications through `exec`, TypeScript/Python SDKs, and app-server. Tool router/registry connects built-in, MCP, plugin, and other runtime capabilities. Its central question is versioning: when the server adds an event or field, how do old clients degrade? Do different clients preserve the same semantics for approval and progress? After plugins and remote tools enter, how do source, unloading, and identity remain auditable?

The Claude Code snapshot instead displays productized extension. Feature gates control the release of capability. Hooks change tool paths. Bridges and remote add interaction channels. Worker handlers connect multiple agents. The advantage is that experience can iterate quickly and optimize for real situations. The risk is that control flow is scattered across services, UI state, and experimental switches, making it hard for a reader to understand final behavior merely by reading one core loop.

## IV. What is a subagent?

“Create a subagent” can mean at least three implementations.

It may be a **tool call**: the primary model issues a task, the runtime executes an isolated query, and returns a summary. It may be a **session**: it has its own messages, tools, compaction, and lifecycle. Or it may be a **process or remote worker**: it has independent resources, failures, and safety boundaries.

The same name has different engineering consequences. A tool-like subagent is simple but weak at mid-task communication. A session-like subagent supports sustained collaboration, but requires identity, persistence, and permissions. A process-like subagent is strongly isolated, but must handle network, heartbeats, and cleanup.

A multi-agent design must make ownership explicit: who cancels a child when a parent task ends, whether a child may create further children, who verifies results, and whether failure propagates. Current Codex source expresses these relationships through a thread tree, agent identity, message delivery, waiting/interruption, and ownership, while keeping Guardian review separate from ordinary subagent classification. If every model call is anthropomorphized as a “team member,” these basic questions of resource and role are instead concealed by romantic narrative.

## V. Messages and authorization cannot be inherited automatically

Subagents need context, but copying an entire parent session leaks irrelevant information and wastes tokens. A better approach is to pass the task, necessary evidence, available tools, and an explicit return format. The parent agent should retain integration responsibility, rather than allowing several unverified child summaries to become final fact directly.

Permissions should follow least delegation as well. A worker doing read-only research does not need to write files. A worker modifying one module should not automatically receive deployment authority. A swarm worker in the Claude snapshot sends its permission request back to its leader. Codex’s permission profile intersection intersects a subtask’s request with its parent authority. The two implementations jointly express the same principle: a need for capability may be reported upward, but authorization cannot be created by the requester.

## VI. When not to parallelize

Parallelism suits tasks that are independent of one another, mainly read-oriented, and whose results can be merged: scanning different modules, finding different sources, or running noninterfering tests. It does not suit several people modifying the same file, tasks depending on the same intermediate conclusion, shared resources that cannot be concurrent, or work requiring one unified design judgment.

Multiple agents also increase total tokens, context integration, duplicated search, and conflict resolution. Shorter wall-clock time does not mean lower cost or more reliable conclusions. If a primary agent cannot check child results, parallelism only produces unverified text faster.

One practical test is this: can the task be written as a clear input–output contract, are the subtasks truly independent, and does merging have an objective verification? Parallelism is worthwhile only if all three hold. Otherwise, sequential progress by one agent is usually clearer.

## VII. The true measure of extensibility

Being able to install many plugins is not the endpoint of extensibility. The real measure is whether a new capability can enter the system without bypassing logs, permissions, cancellation, and recovery; whether it cleans up completely after unloading; whether an error can be located at the extension boundary; and whether users know who changed behavior.

Multi-agent systems are also an extreme form of the extension problem. Every subagent resembles a dynamic plugin that chooses its own tools. A Harness that cannot manage the lifecycle of ordinary plugins cannot reliably manage a group of long-running agents that message one another.

What an extension system must ultimately protect is not the purity of core code, but the integrity of the shared institution. New capabilities may be many; every door to reality must still pass through the same rules of evidence, permission, and time.

### Source-reading entry points

- Claude Code snapshot: modules related to feature gates, hooks, bridges, coordinators, and swarm workers.
- Codex: `codex-rs/app-server/`, `codex-rs/protocol/`, `codex-rs/core-plugins/`, tool router/registry, MCP, and multi-agent handlers.
- DeepSeek Harness: `docs/architecture.md`, Cordis scope/effect, and documentation for bundle/profile and capability seams.

\newpage

# Part IV — Three Systems, Three Engineering Philosophies

\newpage

# Chapter 13. Claude Code: A Productized Interactive Organism

Claude Code is the most difficult of the three cases to handle, and the easiest to misstate. The product is formally released by Anthropic, and an official repository exists, but the official repository is not the complete runtime kernel. The March 2026 code this book can read closely comes from a local leaked snapshot, not an official open-source release. Researching it requires technical curiosity together with copyright restraint: analyze control flow and module relationships; do not copy large implementation passages; do not mistake a third-party mirror label for authorization from Anthropic.

Within that boundary, the snapshot still provides a valuable cross-section: how a coding agent shaped by a year of intensive product evolution weaves together its model loop, terminal UI, permissions, multi-channel interaction, tools, compaction, and multi-agent capabilities.

## I. A long-lived QueryEngine

`QueryEngine` in the source is a good entry point for understanding the whole. It retains messages, cache, usage, and other state across turns, accepts new user messages, and drives querying through `submitMessage`. A simpler external `ask` wrapper also exists, showing that the same kernel can serve both a complete interactive product and a programmatic entry point.

The actual model–tool loop lives in the asynchronous generator in `query.ts`. In a loop, the generator prepares messages, judges compaction, calls the model, streams intermediate events through `yield`, executes tools, and then decides whether to continue according to stop reasons, hooks, and turn limits. An asynchronous generator is especially well suited to a product agent. Callers need not wait for a final answer; they can update the interface as they consume text, tool progress, permission state, and errors.

The cost of this structure is dispersed control. Final behavior is not determined by the `while` loop alone. A feature gate changes available tools. A hook can intervene at a critical moment. Permission context may wait for a remote decision. UI state affects interaction mode. A compaction service rewrites the next request. It resembles an organism: reading only the “heart” cannot explain the whole body.

## II. Filter the tool pool before letting the model see it

`tools.ts` constructs the base tool set, then applies feature gates, deny rules, and environmental conditions before a model request. Tools that pass the filter are sorted stably, then composed with external capabilities such as MCP. This ordering reveals two pieces of product experience.

First, permissions should be narrowed as early as the perception stage. If a model cannot see a tool it lacks authority to use, it will not repeatedly propose calls that must be denied, and the surface of capability available to prompt injection is reduced. Second, tool order should be stable. Tool schemas sit near the front of a long prompt; random ordering breaks the prompt cache and raises latency and cost on every step.

`Tool.ts` defines a tool’s schema, permissions, and concurrency properties, while real execution enters tool orchestration and the execution service. The latter handles structural validation, tool-specific validation, permissions, streaming progress, executors, and result messages. A tool object is therefore not an isolated function, but a participant in a product pipeline.

## III. Parallelism follows “contiguous safe groups”

Orchestration in the snapshot batches adjacent concurrency-safe calls for parallel execution, forming a boundary when it encounters a call that requires serial execution. Maximum concurrency is limited by environment configuration. This is a scheduling strategy close to model output: it preserves original call order, overlapping execution only where calls are contiguous and declared safe.

It suits read-heavy agents. A model often reads several files or issues several searches at once, and parallelism can substantially reduce waiting. Edits, shell operations, and shared-state operations remain ordered. The limitation is equally clear: a tool’s declaration of safety does not mean its specific parameters cannot conflict, so the runtime still needs finer judgment based on resources.

## IV. Permission is not a dialog box, but a race

Claude Code has a rich product surface, and permission decisions may come from local interaction, a bridge, remote, a hook, or a classifier. The interactive handler lets several channels wait concurrently, with the first valid result completing the request. Resolve-once prevents later answers from taking effect a second time.

The philosophy of this design differs from that of a traditional desktop program. An approver is not a fixed “person sitting at the keyboard,” but a role that can be routed. A user may answer from a remote interface. An organizational hook may decide automatically according to a rule. A classifier may provide risk judgment. The system must record where the final decision came from and remain consistent through cancellation, disconnection, and duplicate answers.

In swarm-worker mode, a worker does not ask the end user directly for power. It sends the request to a leader through a mailbox. A subagent is allowed to think and to state a need for capability, but the authorization relationship remains owned by the higher level. This is an important organizational principle in multi-agent systems.

## V. Productization means handling both foreground and background

In the terminal, the user sees React/Ink components, progress, searchable history, and approval requests. In the background are model caching, telemetry, bridges, configuration, updates, and experimental switches. The two are not unrelated. How streaming tool progress is displayed affects whether a person interrupts. How permission requests are grouped affects approval fatigue. Whether a background task remains visible affects a user’s judgment of the agent’s current state.

Claude Code’s chief advantage is therefore not that some abstract layer is especially pure, but that it continuously shapes itself around the frictions of real collaboration. Checkpoints, hooks, background tasks, subagents, IDEs, and remote capabilities are all responses to people once model tasks grow longer. The complexity in the snapshot is sediment left by product experience.

Complexity also produces risk. Feature gates let two users run the “same version” yet take different paths. Permission logic is harder to prove once it spans channels. Tight interaction between UI and core raises the cost of reuse. Telemetry and remote capability expand data boundaries. A highly productized system needs stronger integration testing and runtime observation than a modular demo.

## VI. Its engineering philosophy: making collaboration feel continuous

If the tendency of this snapshot can be summarized in one sentence, it is this: Claude Code first makes the agent into a collaborator that is continuously usable, then grows internal structure around real interaction.

`QueryEngine` maintains session continuity. The asynchronous generator keeps events flowing toward the interface. Tool filtering matches capability to mode. Permission races connect several channels of collaboration. Workers place subtasks within organizational relationships. The design center is not “how elegant can the smallest agent loop be?” but whether users still feel that they are facing the same work across long tasks, remote use, IDEs, multiple agents, and permission interruptions.

The advantages of this philosophy are subtlety, adaptation to reality, and rapid absorption of new model capability. Its cost is that the boundary between core and product is not easily visible at a glance, and external researchers can hardly determine from a snapshot alone whether a section of code is enabled in every deployment.

## VII. What can and cannot be known

The snapshot can confirm types and call relationships. It can show how tools are ordered, how queries loop, and how permissions route. From this, we can make engineering interpretations: why stable tool ordering benefits caching, why reporting worker permission requests upward can limit delegation, and why asynchronous generators suit streaming products.

It cannot confirm server behavior not included in the snapshot, the production state of every feature gate, architecture in later versions, or actual user experience. Still less can code presence be equated with formal product integration. The snapshot is dated March 2026, while the Claude models and products current when this book was written have continued to evolve.

Finally, accidental exposure of complete code is not equivalent to open source. The proper method of research is to mark sources clearly, limit quotation, respect the original license, and focus on transferable design knowledge. Claude Code’s value to this book is not that it supplies an implementation to copy, but that it shows how complex a sociotechnical organism a Harness becomes once an agent truly enters people’s daily work.

### Fixed reading paths

- `src/QueryEngine.ts`
- `src/query.ts`
- `src/tools.ts`, `src/Tool.ts`
- `src/services/tools/toolOrchestration.ts`
- `src/services/tools/toolExecution.ts`
- `src/hooks/toolPermission/PermissionContext.ts`

All paths above refer to the fixed local `claude-code-leaked` snapshot on the user’s machine and are for structural research only.

\newpage

# Chapter 14. Codex: From a Protocolized Kernel to an Open Harness Platform

Codex began as a lightweight TypeScript CLI, but quickly turned toward Rust. By August 2026, its open-source repository could no longer be adequately described as “the source code of a command-line tool.” On August 19, 2026, OpenAI gave a more explicit definition of its own: Codex App, CLI, and IDE are the surfaces people see; beneath them, the same open-source Codex Harness provides context, reasoning, tools, boundaries, approval, and work across turns. The genuinely reusable part is the agent loop.[^15-codex-codex-platform]

This formulation changes the center of analysis. The old question was “how does a CLI drive a model to complete one coding task?” The new question is “how does a business application embed an agent capable of sustained action into its own interface, data, approval flows, and institutions?” The source snapshot pinned to August 23, 2026 supports this expansion. Core, protocol, app-server, SDKs, plugins, remote execution, state, memory, goals, and multi-agent systems are no longer isolated add-ons, but layers on one spine of capability.

## I. First, pin down the version boundaries

This chapter uses the `openai/codex` mainline commit `c9b19deb09c1841ce7acc33ddb96276030936a29`, committed at 10:06:57 UTC on August 23, 2026. At the time of reading, the latest stable release was `rust-v0.149.0`, dated August 20. Compared with the August 15 commit used by an earlier edition of this book, the mainline changed 1,554 files in eight days, adding 101,540 lines and deleting 22,686. That scale shows that the Harness is evolving as a whole; it does not mean that every interface on mainline has already become a stable commitment.

A third version must also be distinguished: the author’s machine then had `codex-cli 0.144.6` installed. The installed CLI, the latest stable release, and mainline source are three different things. Source research can follow the newest structure, while reproducible experiments must record the binary actually run. Conflating them would make readers mistake “has appeared in code” for “has reached every user.”

The focus of this round of changes spans several layers. App-server adds projects, an MCP event stream, persistent-recovery settings, cost handling, and more remote facilities. Protocol schemas expand browser/computer use, strict review, project metadata, and agent message delivery. Core strengthens user authorization, permission profiles, Guardian, worktree trust, unified execution, and real-time channels. Core-plugins adds executor hooks, Git policy, and plugin-install paths. State, thread-store, memory, and multi-agent continue turning the identity and continuity required by long tasks into runtime structure. This is not a matter of adding a few commands to an old CLI, but a public unfolding of a whole Agent Harness.

## II. What is open is the Harness, not the entire Codex brand

An official OpenAI article says that the same open-source Harness drives experiences including the App, CLI, and IDE. The official Open Source page then explicitly lists the boundary: CLI, SDK, and app-server are open source; the IDE extension and Codex cloud are not; model access and hosted services also lie outside the Apache-2.0 repository.[^15-codex-codex-open]

Both statements must hold at once. The first shows that multiple product surfaces share this runtime system. The second prevents us from exaggerating a “shared kernel” into “the complete product is public.” The repository is sufficient for developers to audit the local agent loop, protocol, tools, approval, sandbox, and session state, and to construct new host applications. It cannot prove how cloud scheduling, complete IDE UI, model services, or all organizational infrastructure are implemented.

This boundary is itself architecture. A modern agent product can open its spine of capability, allowing external applications to build their own workflows on it, while retaining models, hosting, distribution, and particular product surfaces within another commercial and operational boundary. Open source here is not a branding adjective, but a set of interface commitments that can be enumerated layer by layer.

## III. Four entry tiers: Exec, two SDKs, and App Server

Codex does not require every integration to manipulate the most complex protocol directly. The official documentation and source offer a gradient from light to heavy.

The first tier is `codex exec`. A script or CI can use it as a noninteractive runner for a single task: supply a working directory, model, sandbox, and output requirements, then wait for the process to exit or consume structured events. It suits “run once and collect results,” and does not require the host to maintain a thread UI over time.

The second tier is the TypeScript SDK. It wraps start, continue, resume, and event iteration in a programmatic interface. In current source, however, its lower layer still launches `codex exec` and exchanges events with a child process through JSONL. The SDK reduces invocation boilerplate while retaining the CLI process as an isolation boundary.

The third tier is the Python SDK. Its current implementation follows another path: it controls a local `app-server`, uses JSON-RPC and types generated from protocol schemas, and pins a matching CLI runtime in its distribution. It is closer to a long-lived client and places greater emphasis on matching protocol and runtime versions.

The fourth tier is `app-server`. When an agent is not merely a background script but a persistent role within a product, the host needs to create and recover threads, start and steer turns, render items, handle approval, manage configuration and identity, and take responsibility for disconnection and backpressure. At that point app-server is the complete entry point.

These four tiers are not a ranking from low to high. They correspond to different radii of responsibility. `exec` lets Codex own one run. An SDK lets the application own orchestration. App-server lets the application own complete interaction and lifecycle. Choosing the wrong tier creates needless complexity and can leave a business UI unable to express the states that actually matter.

## IV. App Server turns the agent loop into a product protocol

App-server uses a JSON-RPC-style protocol, organizing runtime state into three basic objects.

A **Thread** is a persistent session that preserves context and identity across multiple turns. A **Turn** is an action boundary beginning with a batch of input and ending in completion, failure, or interruption. An **Item** is a stream-observable unit of work: a message, plan, tool call, tool result, diff, approval request, and so on.[^15-codex-codex-app-server]

A typical client first completes the `initialize` handshake, then starts, resumes, or forks a thread. It subsequently starts a turn, can steer while work is running, continuously receives item and state events, answers approval when necessary, and finally observes `completed`, `failed`, or `interrupted`. Compared with “send a prompt, receive text,” this model adds persistence, process, and negotiation. A product interface can show a command that is running, an action waiting for a person, and results not yet verified, rather than guessing from final text what occurred.

The transport layer exposes engineering realities as well. stdio is the stable entry. WebSocket remains experimental. Documentation and source also cover Unix sockets, remote TUI, remote code-mode hosts, authentication, health checks, bounded queues, and backpressure. Remote operation is not as simple as replacing stdin with a network connection. Connections break, clients consume at different speeds, events cannot accumulate without limit, approvals cannot go to the wrong recipient, and old clients cannot silently misread new fields.

App-server protocol is therefore a product contract, not a serialization detail. Schemas generate TypeScript and JSON versions, while stable and experimental interfaces are separated. Once several clients depend on the state semantics of Thread, Turn, and Item, renaming or changing an end condition becomes a breaking change. Strong typing can expose compatibility problems earlier, but cannot substitute for clear product semantics.

## V. A turn in Core: from RegularTask to StepContext

`RegularTask::run` drives an ordinary session. It first emits `TurnStarted`, resets the server-side reasoning-inclusion state, handles session-startup prewarm, and then enters `run_turn`. After one `run_turn` returns, it checks the active turn’s input queue. If input remains pending, it continues, rather than creating a separate side path for messages the user added while work was running.

The real complexity lies in `session/turn.rs`. In the pinned snapshot, `run_turn` does not merely call the model in a loop; it also manages the causality of a turn. Before sampling, it decides whether to compact; freezes model-visible state; claims pending input when permitted; assembles project instructions and environmental changes; connects plugins, MCP, connectors, and model configuration; sends a request; parses streaming response items; schedules tools; records results; and decides whether to continue or converge according to follow-up, queues, token budget, cancellation, and failure state.

The most instructive feature is request-level consistency. The current implementation fixes a `StepContext` for a sampling step. The context the model sees, the tool specifications the model sees, and the tool calls the Harness subsequently accepts and executes must belong to the same request view. Without that, a subtle failure emerges: the model selects a tool using an old schema, while the runtime has already loaded a new plugin; the model decides from an old project path, while the executor has switched to another worktree; or user steering arrives midway through a request and the system applies it only halfway to that turn. The Harness’s responsibility is not to keep everything forever still, but to make change take effect at intelligible boundaries.

This also explains why Codex resembles a state machine rather than a chat wrapper. The model is only one asynchronous participant. User input, tool results, approval decisions, hooks, compaction, and client interruption can all advance state. A final assistant message is only one projection of a turn; events and outstanding obligations determine whether work has actually ended.

## VI. Tools pose three questions: existence, visibility, and executability

In the pinned snapshot, `ToolRouter` holds both `ToolRegistry` and `model_visible_specs`. This separation divides the question of tools into three layers.

First, has the system registered a certain capability? The Registry records tool identity, definition, runtime, and handler. Second, should the model see it in this request? Some tools can be hidden, discovered lazily by namespace, or enter context only through tool search. Third, can this specific tool call execute? Parameter validation, permissions, approval, sandboxing, and execution environment take over here.

The Router normalizes function calls, tool-search results, or custom tool calls returned by a provider into internal `ToolCall`; the Registry then routes them to a runtime. Tools can also declare whether they support parallelism. In this way, provider response formats, model-visible schemas, and local executors are decoupled, while the source of a call and its capability category are retained.

This design addresses not a dozen fixed tools, but a changing universe of tools: shell, patch, MCP, browser, computer use, plugin tools, subagents, and a host application’s own business actions. Putting every schema into a prompt at once wastes context and may reduce selection quality. On-demand discovery instead requires the Harness to preserve stable identity, prevent confusion among identical names, and ensure that what actually executes after discovery is still the same capability.

The core-plugins, recommended plugin install, MCP event stream, issuer boundaries, and executor hooks in this update show that extension has entered the execution pipeline. A plugin does not merely “add a paragraph to the system prompt”; it can contribute tools, policy, events, and installation flows. The greater the extensibility, the more important unloading, versioning, trust source, and observability become.

## VII. Permission moves from a mode switch to a capability algebra

The early Codex CLI used approval mode to express the degree of automation. The current Harness still retains user approval, but its safety structure is more granular. The path of a risky action can be divided into six questions:

1. What candidate action did the model propose?
2. Does tool policy allow this call to enter review?
3. What scope did the user actually delegate?
4. How does approval or Guardian judge this particular call?
5. Which file, network, or external-system capabilities does the permission profile ultimately grant?
6. How do the OS sandbox and execution server enforce limits on the real process?

`permission_profile_intersection.rs` supplies an important answer: authority and a requested profile can be intersected. A subtask’s request for greater capability does not create new authorization. Final permission must lie both within authority delegated from above and within the task’s own requirements. This is closer to the real logic of organizational delegation than “the parent agent has a permission, so the child agent has it too.”

Guardian is another boundary. It can automatically review actions for risk, but the review itself must not masquerade as an ordinary collaborator. The pinned commit of August 23, 2026 deliberately distinguishes a `guardian_review` thread source from a general subagent source. This apparently small type change contains an important philosophical point: a supervisor participates in the system, but has a role, source, and responsibility different from the execution unit it supervises.

Executable identity, worktree trust, no-follow file operations, unified shell snapshots, MCP authentication/issuer binding, and exec-server capability negotiation in the source further show that a sandbox is not another name for a dialog. It is a chain of capability from identity, request, and authorization through path resolution to process startup. The model proposes possibilities; people and policy judge meaning; the operating system makes prohibition actually effective.

## VIII. Compaction, state, and memory: making time infrastructure

An official OpenAI article provides a valuable but qualified experiment. On ARC-AGI-3, retaining reasoning and context compaction raised GPT-5.6 Sol’s score from 13.3% to 38.3%, while reducing output tokens sixfold.[^15-codex-codex-platform] This is not a claim that “longer context is better.” It shows that how a Harness preserves and re-narrates history can substantively change what the same model can accomplish.

Current `run_turn` supports pre-sampling compaction, automatic compaction, and different remote-compaction capabilities. Whether to compact depends on active context, model compatibility, budget, and current work obligations. After compaction, goals, user constraints, completed facts, and unverified items must remain visible. Compaction is therefore not deletion of old messages, but a rewriting of the past for a future model. If that rewriting describes a plan as complete, the system acquires a false continuity.

State, thread-store, memories, history-notes, and goal in the repository move this problem out of a single prompt. Thread metadata, project affiliation, queue revision, recovery settings, and staged memories can persist. The memory runtime also separates extraction from global integration into stages. The model window remains finite, but the Harness can retain a source of truth longer than the window and re-project relevant portions to the model when needed.

True reliability comes from separating three things: raw events retain fidelity as far as possible; persistent state has explicit versions; and model-visible context is reconstructible. Otherwise the UI, a model after recovery, and an auditor may each inhabit a different history.

## IX. Multi-agent systems: thread trees, ownership, and message delivery

Multi-agent systems are most easily described with the sentence “parallelism improves efficiency.” Source code shows something closer to a small distributed system. A Harness must create child threads, assign agent identity, maintain parent–child relationships, deliver messages, distinguish running from waiting, propagate interruption, and decide who owns modification rights and completion rights. A parent task must also know which results are only reports from a subagent and which changes have already entered the shared workspace.

Codex’s multi-agent handlers and agent message delivery in the protocol make collaboration explicit state. Authorization must not replicate without limit down a thread tree. A parent agent may delegate a task, but that does not mean it can expand real-world permissions on the user’s behalf. A child agent may state what it needs, but cannot write its own request as the user’s consent. The separate classification of Guardian threads makes precisely the point that “another model process” is not enough to define a role.

From an engineering perspective, knowing when not to parallelize matters as much as knowing how. Shared files, database migration, publishing, and approval paths require clear ownership. Independent research, test matrices, or nonconflicting translation batches are better suited to parallelism. The Harness’s aim is not to maximize the number of active agents, but to keep dependencies, writes, and responsibility intelligible.

## X. The application owns meaning; the Harness owns continuity of action

OpenAI’s advice for an open Harness is clear: do not force every team to move its work into a general chat assistant. Let existing dashboards, editors, queues, maps, records, and approval flows remain in place, and bring the agent into software that actually bears the work. An application can provide its own business documents, data, tools, and MCP services, and decide which actions require human consent.[^15-codex-codex-platform]

This principle redistributes product responsibility. Codex app-server manages the agent loop, state, streaming events, tool execution, sandboxing, and approval protocol. The host application owns business semantics, source of truth, interface, identity, record systems, and operational boundaries. The Harness can know whether a tool call succeeded without knowing whether that success is correct in business terms. An application knows what an order, a medical case, or a security incident means, yet should not have to rewrite cancellation, tool-result reinjection, and context compaction itself.

Good embedding is not placing a chat box beside existing software. It maps agent state into the work itself: plans correspond to task queues, tool actions to business operations, approvals appear at meaningful decision points, results write back into system records, and failures leave explicit outstanding obligations. What people see should be “this change awaits publishing approval,” not merely “the model is thinking.”

## XI. Advantages, costs, and suitable contexts

The first advantage of the Codex route is reuse. One core improvement can serve the CLI, App, remote TUI, SDKs, and custom hosts; tool and approval semantics need not be rewritten for every interface. The second is observability. Structured Thread, Turn, and Item naturally support streaming UI, logs, replay, recovery, and remote control. The third is explicit boundaries. Clients, protocol, state, tools, and execution are connected through types, making compatibility problems easier to test.

The costs are just as real. One UI anomaly may require debugging across host, app-server, protocol, core, provider, and exec-server. Mainline changes quickly, so stable/experimental interfaces and schema versions must be governed. Strong types make small changes travel across many layers. Remote transport, event queues, and persistent state introduce distributed-systems problems in turn. An open Harness lowers the cost of inventing an agent runtime from zero, but does not eliminate product engineering.

Compared with the Claude Code snapshot, Codex is more willing to make the agent a protocolized platform owned by multiple products. Claude’s strength is weaving terminal interaction, tools, permissions, hooks, and collaboration experience into a highly productized organism. Compared with DeepSeek Harness, Codex’s primary replaceable boundaries are client protocol, tool runtime, and service layers. DeepSeek places model adapters, loops, sessions, approvals, and interfaces more thoroughly into one plugin-composition mechanism.

Codex’s engineering philosophy in August 2026 can be summarized as follows: **open a runnable, auditable, embeddable spine of Agent Harness capability; use protocol to maintain continuity of action; leave the meaning of work, the interface, and final authority to consent with host applications and people.** Models will continue to change, tools will continue to multiply, and clients will continue to vary. The platform’s task is to let them still speak of the same thread, the same turn, the same action, and the same evidence.

### Fixed reading paths

- `codex-rs/core/src/tasks/regular.rs`
- `codex-rs/core/src/session/turn.rs`
- `codex-rs/core/src/context/`
- `codex-rs/core/src/tools/router.rs`
- `codex-rs/core/src/tools/registry.rs`
- `codex-rs/protocol/src/permission_profile_intersection.rs`
- `codex-rs/protocol/`
- `codex-rs/app-server-protocol/`
- `codex-rs/app-server/`
- `codex-rs/core-plugins/`
- `codex-rs/exec-server/`
- `codex-rs/state/`, `codex-rs/thread-store/`, `codex-rs/memories/`
- `sdk/typescript/`, `sdk/python/`

[^15-codex-codex-platform]: OpenAI Developers, [Codex as a platform: build on the open agent harness](https://learn.chatgpt.com/blog/codex-as-a-platform), 2026-08-19.
[^15-codex-codex-open]: OpenAI Docs, [Open Source](https://learn.chatgpt.com/docs/open-source).
[^15-codex-codex-app-server]: OpenAI Docs, [Codex App Server](https://learn.chatgpt.com/docs/app-server) and [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk).

\newpage

# Chapter 15. DeepSeek Harness: Everything Is a Plugin

DeepSeek Harness is the latest of the three cases to become public, and the one that most explicitly calls itself a “harness.” Its official README summarizes the architecture in one sentence: “Everything is a Plugin.” This is not merely a slogan about support for third-party tools. The pinned source shows model adapters, the tool registry, session log, system prompt, default agent loop, approval, sandboxing, and application profiles all entering one plugin–service–event system.

## I. V4-Pro and the Harness: a same-day milestone

On August 13, 2026, DeepSeek-V4-Pro reached general availability, and the public DeepSeek Harness repository was created the same day. An update for V4-Flash two weeks earlier had already stated that its code-agent evaluation used the forthcoming Harness minimal mode. The most cautious interpretation is that DeepSeek placed model agent capability and a runtime environment open to public verification within the same delivery cycle.

This makes dsh more than a community UI. It carries model adaptation, reasoning intensity, the Responses API, tools, context, and evaluation conditions. A model release tells people that “V4-Pro can do agent work”; the Harness shows how that capability enters a runnable system.

## II. Cordis and reversible effects

Cordis gives dsh shared context. Plugins register services, typed events, and effects with that context. Effects are reversible: when a plugin scope exits, registrations, listeners, and resources are withdrawn according to their lifecycle. Hot reload or profile switching should not leave ghost tools or old services behind.

Reversibility is the half of plugin systems most often overlooked. Installing a capability is easy; unloading it safely is difficult. An old event listener that continues responding will execute actions twice. A stale disposer that deletes a new service of the same name will damage a running instance. Dsh spends considerable detail on entering and leaving agent/session IDs, creation notifications, and teardown order precisely so that dynamic composition does not damage identity.

The absence of an absolutely privileged core has philosophical implications as well. The default agent loop is merely a provider of the `Agent` service, and can be replaced by another implementation. Sessions, tools, and models are composed through seams too. The system’s identity depends not on one loop that can never be replaced, but on capabilities observing their shared contract.

## III. Profiles, bundles, and patch layers

Plugin granularity is too fine for a user to compose hundreds of parts by hand. Dsh therefore uses bundles to aggregate common capabilities, then uses profiles to form runnable products. `dsh-base` provides models, tools, persistence, sandboxing, approval, settings, credentials, and telemetry. Web-app and headless bundles add different forms of interaction on top.

A configuration patch layer permits defaults, deployment settings, and user settings to override one another layer by layer. It is better suited than a single configuration file to a shared foundation for multiple products, but raises the cognitive cost of answering “where did the final value come from?” Developers need to inspect effective configuration and providers, otherwise composability becomes configuration archaeology.

A profile is also a governance boundary. A Web UI can provide human approval, while headless automation may have no person present. The two cannot merely swap interfaces while retaining the same default permissions. A bundle should compose capabilities together with the corresponding policy.

## IV. ReactLoopAgent and the event waterfall

The default implementation, `ReactLoopAgent`, manages turns, steps, request preparation, and tool execution, while many behaviors are extended through an event waterfall. A step reads session-derived messages, system-prompt sections, and the currently registered tool schemas; prepares provider/model configuration; records a request header; and then dispatches as a stream.

Events are the main extension point. Input admission, pre-step work, requests, tool execution, result handling, error recovery, and turn boundaries all allow plugins to observe or rewrite. The advantage is that the core loop remains relatively narrow and new capability need not fork it. The risk is that once an event chain grows too long, final behavior is jointly determined by listener order.

Dsh mitigates this risk with types, waterfall return values, and explicit terminal dispatch. A model call is also bound to a precise adapter registration, preventing a hot-reload condition in which one adapter’s capability is used for resolution and another adapter actually receives the request. Such details show that it genuinely treats composability across time and space as an architectural theme.

## V. Append-only sessions and the model-visible invariant

The session log is dsh’s most distinctive part. Turns, steps, user messages, assistant messages, chunks, tool results, approvals, and usage are appended as events. Different projections serve the model, UI, recovery, forks, and telemetry.

“Model-visible means logged” is the key invariant. Any dynamic content sent to the model must be reconstructible from session events. If a plugin wants to inject new context into a later turn, it should leave an event through the agent/session mechanism, rather than temporarily changing a request and then disappearing. This gives up some arbitrariness in return for a consistent foundation for recovery and audit.

A fork can select the prefix of a completed turn and record lineage. Resume recovers from persisted events. The model does not see every log event: approval audit and chunks, for example, may serve only the runtime. But every message it does see can be traced back to the source of truth.

## VI. Capability seams: definition, provision, and consumption

Dsh separates replaceable capabilities into three roles. A service definition declares an interface; a provider implements it; a consumer uses it. A common consumer is a model-callable tool. Approval, for example, is not a special function of a particular UI, but a seam. Web, ACP, or another environment can provide the decision maker, while the tool pipeline acts as consumer.

The pattern forces extension authors to answer a complete set of questions: what is the capability called, who provides it, who consumes it, and how does it fail if missing? Writing only a tool button does not constitute a seam. Defining only an interface without a product entry point is not complete either.

The approval seam makes one-time judgments, fails closed when a provider is absent, and writes asked/decided to audit. The tool pipeline permits a pre-execute gate, monotonic guards, around-execute, and post-execute. Concurrency scheduling uses a bounded rolling pool. Exclusive calls form barriers. Persistent results are finalized in model order. At every point, “extensible” and “amenable to reasoning” are held together.

## VII. Advantages, costs, and suitable contexts

Dsh’s advantage is its exposed structure. Researchers can replace models, loops, sessions, or approvers and construct different profiles. The event log and reversible lifecycle suit long-running work, hot reload, and multiple clients. Capability seams give the plugin ecosystem a shared language.

The costs are learning curve and compositional complexity. To understand one action, a reader may have to cross a service definition, provider, consumer, event listeners, and configuration layers. Making everything replaceable expands the test matrix. Developer preview means current seams may still change incompatibly. For someone who only wants to write a short script, it may be too heavy.

It is best suited to two kinds of work. One is research on the Harness itself, requiring experiments with different loops, memory, tools, or policies. The other is building several agent products that seek a shared foundation but retain distinct profiles. If a project needs only one fixed model and a few tools, a thinner loop may be more economical.

DeepSeek Harness’s engineering philosophy can be summarized as follows: **do not make extension an exception around the core; make the core itself obey rules that are composable, reversible, and recorded.** It turns the Harness from “the thing wrapped around a model” into a system provisionally constituted by capability relationships.

### Fixed reading paths

- `docs/architecture.md`
- `packages/core/agent-loop/`
- `packages/core/tools/`
- `packages/core/session/`
- `packages/interaction/user-approval/`
- `packages/boot/app-boot/`

\newpage

# Chapter 16. Three Journeys for the Same Request

When we read the three systems separately, it is easy to be drawn into their own terminology: QueryEngine, RegularTask, ReactLoopAgent; permission context, protocol event, Cordis waterfall. Real comparison requires sending the same request through all three structures and observing where information changes form, where power pauses, and where evidence remains.

This chapter uses a controlled scenario:

> In an already open Git repository, change the default request timeout in `src/config.ts` from 30 seconds to 45 seconds, update the relevant tests, and run the targeted tests. Do not commit and do not change any other behavior.

This is not a ranking of measured performance, but a structured itinerary derived from pinned source code. We assume that all three systems have file-reading, editing, and shell tools, and that the model correctly understands the task. This temporarily excludes differences in model intelligence, allowing us to observe the Harness.

## I. The shared route

Whichever system is used, the task passes through at least nine stations:

1. Receive the user message;
2. Identify project rules, working directory, and current permissions;
3. Assemble the model request and visible tools;
4. The model decides first to search for the definition and tests;
5. Read-only tools return evidence;
6. The model proposes an edit;
7. The Harness validates and executes the write;
8. The model proposes a test command, jointly handled by policy, approval, and sandbox;
9. Tool results enter the session, and the model summarizes the change and verification.

The differences lie not in whether these stages exist, but in which objects carry them, how they are extended, and how they are presented to people.

## II. Claude Code: a journey through a product pipeline

The user message first enters the long-lived `QueryEngine`. The engine holds current messages, cache, and usage. `submitMessage` starts the asynchronous `query` generator. The query loop reads project context and history, assembling the model request from a tool pool filtered by feature gates and deny rules. The tool set is sorted stably to preserve the cache prefix as far as possible.

The model may propose two read-only calls at once: search for the `timeout` definition and search for relevant tests. Tool orchestration recognizes that they are adjacent and concurrency-safe, and runs them in parallel. The execution service performs schema and tool-level input validation, streams back search progress, then generates tool-result messages. The asynchronous generator yields these events, allowing the React/Ink interface to update immediately.

In the second step, the model reads the target file and test fragment from the search results. It then proposes an edit. Because a write tool does not belong to a concurrency-safe group, it becomes a serial boundary. Permission context decides whether the current mode permits it. If a question is needed, the interactive handler may wait simultaneously for local UI, remote, or a hook; the first valid decision completes the request. After the edit executes, its result returns to message history.

The model then generates the targeted test command. The shell tool again passes through validation and permission flow, while process output streams to the interface. After tests pass, the query loop receives a stop reason, checks hooks, pending input, and turn limits, and finally generates a summary. The summary should state the files, test command, and absence of a commit. The UI can also show the diff and history.

The feature of this route is “continuity of experience.” Model streams, tool progress, permissions, and UI are connected by the generator and service pipeline. The user sees a living collaboration rather than a list of protocol objects. The cost is that explaining why one call happened may require crossing engine, query, tools, services, permission handlers, and feature gates.

## III. Codex: a protocol journey through an open platform

In Codex, a request can enter through `codex exec`, an SDK, or a host product’s app-server client. If it is a long-lived product workflow, the host first holds a Thread, then starts a Turn. Messages, tools, diffs, and approvals flow to the interface as Items. In Core, `RegularTask` emits TurnStarted, while `run_turn` uses turn context and step-scoped context to assemble a request. `AGENTS.md` in the project, the current environment, and this turn’s `model_visible_specs` form a consistent world visible to the model.

The model’s search or read action arrives as a response item. `ToolRouter` converts it into an internal `ToolCall`, and `ToolRegistry` finds the runtime and handler. Whether the two read-only tools can run in parallel depends on registered capability and the semantics of their concrete runtimes. In any case, calls and results are presented through Core events to a TUI or app-server client.

The edit enters the patch handler. User authorization, tool policy, and permission profile first constrain the candidate scope. If policy requires review, the unified approval path selects a user or Guardian reviewer and sends the request through the protocol to the client. Once allowed, the tool still runs inside the configured sandbox scope. Approval says “this modification may be made.” Capability intersection says “a subtask may not expand permissions by borrowing them.” OS isolation says “even if the tool fails, it can affect only these paths.”

The test command likewise passes through shell policy, approval, and sandboxing. Process output becomes structured events, while Core retains turn state. Once testing finishes, the model receives results and generates a final account. After `run_turn` returns, `RegularTask` checks the input queue. If the user added “also check the Windows configuration” during execution, the task may continue into another turn; otherwise it ends and emits completion state.

The characteristic of this route is “the same facts across surfaces, while the host owns the meaning of work.” TUI, IDE, desktop applications, or a business console may display a diff differently, but all receive the same tool, approval, and state through the protocol. The host application then maps these states onto its own tasks, records, and approval flows. Debugging follows client–app-server–protocol–core–runtime–exec-server: more layers, but clearer boundaries.

## IV. DeepSeek Harness: a journey through an event waterfall

In dsh, a user message first becomes a session event. The Agent admits the input from the inbox and opens a durable turn. At step start, `ReactLoopAgent` derives model messages from the log, reads system-prompt sections and currently registered tool schemas, and allows plugins to add to or rewrite context through the event waterfall.

Provider/model configuration is prepared by `ctx.llm.prepareCall()` using an exact adapter registration. The request header records the actual route and default source. After the model proposes search calls, the agent-loop tool scheduler parses parameters. Parallel-safe calls enter a bounded rolling pool. Even if results finish in a different order, they are finalized in model-call order and written into the session.

An edit call passes through `tools/pre-execute`, registered guards, `tools/execute`, and `post-execute`. If policy returns `ask`, the approval seam looks for a provider in the current profile. A Web profile can present a request to a person. If there is no provider, it fails closed. Asked and decided enter the log, but the next model turn sees only the edit tool’s final allowed or denied result.

The shell test executes in a sandbox and uses the approval seam again if it needs escalation. Model chunks, complete assistant messages, tool calls/results, and turn and step boundaries all enter the append-only event stream. When test results arrive, a new step derives context from the log again. When no obligation remains outstanding, `turn/end` is appended and the agent returns to idle.

The characteristic of this route is “every stage can become a plugin seam.” Models, loops, approval providers, or session persistence can be replaced, and policy can be added along the waterfall. The cost is that final behavior belongs to the composition of the entire profile; no one can infer every deployment only from the default loop.

## V. Three locations for the same concept

| Question | Claude Code | Codex | DeepSeek Harness |
|---|---|---|---|
| Cross-turn center | `QueryEngine` product state | Thread/Turn/Item + session/task/core | Agent + append-only Session |
| Loop driver | `query` asynchronous generator | `RegularTask` / `run_turn` | `ReactLoopAgent` turn/step |
| Tool entry | Tool pool + orchestration/execution | `ToolRouter` + `ToolRegistry` | `ctx.tools` + pipeline |
| Concurrency tendency | Contiguous concurrency-safe grouping | By runtime/tool semantics | Bounded rolling pool + exclusive barrier |
| Approval | Multi-channel resolve-once | Centralized policy/reviewer | Replaceable approval seam, fail closed |
| Main extension mechanism | Feature gate, hook, service | exec/SDK/app-server, protocol, plugin/registry | Cordis plugin, event, service seam |
| Main evidence form | Product messages and UI events | Protocol events, logs, and test evidence | Append-only session events |

The table shows centers of organization, not exclusive functionality. Claude also has protocols; Codex also has product services; DeepSeek also has a UI. The difference is which structure bears the final authority to explain.

## VI. Three typical failures

The characteristic risk of a Claude Code–type system is **product-state entanglement**. A feature gate, remote handler, or UI mode changes a tool and permission path. Unit tests cover the core loop but not the real composition. The remedy depends on end-to-end scenarios, logs of decision sources, and fewer implicit switches.

The characteristic risk of a Codex-type system is **protocol semantic drift**. Core has produced a new state, but an old client ignores or misdisplays it. A partial failure has clear information on the server, while the interface shows only a generic error. The remedy depends on version compatibility, strict event contracts, and cross-client consistency tests.

The characteristic risk of a DeepSeek-type system is **plugin-composition failure**. Each plugin is correct in isolation, but a profile lacks a provider, listener ordering changes, or a hot-reload lifecycle leaves a race. The remedy depends on dependency declarations, fail-closed defaults, reversible effects, and profile-level integration tests.

All three share one danger: a model summary that exceeds the evidence. It says tests passed when none ran, ignores edits that already occurred when a command failed, or goes around a user denial by another route. No matter how elegant an architecture may be, the final acceptance principle is the same: inspect the diff, check the actual test command and exit status, and state unverified items.

## VII. The philosophy revealed by one journey

This simple task changes only one number, yet passes through many mediations of perception, type, permission, operating system, and record. The model’s “intent” does not rule the world directly, nor does a person’s one request prescribe every step in advance. Action is negotiated by the system through time.

Claude Code makes that negotiation into a continuous product experience. Codex makes it into an open protocol platform that business applications can own. DeepSeek Harness makes it into composable events and services. These are not three coding styles headed toward one endpoint, but three choices about order: organic integration, a protocol platform, and a plugin society.

The real lesson is not to take sides, but to recognize one’s own problem. If you are building a terminal product, attend to the interaction realities Claude reveals. If you want to embed an agent in an existing product and support multiple clients, learn from Codex’s division of application responsibility, protocol, and execution boundaries. If you want the runtime itself to be a research and ecosystem platform, understand DeepSeek’s reversible composition. A fourth kind of Harness will likely borrow from all three, but must choose a clear center of organization.

\newpage

# Part V — The Human: Who Harnesses Whom?

\newpage

# Chapter 17. Humans Are Not Supervisors Outside the Loop

Agent architecture diagrams like to draw a closed loop: a model calls tools, and tools return results; a person supplies a goal from outside the loop through an arrow and occasionally presses a button at an approval node. The drawing is convenient, but it conceals the real human–machine relationship. People do not merely supervise from outside. Goals, defaults, tools, permissions, testing standards, and the meaning of “complete” are all placed into the system by people in the first place.

## I. One person can have four roles

A **principal** states the result to be achieved and decides which trade-offs matter. An **operator** configures the environment, provides credentials, answers questions, and handles exceptions. A **reviewer** checks diffs, tests, and sources, deciding whether to accept. An **affected party** bears the consequences of system action; this may be a user, colleague, customer, or someone who never joined the session.

The four roles need not belong to the same person. A manager may commission a change, an engineer operate the system, a security team review it, and an end customer be affected. An approval UI designed only around the user at the present terminal cannot automatically represent everyone else’s interests.

This requires a Harness to record roles rather than use “human” as a generic label. Who may approve network access, who can accept a change in product requirements, and who can consent to processing customer data may have different answers. Giving every decision to the person nearest the button creates false authorization.

## II. The misleading idea of “human in the loop”

Human-in-the-loop readily suggests that a system is controllable so long as someone clicks somewhere. The real questions are at which moment a person appears, what information that person sees, what choices they possess, and whether their decision can change subsequent action.

If a person sees one omnibus confirmation only after the model has written large amounts of code, correction is too costly. If the system asks about every file read, attention is exhausted by noise. Effective intervention points usually lie at goal ambiguity, permission escalation, irreversible action, insufficient evidence, and divergence among plans. Low-risk exploration should be automatic. High-impact action should be previewable. Long tasks should allow steering midway.

People are not invariably more correct either. An operator may misunderstand a command. A reviewer may overlook something. Organizational default policy may be stale. The design goal is not to make people a backstop for the system, but to make models, rules, sandboxes, tests, and professional judgment check one another.

## III. Questions, approval, interruption, and takeover

People enter an agent process through four basic actions.

**Questioning** resolves ambiguity of goal or fact. A good agent asks only questions that would materially change the route, and investigates first when it can do so safely. **Approval** gives limited authorization for a specific capability and consequence; it should not be read as endorsement of the final result. **Interruption** stops the production of further action, while the system must still converge work that has already begun. **Takeover** allows a person directly to modify a file, run a command, or complete an external operation, then return the new state to the agent.

Takeover is often overlooked. Real collaboration is not a matter of the agent working to the end or failing completely. A person may manually correct a critical point, then let it continue testing. The Harness should detect environmental change, update context, and avoid overwriting the person’s modification. Treating people as co-operators who can actively act is more faithful to reality than treating them as approval APIs.

## IV. Attention is a finite resource

Every approval, progress review, and result check consumes attention. When a system outsources all risk judgment to people, it may appear to retain control while actually creating cognitive denial of service. After a succession of low-value prompts, people form clicking habits, and genuinely dangerous requests become more likely to pass.

An attention budget should be designed like token and concurrency budgets. Similar low-risk actions can be handled automatically by clear rules. Requests should be consolidated without concealing independent risks. Progress updates should appear only at milestones, divergences, and blockers. Final reports should prioritize results, evidence, and unverified items rather than restating the entire reasoning process.

Interfaces should also support layered reading. Busy users first see a summary and risk. Reviewers can expand diffs, commands, and raw logs. Transparency does not mean dumping every internal event onto the screen; it means making crucial evidence reachable when needed.

## V. Shared control, not fantasies of mastery and subordination

People are not all-knowing masters forever holding every rein, nor are models digital employees completing work independently. Both rely on the local world a Harness supplies. A user may not know a tool’s side effects. A model may not know organizational context. System designers influence both in advance through defaults.

The more honest relationship is shared control. People retain goals and high-impact judgment. Agents explore within boundaries and bear obligations to explain. The runtime enforces ceilings on capability. Evidence enables later review. No party possesses a complete view, so control comes from mutual constraint rather than one subject’s absolute command.

As agents grow stronger, people should not simply exit the loop. They should move from low-level operation toward boundary design, exceptional judgment, and result acceptance. A good Harness does not make people appear less and less; it makes each appearance more meaningful.

\newpage

# Chapter 18. Trust, Explanation, and Responsibility

People often discuss whether to trust an agent in terms of success rate. But trust is not “it is right most of the time.” Even a system with a high success rate is not suitable for broad authority if its failures are invisible, consequences enormous, and interruption impossible. Conversely, a system that can err but honestly exposes uncertainty, preserves evidence, and supports recovery may be more worthy of delegation.

## I. Trust is a calibrated expectation

A trustworthy relationship requires users to form roughly accurate expectations of a system’s capabilities and boundaries. Excessive promotion creates overtrust. Frequent meaningless denial creates avoidance behavior. Occasional silent overreach destroys calibration.

A Harness can aid calibration in four ways: show scope before action, distinguish plans from completed facts while running, provide verification evidence at the end, and state whether the status is unknown on failure. Reliability is not only making fewer errors; it also includes letting people know when not to trust a result.

A model’s confident tone should not become evidence. A final answer may say “the tests passed,” but calibrated trust comes from the concrete command, exit code, and corresponding version. If only partial tests ran, the system should state the scope of verification.

## II. What logs can prove

Logs can prove what a system recorded, not necessarily that reality fully occurred. A terminal log showing a command returned zero can support “the process reported success,” but not prove the experience of users after deployment. A patch event proves that a tool attempted to apply a change; file state must confirm whether it all took effect. A model-request log proves that context was supplied, not that the model truly “understood.”

Evidence has levels. Event records are suited to reconstructing control flow. Raw tool output is suited to verifying execution. External-system receipts are suited to verifying remote effect. Independent tests and human acceptance are suited to verifying the goal. A responsible log cannot package lower-level evidence as a higher-level conclusion.

Logs can also be missing or selectively presented. Compaction removes detail. The UI shows only summaries. Telemetry sampling omits events. A Harness should mark truncation, projection, and source, so reviewers know that what they see is not an omniscient view.

## III. Explanatory interfaces and false certainty

Explanation is not producing longer text about reasoning. A model-generated rationale may be post hoc narration or may disclose sensitive information, while still failing to prove the causality of an action. For an action system, more useful explanation is structured: what the goal is, which files and results it relies on, what it is about to do, why it needs additional permission, what evidence exists after execution, and what remains unknown.

Green checkmarks are especially apt to create false certainty. A command executing successfully, a test passing, and a task being complete are three different judgments. If an interface gives all three the same color and language, users will mistake local technical success for achievement of a business goal.

A good explanation supports counterfactual questions: what can still be done if network permission is denied? Why modify this file rather than another? After a test failure, which modifications already exist? Such explanations directly support a person’s next judgment.

## IV. Responsibility must not disappear along the call chain

Organizations readily form responsibility drift. The user says the model recommended it. The model came from the product. The product says the user approved it. The tool says it merely executed parameters. The platform says it only provides infrastructure. Every layer truly participated in action, yet each points responsibility elsewhere.

Responsibility should be allocated by capacity for control. The model provider is responsible for the model and its safety capabilities. Harness designers are responsible for default permissions, interfaces, and records. Organizational administrators are responsible for deployment policy and credentials. Operators are responsible for concrete authorizations they are capable of understanding. The ultimate business owner is responsible for adopting results. Responsibility can be layered; it cannot evaporate.

People should not become a “moral buffer” either: a system asks a low-power operator to click one confirmation when information is insufficient, then assigns that person all responsibility after an incident. Informed authorization requires understandable information, real choice, and authority proportionate to consequences.

## V. The minimum commitments of a trustworthy Harness

A trustworthy Harness should make at least these commitments: it will not write a plan as fact; it will not treat denial as an error to work around; it will not portray cancellation as rollback; it will not describe partial testing as comprehensive acceptance; it will not let one approval expand without limit; it will not make a subagent a black hole of responsibility; and it will not delete crucial constraints through compaction.

These commitments will not make a system incapable of error. They make error still intelligible, bounded, and repairable. Trust is grounded not in an agent’s resemblance to a person, but in a system’s preservation of factual boundaries under uncertainty and failure.

\newpage

# Chapter 19. Harnesses in Organizations

When an individual uses an agent in a terminal, many boundaries depend on personal judgment: which repository may be written, which command is safe, whether a result is acceptable. Once agents enter teams and enterprises, these judgments cannot live only in personal habit. The Harness becomes organizational infrastructure, connecting identity, policy, credentials, code review, telemetry, and compliance.

## I. From a personal CLI to an organizational runtime

The default unit of a personal CLI is one local session. Organizations care about projects, teams, environments, and domains of responsibility. Who may run an agent in a production repository, which models may process particular data, which dependency image remote tasks use, and which tests and reviews generated changes must pass all require shared configuration.

This does not mean centralizing everything. A sound structure layers platform-level prohibitions, organizational defaults, project rules, and user choices. The platform guarantees hard boundaries. Teams own local processes. Individuals can still adjust models and tools within safe limits. Like code, policy should be versioned, reviewed, and reversible.

An open Harness also supplies another division of labor: the application owns business semantics and system records, while the Harness owns the agent loop and constrained execution. A security console can let Codex read events, call investigative tools, and produce response recommendations, while the original console retains case state and final approval. A customer-service system can let an agent query orders and draft actions without moving order facts into a general chat. The key to organizational agent adoption is not finding one interface to replace all software, but deciding which existing systems remain sources of truth and which action capabilities enter through the Harness.

## II. Credentials are organizational capabilities on loan

The tokens, cloud accounts, and service identities used by an agent are not ordinary configuration strings; they are organizational capabilities. Credential injection should be minimized by task and tool and kept out of model context. Logs should be redacted. Subagents should not inherit automatically. Temporary credentials should expire when a task ends.

Tools can hold secrets in place of models. The model proposes “read the issue”; a connector uses a token inside a controlled environment and returns only necessary data. In this way, even if prompt injection affects the model, it is difficult to extract credentials directly. The permission system controls whether a call may be made. The credential service controls under what identity it is made. The external API audits actual behavior.

## III. The two sides of telemetry and compliance

Organizations need to know agent usage, failure rates, approvals, and exceptions in order to improve systems and investigate incidents. But complete prompts, source code, and tool output may contain trade secrets and personal information. Telemetry cannot collect without limit in the name of “observability.”

Purpose should be defined first, then fields, retention periods, and viewers decided. Performance indicators may be sampled. Security audit should retain necessary action metadata. Sensitive text should be kept locally or encrypted wherever possible. Users should also know which events leave their machine. Traceability and privacy are not opposing switches; they are a problem of data minimization.

## IV. Automation creates governance debt

Teams readily add repeatedly approved commands to an allowlist, mark test failure to be ignored, or make broad network access the default. Every exception has an immediate rationale, yet over time they accumulate governance debt: no one remembers why a rule exists, nor knows whether it remains safe after model, tool, and environment changes.

Governance debt should be managed like technical debt. Rules should have owners, rationales, creation dates, and review intervals. High-privilege exceptions should have usage statistics. Unused connectors can be removed. Key evaluations should be rerun before a model upgrade. Once a default enters the workflow of hundreds of people, it is no longer a small configuration.

## V. Who owns the defaults?

The default model determines cost and capability. Default effort determines waiting. The default sandbox determines risk. Default context determines which organizational knowledge enters the model. Default telemetry determines what is recorded. Real organizational power often hides in defaults, not in obvious approval buttons.

Defaults should be jointly governed by those able to bear their consequences. The security team cannot decide the development experience alone. The product team cannot relax data boundaries alone. Procurement cannot choose a model only by token price. Engineering, business, security, privacy, and actual operators must all participate.

The mark of mature organizational adoption of agents is not the highest employee usage rate, but the ability to answer: which work is suitable for delegation, which application owns the factual record, which evidence counts as completion, how work is stopped and recovered when something goes wrong, and who may change the operating rules. The Harness turns these answers into code and configuration, and turns organizational values into institutions executed automatically each day.

\newpage

# Chapter 20. Skills, Labor, and Education

Agent coding is often described as “not needing to write code anymore.” The phrase can both underestimate the change and overstate replacement. What is automated first is a combination of operations: searching files, generating boilerplate, running commands, and moving information. Human work has not disappeared; it has shifted toward defining goals, designing environments, judging evidence, and bearing responsibility.

## I. Is it operation or judgment that is replaced?

An engineering task contains actions that can be mechanically executed, as well as judgment about circumstances. The better agents become at the former, the more easily people assume the latter is complete as well. An agent may rapidly generate migration code, for example, while knowing nothing of maintenance windows, customer compatibility commitments, or a team’s capacity to maintain it.

Models will gradually learn more patterns of judgment, but organizational values and real consequences cannot be inferred from code alone. The distinctive human position should not rest on the comfort that “AI will never be able to do something.” It should rest on rights and responsibility: who is entitled to change a goal, who represents affected parties, and who is willing to answer for adopting a result.

## II. From writing code to designing verification loops

The important output of future engineers will not be only code, but also environments in which agents can work reliably: clear project rules, repeatable tests, narrow tools, stable development containers, observable logs, and safe release paths.

Even the strongest model repeatedly loses its way in an ambiguous project. A project with clear structure, fast tests, and explicit constraints amplifies model capability. Agents therefore reward good engineering hygiene while exposing tacit processes previously maintained by individual memory.

An engineer’s core loop expands from “understand–write–test” to “define goals–design context–delegate exploration–review evidence–repair the system.” Code reading remains important, because one who cannot read cannot judge an agent’s changes. Command-line knowledge remains important, because one who cannot understand processes and paths cannot assess tool behavior.

## III. New foundational literacies

The first is **reading logs**: distinguishing model statements, tool output, system events, and real-world acceptance. The second is **setting permissions**: understanding capabilities, authorization, and sandboxes rather than using full automation as a substitute for design. The third is **building tools**: refactoring high-risk general commands into narrow, verifiable interfaces. The fourth is **managing context**: knowing how source, scope, caching, and compaction affect judgment. The fifth is **designing evaluation**: judging systems through real tasks, cost, time, and failure shape, not only one successful demonstration.

These literacies do not belong only to programmers. Product managers must define completion criteria. Designers must handle state and approval. Legal and security staff must understand events and credentials. Managers must be responsible for defaults. Agent Harnesses are turning knowledge of software operation into a general work literacy.

## IV. How to learn an unfamiliar Harness

The most effective method is not to begin with a list of UI functions, but to trace one minimal turn.

First find the input entry point and long-lived state object. Then find where the model request is assembled and which tools are actually visible. Follow one read-only tool through registry, router, executor, and result. Follow one write tool through policy, approval, and sandbox. Finally, inspect how events are saved, how cancellation converges, and how recovery continues.

Then draw two diagrams: a control-flow diagram answering how the program proceeds, and a responsibility-flow diagram answering who proposes, allows, executes, and verifies. Next, compare different systems with the same task rather than first accepting their own nomenclature.

Source-code reading must retain evidentiary boundaries as well. Code existence does not equal production enablement. Passing unit tests does not equal product integration. Official documentation does not equal the current pinned commit. Separating fact, interpretation, and judgment into layers is the most important methodological training for learning agent engineering.

## V. Education should not aim to train prompt operators

If a course teaches only “write a good prompt,” students will mistake model capability for system capability. A better exercise is to implement a minimal Harness by hand: a message loop, two tools, schema validation, one-time approval, an append-only log, cancellation, and simple compaction. Then deliberately create problems of concurrency, partial failure, and recovery.

Students will discover that the hardest part is not calling a model API, but defining boundaries and keeping facts consistent. This understanding is more transferable than remembering the commands of any particular CLI. Models and products will change rapidly; questions of time, power, evidence, and people will not disappear.

The genuinely scarce skill in the agent era is not typing faster than a model. It is turning vague wishes into verifiable work, placing powerful capability in structures that can bear responsibility, and still asking when automation gives a beautiful answer: where is the evidence, who is affected, and what remains unfinished?

\newpage

# Conclusion: Designing a Fourth Kind of Harness

Claude Code, Codex, and DeepSeek Harness do not supply one uniquely correct answer. Claude Code shows how a product can grow into an organism around the frictions of real collaboration. Codex shows how an open Harness can enter multiple surfaces through protocol while allowing host applications to own the meaning of work. DeepSeek Harness shows how the core itself can become a composable, reversible plugin society.

A fourth kind of Harness should not simply add the functions of all three. It must first choose its center of responsibility: whom it serves, in which environment it acts, and who bears failure. It should then maintain a set of principles capable of crossing model generations.

First, **explicit state**. Goals, turns, steps, running tools, and end reasons must not be hidden only in natural language.

Second, **separation of candidate and action**. The model proposes a tool call; types, policy, approval, and execution jointly decide whether it becomes real.

Third, **layered authorization**. Tool visibility, policy allowance, human approval, and sandbox capability are independent of one another. No layer may pretend to substitute for the others.

Fourth, **reversibility first**. Preview, checkpoints, and local modifications come before expansion of scope. Irreversible actions require stronger evidence and narrower authorization.

Fifth, **what is model-visible must be reconstructible**. Dynamic context should trace back to log sources. Compaction must not delete crucial constraints. Recovery must not write the unknown as failure.

Sixth, **protocol carries facts, not hallucinations**. Plans, progress, tool results, and completion state must be separate. Clients may differ, but factual semantics must remain consistent.

Seventh, **extension obeys the same institution**. Plugins, hooks, MCP, skills, and subagents must not bypass permissions, logs, cancellation, and lifecycle.

Eighth, **human attention has a budget**. Interrupt only where judgment is truly needed. Provide concrete consequences and alternatives. Let final evidence be read in layers.

Ninth, **verification outranks self-report**. Code diffs, command exits, tests, and external acceptance each have their own evidence grades. Do not let one model sentence saying “complete” erase the boundary.

Tenth, **responsibility is not outsourced to intelligence**. Defaults have owners. Approval must be informed. Subagents have parents. Organizations must be able to explain why they granted a particular capability.

Eleventh, **the application owns meaning; the Harness owns continuity**. A runtime can unify threads, turns, tools, approvals, and sandboxes, but business facts, system records, interface semantics, and final authority to consent must have clear hosts. A general agent should not consume an organization’s existing structure of responsibility through chat text.

These principles point to a form of autonomy that is bounded yet stronger. Agents can explore boldly in reversible, observable spaces and stop to negotiate at high-impact boundaries. People need not direct every step, yet retain decision-making authority over goals, values, and consequences. Operating systems and policy trust no party to be correct forever. Logs allow later participants to understand what happened again.

From Claude Code in February 2025 to DeepSeek Harness in August 2026, models moved from hybrid reasoning toward long-horizon tool collaboration, multimodal computer use, and multi-agent systems. The Harness did not become thinner as a result. Instead, it absorbed more time, power, and organizational structure. This is not a temporary condition caused by immature intelligence. As long as action occurs in a shared world and people bear its consequences, institutions will not become obsolete as intelligence improves.

That pause before the terminal, waiting for approval, can now be understood anew. It was not a second in which model capability was forcibly suspended. It was a second in which multiple subjects and system boundaries briefly aligned: the model proposed a possibility, the runtime stated conditions, the person judged meaning, the sandbox limited consequences, and the log prepared to remember.

We are never designing only a program that can write code. We are designing a new shared working relationship. The true measure of a Harness is not how far it can make a model run, but whether, after the model has gone far, people still know where it went, what it changed, and can decide whether to keep going together.

\newpage

# Appendices

## Appendix A. A Source-Reading Map for Three Systems

The paths below are arranged in the order “entry point, then loop, then boundary.” Do not try to understand an entire repository at once. Choose one minimal request and take notes along its call chain.

### A.1 Claude Code local snapshot

Research sample: a read-only Claude Code source snapshot retained locally by the user. This book discloses only a pinned commit and necessary relative source paths; it does not disclose a personal-machine directory or redistribute the snapshot.

1. `src/QueryEngine.ts`: cross-turn state, message submission, and entry point for external calls.
2. `src/query.ts`: model stream, tool loop, compaction, stopping, and max-turns.
3. `src/tools.ts`: base tool pool, feature gates, deny filtering, stable ordering, and MCP merging.
4. `src/Tool.ts`: tool schemas, permissions, and concurrency types.
5. `src/services/tools/toolOrchestration.ts`: contiguous concurrency-safe groups and serial boundaries.
6. `src/services/tools/toolExecution.ts`: input validation, permissions, streaming execution, and result messages.
7. `src/hooks/toolPermission/PermissionContext.ts`: permission context.
8. Interactive, coordinator, and swarm-worker permission handlers: multi-channel decisions and upward reporting.

Evidentiary limit: this directory is not an official open-source release. It is used only for local structural research; no large implementation passages are copied, packaged, or redistributed. Product facts should be verified against Anthropic announcements and official documentation.

### A.2 OpenAI Codex

Official repository: [OpenAI Codex repository](https://github.com/openai/codex). The pinned mainline commit for this book’s revised edition is `c9b19deb09c1841ce7acc33ddb96276030936a29`, dated 2026-08-23. The comparison baseline is `85fc4def358b7df21883e72ae8dda43a0f572f32`, dated 2026-08-15. The latest stable release at the time of reading was `rust-v0.149.0`.

1. `codex-rs/core/src/tasks/regular.rs`: how an ordinary task drives a turn.
2. `codex-rs/core/src/session/turn.rs`: the request and loop of one turn.
3. `codex-rs/core/src/context/`, `session/`: context injection, sessions, and turn context.
4. `codex-rs/core/src/tools/router.rs`: model-visible specs and response items to internal ToolCall.
5. `codex-rs/core/src/tools/registry.rs`: tool identity, exposure, runtime, and handler.
6. `codex-rs/core/src/tools/approvals.rs`, `core/src/guardian/`: unified approval and automatic review.
7. `codex-rs/protocol/`, `app-server-protocol/`: event and schema contracts between clients and core.
8. `codex-rs/app-server/`: Thread, Turn, Item, long-lived services, and multi-client entry points.
9. `codex-rs/core-plugins/`, `codex-rs/ext/`: plugins, skills, goals, memories, and history notes.
10. `codex-rs/exec-server/`, `codex-rs/sandboxing/`: remote execution, capability negotiation, and OS boundaries.
11. `codex-rs/state/`, `thread-store/`, `memories/`: projects, threads, recovery, and long-lived state.
12. `sdk/typescript/`, `sdk/python/`: respectively enter the Harness through `codex exec`/JSONL and app-server/JSON-RPC.

Evidentiary limit: the Apache-2.0 repository supports analysis of the CLI, SDK, app-server, and local execution kernel. An official OpenAI article dated 2026-08-19 says that the same open-source Harness drives experiences including the App, CLI, and IDE. However, the IDE extension and Codex cloud themselves are not open source, and model access and hosted services cannot be inferred from this repository. A mainline snapshot is not the same as a stable release.

### A.3 DeepSeek Harness

Official repository: [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness). This book’s pinned commit is `47f943859bef60e4160492346772ded9b24f765a`.

1. `docs/architecture.md`: an overview of the plugin tree, profiles, turns/steps, sessions, and seams.
2. `packages/core/agent-loop/src/agent.ts`: the default `ReactLoopAgent`.
3. `packages/core/agent-loop/src/index.ts`: service registration, configuration, and prompt variables.
4. `packages/core/agent-loop/src/tools.ts`: bounded concurrency, barriers, and result finalization.
5. `packages/core/tools/`: tool pipeline and extension gates.
6. `packages/core/session/`: append-only log, projections, resume, and fork.
7. `packages/interaction/user-approval/`: one-time approval seam and audit events.
8. `packages/boot/app-boot/`, bundles, and profiles: how products are composed from plugins.

Evidentiary limit: the project is MIT-licensed but remains in developer preview; boundaries in the pinned commit are not promises of future compatibility.

## Appendix B. Glossary of Key Concepts

| Concept | Definition in this book | Common misunderstanding |
|---|---|---|
| Agent | An operational relationship in which a model is maintained through context, tools, permissions, history, and goals | Equivalent to the model itself |
| Harness | An operating institution that turns a model’s candidate actions into bounded real-world action | Merely API glue or UI |
| Turn | An action boundary formed around a batch of input; may contain multiple steps | Equivalent to one assistant message |
| Step | One model request and the tool work it triggers | Equivalent to the entire user turn |
| Tool call | A structured candidate action proposed by the model | The action has already occurred |
| Tool result | A protocol result after execution, denial, cancellation, or error | Only successful output counts as a result |
| Registry | A runtime directory of current tool implementations and identities | The list of tools necessarily visible to the model every turn |
| Router | Normalizes a model response item and passes it to a handler | The executor itself |
| Approval | Limited authorization for a concrete action | Permanent trust or endorsement of final quality |
| Sandbox | An enforced ceiling on actual process capability | A policy system that understands business risk |
| Session | A persistent container for goals, events, history, and outstanding obligations | An array of chat text |
| Event log | A record appended as facts and used to reconstruct different projections | Every word visible on screen |
| Projection | A model-message, UI, or audit view generated from events | The only form of raw fact |
| Compaction | Re-narrating old history for subsequent work | Lossless compression |
| Prompt cache | Computational reuse of a stable request prefix | A model’s long-term memory |
| Hook | Observation or intervention at a fixed lifecycle point | A plugin that may arbitrarily bypass core rules |
| Skill | A domain workflow and material loaded for the model on demand | New model weights |
| MCP | A standard connection protocol for external tools and resources | Automatically safe or automatically trustworthy |
| Subagent | An independent execution unit delegated by a parent task | Automatically possesses all permissions of its parent agent |
| Steering | New guidance entering while a task is running | Forcibly and immediately rewriting real actions already executing |

## Appendix C. Version, License, and Time Boundaries

| System | First public milestone | Source cross-section used in this book | License boundary |
|---|---|---|---|
| Claude Code | Limited research preview 2025-02-24; GA 2025-05-22 | Official-repository commit `2d5c1b…`; local leaked snapshot `4b9d30…`, 2026-03 | The local official license reserves all rights; a leak is not open source |
| Codex | CLI 2025-04-16; cloud 2025-05-16; open-Harness platform positioning 2026-08-19 | Mainline commit `c9b19d…`, 2026-08-23; stable release `rust-v0.149.0` | Repository is Apache-2.0; CLI/SDK/app-server are open source, while IDE/cloud and model/hosted services are outside the repository |
| DeepSeek Harness | Public repository 2026-08-13 | Official repository commit `47f943…`, 2026-08 | MIT; developer preview; compatibility may break |

Three rules govern citation. First, a product release date is not the same as the current source version. Second, an open-source repository does not mean every product under the same brand is open source. Third, a third party’s acquisition of code does not create a license from the original copyright holder.

The model timeline selects only milestones that alter Harness design; vendor benchmarks are not directly compared across systems. To reproduce an experiment, one must record the model snapshot, effort, maximum steps, tool schema, environment, context strategy, Harness commit, and cost together.

## Appendix D. An Exercise Path for Implementing a Minimal Harness from Scratch

This exercise does not aim for production readiness. Its purpose is to encounter the book’s problems firsthand.

### D.1 Stage One: the closed loop

Implement three message types—user, assistant, and tool—one model request, and two read-only tools: list a directory and read a file. Require tool calls to use schemas, and have unknown tools and invalid parameters produce structured results. Acceptance criterion: through several steps, the model can answer a question requiring it to read two files.

### D.2 Stage Two: action and authorization

Add patch and shell. Before writing, display the target and diff. Have shell return allow, ask, or deny according to rules. Always constrain execution to a temporary workspace. Acceptance criterion: after denial, the model receives a clear result and does not attempt an equivalent bypass; approval is valid only for the current call.

### D.3 Stage Three: events and recovery

Write every turn, assistant message, tool call/result, and approval to append-only JSONL. Model context may be projected only from the log. Kill the process midway, then recover from the last complete boundary. Acceptance criterion: completed tools do not execute again, and unknown side effects are marked rather than retried automatically.

### D.4 Stage Four: concurrency and cancellation

Give tools parallel-safe/exclusive properties, and implement a rolling pool with maximum concurrency three. Write results back in model-call order, while the UI displays completion order. Add a cancellation signal. Acceptance criterion: after cancellation, new tools do not start; started tools are drained and recorded.

### D.5 Stage Five: compaction and forking

When the budget is exceeded, generate a structured summary preserving goals, user constraints, completed modifications, evidence, and unverified items; do not delete original events. Permit a fork at a complete turn boundary. Acceptance criterion: a summary does not write a plan as complete, and two branches share lineage while retaining independent subsequent events.

### D.6 Final retrospective

Draw two diagrams. The control-flow diagram runs from input to model, tools, and ending. The responsibility-flow diagram marks who proposes, allows, executes, and verifies. Then answer:

1. Can every dynamic piece of information the model actually sees be reconstructed?
2. For any write action, can its call, authorization, and result be found?
3. After the user presses Stop, which side effects may still occur?
4. How does a session fail if a tool is unloaded or the model is switched?
5. If a subagent is added, what is the minimum it must inherit?

Being able to answer these five questions honestly comes closer to a real Harness than implementing more dazzling tools.
