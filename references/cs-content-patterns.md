# Computer Science Content Patterns

Use only the patterns relevant to the research contribution.

## AI or machine-learning model

Show the chain from input to output before component-level detail. Name tensor shapes or feature dimensions only when they help explain novelty or correctness.

Include:

- task definition and data regime;
- baseline or prior limitation;
- model overview and the novel component;
- objective function and training or inference distinction;
- evaluation protocol, metrics, and direction of improvement;
- comparison, ablation, robustness, efficiency, and error analysis as available.

Keep dataset splits and tuning policy explicit. Distinguish validation-based model selection from final test reporting. Do not imply causality from an ablation unless the design supports it.

## Algorithm

Start with a small motivating example. Present input, output, invariant or core idea, then pseudocode. Trace one iteration if the state transition is otherwise hard to follow.

State:

- assumptions and preconditions;
- correctness intuition or proof structure;
- time and space complexity;
- edge cases;
- comparison with the closest alternative.

Use asymptotic notation consistently. Do not claim practical speedups from complexity alone.

## Software or distributed system

Separate logical architecture from deployment topology. Show components, responsibilities, interfaces, data flow, control flow, and trust boundaries only as needed.

Include:

- workload and requirements;
- architectural decision and alternatives;
- critical request or data path;
- consistency, concurrency, failure, security, or scalability model;
- implementation status;
- latency, throughput, resource, reliability, and cost evidence as relevant.

Label measured, simulated, and projected performance separately.

## Software-engineering study

Connect the research question to the study design and unit of analysis.

Include:

- population, sampling, and inclusion criteria;
- repositories, developers, issues, commits, tests, or other units analyzed;
- operational definitions;
- qualitative or quantitative analysis method;
- confounders and threats to construct, internal, external, and conclusion validity;
- replication package or data availability when applicable.

Avoid generalizing beyond the sampled ecosystem without qualification.

## Experiments and benchmarks

Make comparisons auditable.

For every main table or plot, identify:

- research question or hypothesis;
- dataset and split;
- baseline and configuration parity;
- metric, unit, and better direction;
- number of runs, variability, and statistical test when available;
- hardware and software environment when performance is claimed;
- the one conclusion the evidence supports.

Keep decimal precision meaningful. Highlight values sparingly and use the same baseline ordering across slides. Report negative and mixed results when they affect the conclusion.

## Code and implementation

Show code only when syntax or implementation detail is itself evidence. Limit snippets to the essential lines, enlarge the type, preserve indentation, and annotate one focal region. Prefer pseudocode, a call-flow diagram, or an interface contract when literal code adds noise.

Never expose secrets, private endpoints, personal data, or proprietary code without authorization.

## Equations

Introduce notation before the equation, then explain the equation's role after it. Keep one principal equation per slide unless a derivation is the slide's purpose. Use consistent symbols across slides and state optimization direction, constraints, and units.

## Visual selection

Use:

- line charts for change across an ordered axis;
- grouped bars for a small number of categorical comparisons;
- scatterplots for relationships and trade-offs;
- box or violin plots for distributions;
- tables for exact values across several metrics;
- confusion matrices for class-level error structure;
- qualitative grids for representative outputs and failure cases.

Avoid 3D charts, dual axes without strong justification, truncated axes that exaggerate differences, rainbow color scales, and legends that force repeated visual lookup.

