## What is Bricks?

Bricks is an open-source project written in Rust, designed for developing, running, and orchestrating artificial intelligence agents. Its ambition is to bring together two complementary dimensions of agentic development: an **ADE (Agent Development Engine)** and an **ADK (Agent Development Kit)**.

By **Agent Development Engine**, I mean an engine capable of powering agents—providing them with an execution environment and managing their tools, interactions, memory, and orchestration. This engine is intended to be accessible via a genuine, simple, and interactive graphical user interface.

By **Agent Development Kit**, I mean a collection of software components, APIs, and tools that allow for the creation, customization, and integration of agents into other applications. The goal here goes beyond simply using Bricks for development; it’s about using Bricks to build one’s own agentic systems.

These definitions reflect my current vision for the project. They are subject to refinement and will evolve as the project develops.

These terms are not entirely new: ZCode, for instance, uses the expression "Agentic Development Environment," while Google introduced its own "Agent Development Kit" in 2025. Nevertheless, the combination of an engine and a development kit within Bricks represents an architecture and an ambition that I intend to pursue in my own way.

## Why Bricks?

I have been using artificial intelligence agents for programming since the beginning of 2026—the point at which, in my view, their capabilities began to enable truly productive development.

I primarily work with models from Claude and ChatGPT, but I am becoming increasingly interested in open models, such as those from DeepSeek.

I have experimented with numerous environments—including Hermes, Pi, Claude Code, OpenCode, OpenClaw, ZCode, and DeepSeek Harness—but none fully met my expectations. Some disappointed me due to the complexity of their interfaces and a lack of clarity. Others, conversely, were too minimalist, functionally limited, or relied on a command-line interface that didn't align with my preferred way of working. I also found that some environments imposed their own rigid philosophy regarding how agents should operate.

Ultimately, none of the tools I evaluated possessed the full range of qualities I sought for an architecture built on Rust.

I am convinced that **Rust is one of the most promising languages ​​for software development**. Its performance, efficient resource management, memory safety, and concurrency guarantees make it, in my view, an excellent choice for building fast, robust, and lightweight agentic systems.

## From [Cersei](https://github.com/pacifio/cersei) to Bricks

It was against this backdrop that I discovered [Cersei](https://github.com/pacifio/cersei), developed by Adib Mohsin (pacifio).

Cersei was arguably the closest match to my original vision: a Rust-based SDK, a modular architecture, powerful tooling, persistent memory (leveraging, among other things, Grafeo), LSP integration capabilities, and an infrastructure designed for agent orchestration.

I had high hopes for the project. However, in my view, it still contained unfinished features and certain reliability issues. Furthermore, its creator shifted focus toward a larger project, Atlas—a development that led me to consider evolving these foundations in my own direction.

I therefore took the "bricks" of Cersei—both literally and figuratively—and began building **Bricks**.

The goal was not merely to replicate Cersei or to create a new wrapper around its existing SDK. I wanted to take its most compelling principles, refine and expand upon them, and bring them together into a coherent, accessible, and scalable environment.

Bricks must gradually develop its own architecture and distinct identity.

## A philosophy that goes beyond a mere "harness"

I do not intend for Bricks to be just an "agent harness."

A harness typically provides the infrastructure required to run an agent—managing calls to the model, tools, context, permissions, and execution loops. These mechanisms are, of course, essential.

However, I reject the notion of an environment where agent behavior is overly constrained by rigid architectural choices or arbitrary limitations.

**I want Bricks to empower agents, rather than imposing unnecessary restrictions on them.**

This does not mean doing away with security, permissions, or control mechanisms. It means designing these elements to protect the user and their environment without needlessly stifling the agents' potential.