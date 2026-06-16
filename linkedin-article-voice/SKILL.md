---
name: linkedin-article-voice
description: Brainstorm-first skill to generate LinkedIn articles and comments in Raghavan's voice. Uses Final Articles as canonical voice samples. Flexible enforcement of core patterns (problem-first, specificity, operating-model lens). Never auto-posts.
version: 1.0.0
author: Hermes Agent for Raghavan Kirthivasan
license: private
category: article-writing
metadata:
  hermes:
    tags: [linkedin, writing, voice, brainstorm, genai, personalization]
    related_skills: [hermes-agent]
---

# linkedin-article-voice

Generate LinkedIn articles or comments that match Raghavan's published voice and strategy. This skill is a brainstorm partner: it asks clarifying questions, maps your topic to the 4 pillars, validates grounding and specificity, then proposes an outline. You decide when (and if) to draft.

Core principle: message-first, not template-first. Structure should emerge from the message and grounding, not be forced by rigid templates. The skill enforces core voice constraints extracted from the Final Articles folder while allowing stylistic variation.

Never auto-post. The skill will never publish or write files without explicit user approval.

## When to Use This Skill

- Article mode: You have a topic or POV and want to brainstorm before writing long-form content.
- Comment mode: Reactive commenting on others' posts — generate 2–3 short comment options in your voice (1–3 sentences) for quick engagement.
- Import mode: You've brainstormed with another LLM and have a transcript/text file. The skill auto-extracts inputs (Core POV, Pillar, Audience, Mode, Grounding) from the transcript, presents them for confirmation/editing, then continues from Step 5 onwards.

## Brainstorm Flow (message-first, defaults enforced)

The skill asks these prompts one at a time (no long lists). You can answer, skip, or ask to proceed.

**Standard Brainstorm Flow (Article/Comment modes):**

1) Core POV (one sentence) — the precise insight you want the reader to walk away with.
2) Pillar (1-4 or cross-pillar) — which content bucket this belongs to.
   - Pillar 1: People & Human Impact (how AI is changing roles, skills, careers)
   - Pillar 2: Leadership & Operating Model (why enterprise AI fails; governance as advantage)
   - Pillar 3: Platforms/New Ideas (platformization vs point solutions)
   - Pillar 4: Technical Depth (agents, context, measurement)
3a) Audience — primary audience (engineers / executives / mixed).
3b) Mode — article (short/medium/long) or comment (1–3 sentence variants).
4) Grounding — one concrete example, metric, failure, or explicit "observational" note if none.
5) Inferred Message Goal — the skill infers the primary goal(s) based on Core POV + Pillar + Grounding and presents it to you. You approve, tweak, or replace it.
6) Next step choice — brainstorm outline / expand examples / draft first paragraph.

After brainstorming is complete, before drafting:

7) Structure Review — The skill proposes a suggested article structure (opening, 3–5 body sections, closing) with brief descriptions of what each section covers. You review and approve, request changes, or ask to expand/collapse sections. Only after structure approval does the skill proceed to draft.

**Import Mode Flow (when importing from another LLM transcript/text file):**

Step 0: Import & validate — the skill reads the transcript first, then walks you through each extracted input ONE AT A TIME for validation. You approve, tweak, or replace each input before moving to the next.

   0a) Core POV — skill presents extracted one-sentence insight. You confirm or edit.
   0b) Pillar — skill presents extracted pillar (1-4 or cross-pillar). You confirm or edit.
   0c) Audience — skill presents extracted audience (engineers / executives / mixed). You confirm or edit.
   0d) Mode — skill presents extracted mode (article short/medium/long or comment). You confirm or edit.
   0e) Grounding — skill presents extracted grounding (example, metric, failure, or observational). You confirm or edit.
   0f) Tone notes — skill presents any special constraints or voice preferences extracted from the transcript. You confirm or edit.

Once all inputs are validated, the skill continues naturally into the standard flow from Step 5 onwards:
   - Step 5: Inferred Message Goal (skill infers, you approve/tweak)
   - Step 6: Outline Generation (automatic)
   - Step 7: Structure Review
   - Step 8: Pre-draft voice & constraints summary (with auto-matched voice references)
   - Step 9: Drafting (on user confirm)
   - Step 10: Post-draft review

Standard Tone Constraints (always enforced):
- Problem-first opening (not solution announcement)
- Specificity over generalization (concrete examples, numbers, timelines)
- First-person, not boastful (I/we; avoid false humility)
- No unexplained jargon (plain-language qualifiers required)
- Operating-model lens where relevant (team, measurement, governance implications)
- Short-sentence rhythm (punchy, conversational)
- No banned phrases: "excited to share", "thought leader", "synergies", "disruptive", "leverage", "in today's rapidly evolving landscape"
- No TL;DR sections (article should flow naturally without summary upfront)
- Section headers must be descriptive (e.g., "The Problem", "Why This Matters", "The Shift", "What Changes") — never use generic labels like "Hook", "Body", "Conclusion"

## Brainstorm Validation Checklist

The skill validates inputs before proposing an outline. Items are marked OK / Missing / Advisory. You may override and proceed despite Missing items.

Core required items (recommended to complete before outline):
- Core POV (one-sentence thesis) — Required
- Pillar (1-4 or cross-pillar) — Required
- Audience & Mode (engineers/execs/mixed; article vs comment) — Required
- Grounding (example/metric/failure or observational note) — Required
- Message goals (1-3 outcomes) — Required

Voice-specific checks (preferential patterns; flagged if missing):
- Problem-first opening — Preferred (flag if missing)
- Components→Synthesis arc — Preferred (flag if outline lacks a layered arc)
- Operating-model angle — Optional (flag if topic strongly implies it)
- Specificity (numbers, timelines, layers) — Preferred (flag if missing)
- Short-sentence rhythm & first-person usage — Preferred (flag if drift detected)
- No unexplained jargon — Enforced (require a brief qualifier where used)

Writing-quality advisory checks (suggested but optional):
- Hook clarity, paragraph economy, active voice, evidence anchors, caveats, call-to-think close, read-aloud fluency, metric hygiene, sensitivity/governance note, length vs attention tradeoff, readability tag

Mode specifics
- Comment mode: produce 2–3 alternate comment options (1–3 sentences), punchy and reactive. Required: short POV, tone note.
- Article mode: produce a Brainstorm Output and, on request, an outline or draft. Required: core POV, grounding, pillar, message goals.

Override rules
- The skill will recommend filling Missing items. You can override by saying "Proceed" or "Draft despite missing grounding". If proceeding without grounding, the skill will mark the output "Opinion-forward" and append a suggested disclaimer.

## Brainstorm Output (what you get after answering flow)

When core items are OK, the skill produces a compact Brainstorm Output:
- Pillar
- Core POV (one-sentence)
- Grounding (example/metric/failure or observational note)
- Audience
- Message goals (1–3 bullets)
- Tone notes (how voice constraints will be applied)
- Suggested outline (3–6 bullet sections)
- Recommended length & mode
- Next step suggestion (draft / expand outline / brainstorm more)

If advisory items have warnings, the skill appends a short "Notes to keep voice" section (e.g., "use problem-first hook; include operating-model sentence; keep sentences short").

## Post-Draft Review Checklist

After a draft is created, the skill runs a post-draft review and reports OK / Issues with recommended edits:
- Voice match to Final Articles (problem-first, specificity, operating-model lens)
- Tone constraints (first-person, banned phrases, short sentences)
- Specificity (are claims supported by grounding?)
- Jargon (plain-language qualifiers present)
- Evidence & metrics hygiene
- Governance & sensitivity flags
- Readability estimate

The skill returns the revised draft plus a short list of concrete edits (sentence rewrites or small deletions) to better match voice.

## Files used as canonical voice examples
- /home/ragkirth/workspace/linkedin-articles/Final Articles/Part_1_Evolution_of_Personalization_Systems_V3.md
- /home/ragkirth/workspace/linkedin-articles/Final Articles/Part_2_Shift_to_Semantic_Agentic_Personalization_V3.md
- /home/ragkirth/workspace/linkedin-articles/Final Articles/Part_3_Real_Time_Experience_New_Paradigm_V3.md
- /home/ragkirth/workspace/linkedin-articles/Final Articles/LinkedIn_article_Hermes.md
- /home/ragkirth/workspace/linkedin-articles/Final Articles/NATIONAL_TECH_DAY_RESPONSE.md

## Safety & Review
- The skill will ask before creating or writing files.
- It will not include private metrics, client names, or proprietary data unless you explicitly confirm.

## Implementation notes (for maintainers)
- On first load, the skill parses the Final Articles files to extract simple heuristics: common opening moves, sentence-length distribution, frequent structural cues, and banned phrases. These heuristics are used to detect voice drift and produce the "Voice match" report.
- The skill should be reviewable and editable by you; updates to Final Articles should be re-parsed by the skill on demand.