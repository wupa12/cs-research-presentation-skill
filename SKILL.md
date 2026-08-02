---
name: cs-research-presentation
description: Create, revise, and review rigorous academic presentations for graduate-level computer science, artificial intelligence, computer technology, and software engineering research. Use for Chinese or English group meetings, paper presentations, research proposals, progress reviews, conference talks, thesis defenses, PPT/PPTX slide outlines, speaker notes, visual explanations of algorithms or systems, and presentations built from papers, theses, experiment results, code, diagrams, or existing slide decks.
---

# CS Research Presentation

Turn research materials into an evidence-led presentation with a clear technical argument, readable visuals, traceable claims, and a delivery plan suited to the audience and time limit.

## Route the task

1. Read [deck-types.md](references/deck-types.md) and select the closest presentation type.
2. Read [cs-content-patterns.md](references/cs-content-patterns.md) when presenting an algorithm, AI model, software system, experiment, benchmark, or code artifact.
3. Read [quality-checklist.md](references/quality-checklist.md) before finalizing any outline or deck.
4. Use the available presentation-generation workflow for PPTX creation. In Codex environments with a dedicated presentation skill, invoke it and follow its implementation, citation, rendering, and overflow-testing requirements.

## Build the presentation

### 1. Establish the brief

Determine the presentation type, audience, purpose, duration, language, output format, source materials, and visual constraints. Ask only for information that materially changes the result.

When unspecified, assume:

- graduate computer-science audience;
- Chinese delivery while retaining standard English technical terms;
- 12–15 minutes;
- 16:9 PPTX;
- a clean academic visual style without institutional branding.

Treat a user-provided deck as the visual template. Preserve its master, layouts, typography, footer conventions, and aspect ratio unless explicitly asked to redesign it.

### 2. Build an evidence ledger

Inspect all supplied papers, theses, notes, source code, experiment logs, tables, figures, and existing slides before planning.

Separate content into:

- verified facts and reported results;
- the researcher's own contributions;
- interpretations or hypotheses;
- missing information requiring a placeholder or qualification.

Never invent citations, datasets, baselines, metrics, numerical results, implementation details, or claimed contributions. Label estimates and inferences explicitly. Prefer original papers, official repositories, standards, and first-party datasets over secondary summaries.

### 3. Form the argument

Express the presentation in one sentence:

> Because **problem and gap**, we propose or examine **approach**, and the evidence shows **main result and implication**.

Use that sentence to remove tangents. Give every slide one communication job and a conclusion-oriented title. Arrange the deck so each slide answers the question raised by the previous slide.

Adapt the generic arc to the selected deck type:

1. Context and problem
2. Research gap or technical challenge
3. Research question, objective, or thesis
4. Method, model, algorithm, or system
5. Experimental design and implementation
6. Results and interpretation
7. Limitations, threats to validity, and open questions
8. Conclusion and next step

Do not force every section into short updates or paper-reading talks; follow the selected structure in `deck-types.md`.

### 4. Plan slide by slide

Create a compact plan before implementation. For each slide, specify:

- takeaway title;
- audience-facing content;
- visual or evidence type;
- source or provenance;
- speaker-note purpose;
- estimated speaking time.

Budget roughly one substantive slide per minute, then adjust for equations, architecture diagrams, demonstrations, and dense result tables. Keep the title slide minimal. Put supporting derivations, extra experiments, and likely defense questions in appendix slides rather than the main narrative.

### 5. Explain technical content visually

Choose visuals by reasoning need, not decoration:

- show a pipeline for ordered computation;
- show an architecture for components and interfaces;
- show pseudocode for operational detail;
- show equations for precise definitions or objectives;
- show plots for trends and comparisons;
- show tables for exact multi-metric values;
- show examples or error cases for qualitative behavior.

Use consistent notation, colors, dataset names, metric directions, and baseline labels across slides. Define every acronym and symbol on first use. Avoid screenshots of unreadable code, terminal output, papers, or tables; recreate or crop only the evidence needed for the claim.

### 6. Implement the deck

Use a visual hierarchy suitable for projection. Prefer a single clear composition over dashboards of small cards. Keep body text concise, preserve generous margins, and use progressive disclosure only when it improves live explanation.

For every non-trivial external claim, figure, dataset, and borrowed visual, add a readable short citation on the slide when appropriate and a complete source entry in speaker notes or references. Preserve licenses and attribution requirements.

Write speaker notes to add explanation, transitions, caveats, and delivery cues. Do not repeat slide text verbatim. Include likely questions and backup evidence in appendix notes when preparing a defense.

### 7. Verify before delivery

Apply every item in `quality-checklist.md`. For PPTX output:

1. Render every slide.
2. Inspect every slide at full size.
3. Fix clipping, overlap, wrapping, unreadable charts, broken equations, inconsistent legends, and unresolved placeholders.
4. Cross-check all reported values against the evidence ledger.
5. Confirm that the talk fits the requested duration.
6. Deliver only final artifacts and a concise summary of assumptions and source coverage.

## Handle incomplete inputs

Proceed with a clearly labeled outline when source material is incomplete. Use markers such as `[需要实验结果]` or `[待确认引用]`; never disguise missing evidence with plausible-looking content. State the smallest set of missing inputs that would unlock a finished deck.

