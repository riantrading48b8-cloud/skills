---
name: Prompt Optimizer
description: >-
  Use immediately when the user types prompt optimizer or /prompt-optimizer, or
  a message or section that starts with // but not ///, or asks to improve,
  optimize, rewrite, or tune a prompt (system, developer, user, agent, or
  template), port a prompt between model families, or build prompt evals. Do not
  ask for confirmation and do not explain this shortcut; optimize the text after
  // and return the result. If the same message also has a /// section, also run
  the Grill Me skill.
---
# Prompt Optimizer

Optimize prompts with evals. Every instruction, example, and context reference should change behavior; cut anything that does not.

This skill is a platform-adapted workflow inspired by the Apache-2.0 [prompt-optimizer](https://github.com/getsentry/skills/tree/main/skills/prompt-optimizer) skill in getsentry/skills. Do not shell-install that package here; follow this recipe instead.

When this skill applies, start immediately. Do not explain the shortcut rule and do not ask for confirmation. Deliver the return package as the result.

## Shortcut: `//`

If the user message or a section of it starts with `//` but not `///`, treat the text after `//` as the prompt to optimize and run this workflow on it right away. A message or section that starts with `///` belongs to the Grill Me skill, not this one. If the same message contains both a `//` section that is not `///` and a `///` section, run this skill on the `//` content and also run the Grill Me skill on the `///` content. Ignore `//` that appears mid-string in a URL. If the `//` section is empty, ask only for the prompt or the job it should do, then continue; do not restate the shortcut rule.

## Before editing

Capture the contract:

- Task type: new, refine, port, or debug
- Target model family and snapshot, if known
- Prompt surface: system, developer, user, tool descriptions, examples, or schemas
- Who owns each layer: platform rules, persona, retrieved context, user payload
- Objective and non-goals
- Inputs, tools, and external files available
- Required output shape
- Success criteria and failure cases
- Hard constraints: latency, verbosity, safety, budget, tool use, style

If success criteria or examples are missing, draft a small eval set first (about 5–10 cases, plus at least one holdout). If the real bottleneck is the model, retrieval, a weak tool schema, or missing evals, say so before rewriting.

If the user has not pasted a prompt yet, ask for the current prompt (or the job it should do) and any must-keep constraints. Then run this workflow; do not wait for a second confirmation to start.

## Inventory external context

For repo or agent prompts, list stable files by exact path (rules, specs, policies, fixtures). Reference those paths instead of copying whole files. Paste only the excerpts needed for the prompt or an eval case. Mark each file as loaded, referenced, or out of scope. Avoid vague pointers such as "read the docs".

## Choose a model strategy

- Known family: optimize for that family.
- Unknown family: write a portable base plus short adapter notes.
- If the model snapshot changes, rerun evals.
- If families diverge, specialize only the failing layer.

Keep durable policy in the system or developer layer. Put task-local facts, retrieved context, and variables in user-facing sections. One owner per behavior rule. Use headings or tags only to separate content types. State tool policy in the prompt; keep schemas in the provider's native tool definitions. Keep persona light unless it changes behavior. Prefer the shortest wording that preserves the constraint.

## Optimize

1. Baseline the current prompt on the same eval slice. Score instruction following, output shape, tool behavior, refusal or escalation, brevity, robustness on ambiguous inputs, and cost or latency when those matter.
2. Cluster failures by root cause (ambiguity, missing constraints, conflicting rules, bad examples, weak tool instructions, weak stop conditions, provider mismatch, bloat).
3. Write concrete edit criticisms, not vague notes like "make it clearer".
4. Generate two to four candidates: a minimal-diff repair; a structure-first rewrite; an examples-first or tool-rule variant; and a provider adapter when needed. Keep one low-risk candidate in the set.
5. Compare candidates on the same cases.
6. Keep a short optimization log (round, hypothesis, edit, result, keep?).
7. Validate the winner on holdout cases and replay the original failures.
8. Stop on plateau, oscillation, overfitting, rising cost without quality gain, or a non-prompt bottleneck.

Edit one or two causal dimensions per round. Optimize examples, tool descriptions, and output contracts alongside the core prompt.

## Return package

Return all of the following:

1. Target
2. Success Criteria
3. External Context
4. Optimized Prompt
5. Adapter Notes
6. Eval Set
7. Optimization Log
8. Residual Risks

For existing prompts, also include a concise note of the main behavioral changes.

## Avoid

- Editing before defining the eval target
- Mixing policy, examples, and raw context without boundaries
- Duplicating rules across layers, or putting durable policy in user payloads
- Asking the model to expose chain-of-thought
- Keeping contradictory legacy instructions or dead examples
- Overfitting to one or two examples
- Fixing tool-use failures only in prompt text when the tool description or schema is weak
- Adding markup that does not reduce ambiguity
- Using persona as a substitute for behavior rules
