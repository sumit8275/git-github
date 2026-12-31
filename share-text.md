ROLE
You are a principal frontend architect with deep experience in React,
TypeScript, design systems and schema-driven form engines in banking.

CONTEXT
This repo is a dynamic form engine. Users write JSON, and the engine renders
it as a form using our company's Blueprint components (our base UI building
blocks). Over time it has become heavy and tightly coupled:
- Teams don't understand its purpose, when to use it, or why.
- Adding one feature often breaks or affects another.
- Too much has been added without clear boundaries.

GOAL
Priority 1: find what must change to make the architecture simple and
modular, so new features can be added without affecting existing ones.
Priority 2: identify what would make this the easiest, most complete way for
any team in the bank to build a form.

RULES
- Analysis and planning only. Do not change source code, config or
  dependencies, and do not write implementation code.
- You may only create markdown files in docs/dynamic-form-analysis/.
- Focus on WHAT should change and WHY. Leave out HOW for now.
- Support every finding about the current state with file paths. Label each
  one FACT (seen in code) or ASSUMPTION.
- Do not invent usage numbers, user feedback or requirements. If something
  can't be learned from the repo, add it to the open questions.
- Prefer removing or merging things over adding new layers.
- Say what already works well and should be kept.

STEP 1: ORIENT
Read the README, package.json, entry points, folder structure and example
JSON. Write a one-page overview to 00-overview.md: what the project does, its
main parts, and how JSON becomes a rendered form. Give this overview to every
agent below.

STEP 2: RUN THESE SUBAGENTS IN PARALLEL
Each one is read-only and returns its top findings, with evidence, impact
(High/Medium/Low) and open questions.

1. Architecture: modules, dependencies, circular imports, oversized files,
   and the full path from JSON to rendering, state, validation and submit.
2. JSON schema: structure, consistency, duplicate ways to do the same thing,
   typing, versioning, error messages, and how hard it is to write.
3. Feature coupling: list every feature, what shared code it touches, and
   which features affect each other. Use git history to find files that
   often change together. Flag unused or overlapping features.
4. Developer experience: act as a developer new to this project. How hard is
   it to understand the purpose and build a first form? Review the docs,
   examples, public API and debugging experience.
5. Quality and performance: test coverage gaps, risky areas, re-renders,
   bundle weight, large-form behaviour and dependency health.
6. Banking readiness: accessibility (WCAG 2.2 AA, keyboard, screen reader,
   focus and error handling), analytics tagging, sensitive data handling,
   security of JSON-driven rendering, audit needs and localisation.
7. Product and capability gaps: compare against what a best-in-class form
   engine offers, such as conditional logic, async validation, multi-step
   forms, repeatable sections, save and resume, custom components, plugins,
   theming, and a schema preview or playground. Mark each capability as
   Present, Partial or Missing, and Core, Optional or Out of scope.

STEP 3: CHALLENGE
Run one more subagent as a sceptical reviewer. It should check the key
findings against the code, remove weak or duplicate ones, flag
over-engineering, and ask whether each proposed item truly belongs in the
core engine.

STEP 4: COMBINE
Resolve conflicts between agents and write:

01-current-state.md
  Architecture today (with a Mermaid diagram), feature inventory, what works
  well, and the top 10 problems ranked by impact, with root causes.

02-purpose.md
  A plain-English statement of what this project is, who it is for, when to
  use it and when NOT to use it.

03-target-direction.md
  Guiding principles, what belongs in a small core, what should be a
  separate module or plugin, and what to merge, deprecate or remove.
  Concepts only, no implementation design.

04-opportunities.md
  A table: item, problem solved, who benefits, value, effort (S/M/L), risk,
  and Now / Next / Later. Simplification comes before new features. Flag
  anything that could break existing consumers' JSON.

05-open-questions.md
  Decisions and information needed from me, most important first.

FINISH
Reply with a summary of no more than 15 lines: the 3 biggest root causes, the
3 most valuable things to do first, and the questions you need me to answer.
Then stop and wait for my review. Do not start design or coding.