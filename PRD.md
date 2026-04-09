# Project Flying Fish — MVP PRD

## Product Summary

Project Flying Fish is a delegated agent workflow product for trusted peers.

The MVP is not a marketplace for unused quota. It is a safe, structured way for one person to hand a real coding-agent task to a trusted peer who has available agent capacity.

The initial wedge is quota overflow:

- Requester runs out of their own coding-agent subscription quota
- Requester still has a real task that needs to get done
- Trusted provider can run that task through their own agent setup
- The product makes this delegation structured, understandable, and safe enough to use repeatedly

The MVP should preserve the conversational strengths of Slock-style interaction while adding clearer task structure and stronger safety boundaries.

## Problem

Today, users who rely on AI coding tools often hit practical limits:

- weekly quota is exhausted before work is finished
- switching tools mid-task is clumsy
- handing work to another person is possible, but the process is informal and risky

Current workarounds are poor:

- wait for quota reset
- re-do the work in another tool manually
- paste partial context into a generic chat
- hand off work to a trusted friend in an ad hoc way

These workarounds create friction, lost context, unclear responsibility, and safety concerns.

## Opportunity

There is an opportunity to productize trusted delegation of agent work.

The core value is not model quality. The core value is packaging the delegation workflow so it feels:

- faster than DIY workaround
- easier than ad hoc collaboration
- safer than exposing a personal agent directly
- clear enough that both sides understand what is being shared and what will happen next

## Target Users

### Primary Requester

A quota-constrained AI power user.

Example:
- Richard uses CodeX heavily
- Richard frequently runs out of quota before his work is done
- Richard still has concrete tasks he wants an AI coding agent to complete
- Richard is willing to use a trusted peer’s agent access if the flow is simple and feels safe

### Primary Provider

A trusted peer with available agent capacity.

Example:
- Sam has Claude Code capacity available
- Sam is willing to help Richard complete real tasks
- Sam wants strong boundaries so Richard cannot access Sam’s personal agent, memory, browser, or computer

## User Jobs To Be Done

### Requester Job

When I run out of my own AI coding quota but still need a task completed, I want to delegate that task to a trusted peer’s agent in a structured way, so I can keep moving without rebuilding everything from scratch.

### Provider Job

When I help a trusted peer use my available agent capacity, I want to stay in control of what is shared and what the worker can access, so I can help without exposing my private context or local environment.

## Product Principles

- Trusted peers first, marketplace later if ever
- Conversation is part of the workflow
- Execution must be bounded
- Personal agents are private
- Shared workers are task-scoped
- Safety must be legible to both sides
- Product value comes from workflow packaging, not model novelty

## MVP Scope

The MVP supports one trusted requester and one trusted provider working through a delegated coding-agent task.

Explicit v1 constraint:

- the requester already knows which trusted provider they want to work with
- the product does not help with provider discovery, matching, or marketplace availability

The product should support:

- starting a delegated task
- clarifying the task through conversation
- sharing files and context deliberately
- packaging approved context into a bounded execution slice
- running the task through a shared worker
- returning outputs and artifacts
- iterating if needed

The initial example task type can be:

- brief + assets -> deployable landing page draft

This task type is a strong MVP wedge because:

- it produces a concrete output
- it is easy for a non-technical or semi-technical requester to judge
- it benefits from real tool use
- it does not require deep access to a provider’s full environment

## Non-Goals For MVP

- open marketplace supply and demand
- payments, pricing, or monetization systems
- public discovery of providers
- direct access to a provider’s personal agent
- deep project access across an entire local environment
- arbitrary browser or computer control by a shared worker
- solving every trust or infrastructure problem at once

## Core Workflow

### Phase 1: Task Initiation

The requester starts a new delegated task with:

- clear task description
- desired outcome
- optional files or reference materials
- urgency or timing expectation

For v1, the task entry point should feel free-form to the requester, but the product should still guide the input into a lightweight task template. The requester should not need to think like an engineer, but the workflow should still shape the task into a usable format.

### Phase 2: Clarification

The requester and provider clarify the task through conversation.

This phase exists because useful context often emerges interactively. The product should not assume all context can be perfectly packaged up front.

### Phase 3: Approved Context Packaging

Once enough context exists, the provider approves the context package that will be used for execution.

The requester should understand:

- what context has been shared
- what files are included
- what the worker will act on

### Phase 4: Bounded Execution

The shared worker executes only against the approved context package for that slice of work.

### Phase 5: Result Handoff

The requester receives:

- the output artifact
- supporting explanation where needed
- the ability to review and request another bounded iteration

## User Stories

### Requester Stories

#### 1. Start A Delegated Task

As a requester who has run out of my own agent quota, I want to create a delegated task quickly, so I can continue progressing without waiting for quota reset.

#### 2. Explain The Goal In Plain Language

As a requester, I want to describe the task in normal language, so I do not need to translate my intent into engineering-specific instructions before getting help.

#### 3. Upload Supporting Context

As a requester, I want to upload files, examples, and references, so the provider has the materials needed to understand the task.

#### 4. Clarify Through Conversation

As a requester, I want to answer follow-up questions in chat, so the task can become clearer over time instead of failing because I missed something in the initial brief.

#### 5. Understand What Is Being Shared

As a requester, I want visibility into what context and files are part of the execution package, so I understand the boundary of the run.

#### 6. Receive A Concrete Deliverable

As a requester, I want a usable artifact back, so I can continue working immediately instead of receiving only vague advice.

#### 7. Request A Follow-Up Iteration

As a requester, I want to continue the same task with another bounded iteration, so I can refine the output without restarting from scratch.

#### 8. Feel Safe Using The Provider’s Capacity

As a requester, I want confidence that the workflow is legitimate and controlled, so I feel comfortable delegating work to another person’s agent environment.

#### 9. Stop Or Redirect A Task That Feels Off-Track

As a requester, I want to stop, pause, or redirect a task if the work appears to be going in the wrong direction, so I do not feel trapped once execution begins.

### Provider Stories

#### 10. Receive A Structured Request

As a provider, I want incoming tasks to be structured enough that I can quickly tell what the requester needs, so I do not waste time deciphering vague asks.

#### 11. Clarify Before Execution

As a provider, I want to resolve ambiguity through conversation before the worker runs, so execution starts from an understood task definition.

#### 12. Control What Enters The Run

As a provider, I want to explicitly approve the context and files used for execution, so I maintain control over what the shared worker can access.

#### 13. Keep My Personal Agent Private

As a provider, I want the delegated workflow to use a separate shared worker rather than my personal agent, so my memory, browser, computer, and unrelated work stay private.

#### 14. Help Without Giving Away My Whole Environment

As a provider, I want the system to support bounded help, so I can assist trusted peers without opening broad access to my local setup.

#### 15. Return Clear Results

As a provider, I want to hand back a clear result package, so the requester can use the output without confusion or heavy additional explanation.

#### 16. Decline Or Defer A Task Cleanly

As a provider, I want to decline or defer a task when I do not have time or availability, so I can manage my own capacity without creating confusion for the requester.

### Shared Workflow Stories

#### 17. Preserve Context Across Iterations

As both requester and provider, we want a task thread that keeps the relevant conversation, files, and outputs together, so repeated clarification and iteration stay coherent.

#### 18. Separate Talking From Acting

As both requester and provider, we want the conversation layer and execution layer to be distinct, so the workflow remains useful without collapsing the safety boundary.

#### 19. Build Trust Through Legibility

As both requester and provider, we want the workflow to make boundaries visible and understandable, so trust comes from clarity rather than vague assumptions.

## Functional Requirements

### Task Creation

- The product must allow a requester to create a delegated task with a title, description, desired output, and optional supporting files.

### Conversation Thread

- The product must provide a task-specific conversation thread for clarification and follow-up.

### Context Attachments

- The product must allow files and references to be attached to a task before and during clarification.

### Approved Execution Package

- The product must clearly represent the approved context package for a given execution slice.

### Execution Status

- The product must show whether the task is awaiting clarification, ready for execution, running, or completed.
- The product must also support paused, declined, and deferred states.

### Artifact Handoff

- The product must return concrete outputs in a way the requester can review and use.

### Iteration Support

- The product must support multiple bounded iterations within the same task thread.

### Control During Execution

- The product must allow the requester and provider to stop or redirect work when a task is visibly going off-track.

### Boundary Visibility

- The product must communicate that shared execution is bounded and separate from the provider’s personal agent context.

## Experience Requirements

- The flow should feel conversational, not bureaucratic.
- The boundary of each run should still feel explicit.
- The requester should not feel they are “remote controlling” the provider’s machine.
- The provider should not feel they are exposing personal context accidentally.
- The workflow should feel more structured than ad hoc chat, but less rigid than filling out a heavyweight form.

## Success Criteria

The MVP is successful if:

- requesters can start delegated tasks with minimal friction
- providers can understand and clarify tasks quickly
- useful outputs are produced and handed back clearly
- the workflow supports iteration without confusion
- both sides feel the boundary is understandable
- the experience feels meaningfully better than ad hoc workaround after quota exhaustion
- both sides would use the workflow again

## Risks

- the workflow may still feel too manual or slow
- the workflow may add enough friction that the requester simply waits for their own quota to reset
- requesters may overshare sensitive context during clarification
- providers may still feel unsafe even with bounded workers
- the handoff may not feel materially better than DIY chat
- users may want broader access than the MVP can safely support

## Open Product Questions

- How visible should the approved execution package be to the requester?
- How much provider approval should happen inline versus in a separate step?
- What is the right default task type after the first landing-page use case?
- How much iteration can happen before the workflow feels too heavy?
- How much structure should the product impose on task creation versus letting the requester stay fully free-form?

## Recommendation

Move forward with the MVP PRD under this framing:

- trusted-peer delegated workflow
- quota-overflow wedge
- conversational clarification
- bounded execution
- clear separation between clarifier and executor

Engineering can translate this into concrete execution and security design later.
