# AI Harness & Memory Framework

## Core Concept: AI Model vs Harness
- The AI model is the **brain**
- The harness is the **system around it** (rules, tools, memory, context)

---

## Why the Harness Matters
- Determines what the AI can do
- Controls inputs, outputs, and behavior
- Defines system performance more than the model itself

---

## Memory = Control Layer (Critical Insight)
- Memory is embedded in the harness
- Controls:
  - What is remembered
  - What is forgotten
  - What persists across sessions
- Whoever controls memory controls the system

---

## Platform Lock-In Risk
- Memory stored in proprietary systems creates dependency
- Switching providers = loss of accumulated knowledge
- Lack of transparency in how memory is managed

---

## Real Example (Loss of Memory)
- AI system trained over time loses memory
- Rebuilt system performs worse
- Conclusion: memory is the real value

---

## Shift in Software Development
- Old bottleneck: writing code
- New reality: AI generates code easily
- New bottleneck: thinking, structuring, maintaining direction

---

## New Bottleneck: Context Management
- Managing what the system “knows”
- Preventing drift, inconsistency, and errors
- Keeping alignment over time

---

## 4-Part Memory Control Framework

### 1. Starting Context
- Problem definition
- Constraints
- Success criteria

### 2. Working Memory
- Decisions made
- Current system state
- Feedback

### 3. State Control
- What persists vs resets
- Avoid clutter or loss of key info

### 4. Evaluation
- Define what “good” means
- Ensure correct optimization

---

## Emerging Roles (Builder vs Editor)

### Builders
- Generate quickly using AI

### Editors / Reviewers
- Filter, refine, validate
- Increasingly valuable role

---

## Practical System Design Recommendations
- Use multi-LLM architectures
- Store memory in owned systems
- Keep rules in portable formats
- Avoid deep dependency on proprietary features

---

## Current System Analysis

### Strengths
- Multi-model flexibility
- Owned data and memory
- Portable rule formats

### Risks
- Dependence on closed harnesses
- Non-portable execution formats
- Hidden memory behavior
- Session-based knowledge loss

---

## Actionable Strategy Going Forward
- Maintain portability of rules and memory
- Expand multi-model usage
- Treat memory as a core asset
- Be intentional about where knowledge is stored

---

## Core Takeaway

> The model is interchangeable.  
> The harness (memory + context) is the real asset.  
> Whoever controls memory controls the system.

<!--

An AI agent harness is the set of rules, tools, and plumbing that sits between you and the AI model. The model is the brain. The harness is everything else — what the brain is allowed to do, what it can see, what it remembers, and how it talks to the outside world.

  When you use Claude Code, you're not talking directly to Claude. You're talking to a system that decides what context Claude gets, what tools Claude can use, what files Claude can read, and what happens to the conversation when it gets too long. That system is the harness.

  A non-technical analogy: the AI model is a very capable new employee. The harness is the combination of their job description, their desk setup, their access badge, their filing cabinet, and the office procedures they follow. Two companies could hire the same person and get completely different results depending on how they set all that up.



 Harrison's assertion: AI agents need a wrapper

  An AI model by itself doesn't do much. It needs software around it — a "harness" — that connects it to your files, your tools, your data, and manages the conversation. Think of it like a phone: the chip matters, but the operating system is what makes it usable.

  Examples: Claude Code, OpenAI's Codex, LangChain's Deep Agents. These are all harnesses.

  The key insight: memory lives inside the harness

  As you use an AI agent, it learns things — your preferences, your past decisions, how you like things done. That's memory.

  Memory is not a separate add-on. It's woven into the harness itself. The harness decides:

  - What the AI remembers between conversations
  - What gets summarized or thrown away when context gets too long
  - How your history is stored and retrieved
  - What instructions persist and what resets

  This means whoever controls the harness controls the memory.

  Why this should concern you

  If you use a closed, proprietary harness — especially one behind an API you can't inspect — three things happen:

  Your memory is held hostage. Switch to a different AI model? You lose everything the agent learned about you. All the preferences, context, and accumulated knowledge — gone.

  You can't see how it works. The harness decides what to keep, what to compress, what to discard. You don't get to audit that or change it.

  The provider is incentivized to trap you. The more your agent learns about you, the harder it is to leave. This is not a side effect — it's the business model. Chase points out that Anthropic, OpenAI, and others are actively moving more of the harness behind their APIs specifically because memory creates lock-in that the model alone doesn't.

  His proof: a personal story

  Chase had an internal email assistant that had been learning his preferences for months. It got accidentally deleted. He rebuilt it from the same template — and the experience was dramatically worse.
  He had to reteach it everything.

  That frustration is the point. The memory was the product, not the model.

  The argument in one paragraph

  AI models are increasingly interchangeable — similar APIs, similar capabilities. What isn't interchangeable is the accumulated context: your preferences, your patterns, your history. If that lives on someone else's servers in a format only their system can read, you're locked in. Not because their model is better, but because your data is trapped.

  What he's advocating

  Open harnesses — systems where:

  - You own the memory data
  - You can swap models without losing accumulated context
  - The format is portable and inspectable
  - You choose where it's stored

  ---
  The ChatGPT summary turned this into a "the future of work with AI" think piece. That's not what the article is. It's a platform lock-in warning dressed as a technical blog post: the AI companies are building golden handcuffs, and the cuffs are made of your own data.



ChatGPT's 2nd pass, which is the summary referred to above:

What he’s actually saying
1. Building software just got cheap
AI can now write working code fast.
That used to be the bottleneck. It isn’t anymore.

2. The bottleneck moved
Now the hard parts are:
Deciding what to build
Making sure it’s actually good
Keeping it consistent as it evolves


3. The old process doesn’t fit anymore
The traditional flow:
Product → spec
Design → mockups
Engineering → build
That existed because building was slow.
Now one person can go from idea → working prototype quickly.

4. Output explodes (and most of it is bad)
When creation is cheap:
You get more ideas
More code
More noise
So the job shifts to:
Filtering
Refining
Fixing


The part most people miss: “memory”
This is where he’s not talking about something abstract. He’s pointing at the real control problem.
What “memory” actually means
Not storage.
It means:
What the system remembers while it’s working.
That includes:
The goal
Constraints
Prior decisions
What’s already been built
What “good” looks like


Why this matters now
Humans used to manage this:
In their heads
In meetings
In docs
AI doesn’t do that unless you force it to.
If you don’t manage context:
It forgets key details
It contradicts itself
It drifts off target


“Controlling memory” = controlling context
This is the new skill. Not prompting once—managing the whole process.
You’re responsible for four things:

1. Starting context (the foundation)
What problem are we solving?
What constraints matter?
What does success look like?
If this is vague, everything that follows is weak.

2. Working memory (during the build)
What decisions have been made?
What’s already implemented?
What feedback has been given?
If this isn’t tracked, you get:
Repetition
Regression
Inconsistent results


3. State (what sticks vs. resets)
What should persist?
What should be cleared out?
Too much → clutter and confusion
Too little → repeated mistakes

4. Evaluation (what “good” means)
What are we optimizing for?
How do we judge output?
If this isn’t clear, AI solves the wrong problem.

What roles are emerging
Two main ones:
Builders → generate fast using AI
Editors/Reviewers → decide what’s worth keeping and fix it
The second role is getting more valuable.

Who wins
People who:
Understand the problem deeply
Can make good decisions
Can manage context over time
Generalists do well because they don’t need handoffs.

Bottom line
Writing code is no longer the hard part
Thinking clearly and maintaining context is
If you don’t control what the system “remembers,” you get junk


One-line version
Anyone can build now. Very few people can keep the system pointed at the right problem over time. That’s the real job.(edited)
[12:10 PM]Next, I asked this: so looking at how we're currently using Claude Code and the Claude / OpenAI / Gemini APIs, what changes should we make?

Good question. Let me think about this against what you actually have deployed, not in the abstract.

  Where you're already in good shape:

  - The multi-LLM PR review system (sel_pr_review.py) is exactly the right pattern. Three models, you own the review memory in S3, swap a model by changing one line. If Claude gets worse at reviews tomorrow, you switch to Gemini and lose nothing.
  - Business rules live in markdown and JSON you own — CLAUDE.md, the S3 review JSON, slash commands as .md files. That's all portable text.
  - Credentials are in AWS Secrets Manager, not tied to any AI provider.
  - The actual valuable data (CRM, customer database, Freshdesk sync, billing) is entirely in your infrastructure.

  Where you're exposed:

  - Claude Code is the closed harness Chase is warning about. The memory system (~/.claude/memory/), compaction behavior, context management, hooks, slash command format — all Anthropic-controlled. If a better coding agent appears next year, none of that transfers.
  - CLAUDE.md is a Claude-specific format. Other harnesses use AGENTS.md or their own conventions. Your rules would need to be adapted.
  - Slash commands are Claude Code specific. The .md files are readable text, but the execution format (parameter handling, skill invocation) only works here.
  - Session knowledge dies with the session. When a conversation ends, anything not explicitly saved to memory files is gone. The compaction decisions during a session — what gets kept, what gets dropped — are invisible to you.

  What I'd actually recommend changing:

  1. Nothing dramatic right now. The lock-in risk is real but the practical impact is low today. Claude Code is the best tool for what you're doing. Switching for ideological reasons would cost more than it saves.
  2. Keep the rules portable. You're already doing this mostly right — the rules are in plain markdown. If you ever wanted to move to a different harness, the content transfers even if the format needs adjustment. Keep writing rules as clear English in markdown, not as Claude-specific prompt tricks.
  3. The multi-LLM pattern should expand. You already do this for PR reviews. Any new AI workflow that's production-critical (ticket analysis, release notes, etc.) should be built the same way — your code calls the APIs, you store the state, the model is a swappable parameter.
  4. Don't build deeper into Claude Code's proprietary features without thinking about it. Every hook, every memory file, every custom slash command is more surface area that only works here. That's fine when the ROI justifies it (and it usually does). Just be aware that you're accumulating switching cost each time.
  5. The S3 review JSON is your most strategic asset. 71 past findings training the review system — that's the kind of memory Chase is talking about. It's yours, it's portable, it works with any model.
  That pattern is worth replicating for other workflows where accumulated knowledge matters.

  Bottom line: You're in better shape than most because you already distrust single-provider dependency (the multi-LLM review system proves that). The main risk is Claude Code itself as the harness — but that's a risk you're taking with eyes open because the tool is genuinely the best option right now. The hedge is keeping your rules and accumulated knowledge in formats you control, which you're largely already doing.(edited)

-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/Installers/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
