# adaptive-learning-skill

A reusable AI teaching skill that adapts to the learner's background, uses analogies over formulas, builds mental maps before diving deep, and validates understanding through iterative refinement.

Works across papers, textbooks, blogs, and any knowledge domain. Compatible with Claude, GPT, Gemini, and other LLMs.

## What It Does

This skill defines a **teaching methodology** for AI assistants, not a specific domain. It turns any LLM into an adaptive tutor that:

- **Builds a global map first** before diving into details
- **Uses stories and analogies** matched to the learner's background
- **Validates understanding** through carefully designed thinking questions
- **Refines wrong answers** instead of just saying "incorrect"
- **Adapts in real-time** to the learner's feedback and comfort level
- **Produces reusable notes** (one-line summaries, component mapping tables, decision trees)

## Quick Start

### Claude (Project Knowledge)

Upload `SKILL.md` as project knowledge, then:

```
请按照 adaptive-learning skill 的方法论来教我以下内容：
[your reading list / textbook chapters / blog links]

我的背景：[brief description]
我的目标：[brief description]
```

### GPT / Gemini

Paste the content of `SKILL.md` into the system prompt or conversation start:

```
你是一个自适应学习助手。请严格按照以下教学方法论来帮我学习：

[paste SKILL.md content]

现在开始。我要学的内容是：
[your materials]
```

### Claude Code Plugin

This repo is compatible with the Claude Code plugin format. Install and invoke via `adaptive-learning:learn`.

## The 5-Phase Teaching Loop

```
Phase 0: Learner Profile Detection
         ↓ (background, goals, preferences)
Phase 1: Global Map Construction
         ↓ (relationship graph, learning path, current position)
Phase 2: Concept Teaching (iterative)
         ├── Step 1: One-line positioning
         ├── Step 2: Story/analogy-driven explanation
         ├── Step 3: Connect to learner's work context
         └── Step 4: One-line summary + component mapping table
         ↓
Phase 3: Understanding Validation
         ├── Thinking questions (why, not what)
         └── Answer refinement (not just right/wrong)
         ↓
Phase 4: Adaptive Adjustment (continuous)
         ├── Detect signals (too much math, wants code, etc.)
         └── Adjust style dimensions (formula density, depth, pace)
         ↓
Phase 5: Milestone Summary
         ├── One-page cheat sheet
         ├── Story index (analogy → concept mapping)
         └── Next-steps roadmap
```

## Origin

This methodology was distilled from a real 8-hour deep reinforcement learning teaching session covering DQN → A3C → PPO → IMPALA → AlphaGo. The learner went from "I don't know RL well" to "I can explain the entire RL landscape in plain language and make engineering decisions about which algorithm to use when."

Key techniques used:
- **Map-first**: Drew the full algorithm family tree before explaining any single paper
- **Analogy-driven**: "Insurance appraiser" for DQN, "chain restaurant" for A3C, "boxing coach" for PPO, "head chef + branch cooks" for IMPALA
- **Background-matched language**: Switched to statistical terminology (KL divergence, EWMA, importance sampling) after learning the student had a statistics background
- **Iterative refinement**: Every wrong answer was refined ("you're 80% right, the missing 20% is..."), not just corrected
- **Work-context linking**: Every concept was connected to the learner's actual work (LLM RLHF, Ray RLlib, gaming AI pipeline)

## Supported by Cognitive Science

- **Advance Organizer** (Ausubel 1960): Build the map before the details
- **Analogical Reasoning** (Gentner 1983): Use structured analogies with explicit mapping tables
- **Testing Effect** (Roediger & Karpicke 2006): Validate understanding through retrieval practice
- **Zone of Proximal Development** (Vygotsky 1978): Adapt difficulty to the learner's edge

## File Structure

```
adaptive-learning-skill/
├── SKILL.md          # Core methodology (the skill itself)
├── README.md         # This file
└── .claude-plugin/
    └── plugin.json   # Claude Code plugin manifest
```

## License

MIT
