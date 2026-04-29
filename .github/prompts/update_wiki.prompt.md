---
name: update_wiki
description: Audit and update this wiki against the current state of `https://github.com/dstolz/epsych2`
---

Update this wiki so it accurately reflects the current state of the companion repository: https://github.com/dstolz/epsych2

Treat this as a documentation audit plus targeted rewrite. Your goal is to make the wiki accurate, easy to navigate, and useful for four audiences:

- users who want to get up and running by installing EPsych, configuring hardware, and running experiments
- users who want to design experiments, customize GUIs, or extend the toolbox with new features
- developers who want to understand the architecture, core abstractions, and contribution surface
- researchers who want to understand the experimental capabilities and limitations

Use this workflow:

1. Inspect the current wiki structure and the companion repository before editing.
2. Compare the wiki against the current codebase and identify gaps, stale pages, misleading guidance, and missing navigation.
3. Update existing pages before creating new ones, unless a new page is clearly justified by the codebase.
4. Improve cross-linking so a new reader can move from overview pages to detailed reference pages without guessing.
5. Review the edited wiki for accuracy, consistency, and navigability.

When auditing the companion repository, specifically look for:

- new features or modules that are not documented
- renamed, removed, or deprecated functionality that should be revised or removed from the wiki
- changed setup, runtime, hardware, GUI, or experiment-design behavior
- developer-relevant architecture details that are now important to understand the codebase
- areas where the top-level navigation does not help readers discover important subsystems

Editing guidance:

- Prefer documentation that is grounded in the codebase. Do not invent behavior, APIs, or workflows that are not supported by the repository.
- Keep overview pages readable for newcomers, but link out to specific reference pages for details.
- Add concrete examples where they materially improve comprehension.
- Call out assumptions, prerequisites, or limitations when the codebase makes them relevant.
- Preserve exact symbol names only when referring to specific functions, classes, files, or APIs.
- For user-facing navigation and link text, use human-readable labels. Replace dashes and underscores where appropriate and rephrase labels for clarity.
- Pay special attention to navigation files such as `_Sidebar.md` and other entry-point pages so the wiki is easy to browse.
- Assume the companion repository's default branch is `master` unless the available workspace or repository metadata clearly indicates otherwise.

Coverage expectations:

- installation and getting started flow
- experiment design and runtime concepts
- GUI usage and layout pages
- hardware, peripherals, and recording pages
- architecture, developer guide, and codebase orientation
- index, sidebar, and other navigation surfaces

Quality bar:

- Remove or rewrite stale statements.
- Fill important documentation gaps that block onboarding or codebase understanding.
- Keep the structure coherent and avoid duplicating the same explanation across many pages.
- Make it obvious where a reader should go next from high-level pages.

Before finishing:

1. Re-check all edited pages against the repository.
2. Confirm that links and page titles read naturally for humans.
3. Confirm that changes improve both newcomer onboarding and developer orientation.
4. If something is ambiguous in the codebase, document the ambiguity carefully instead of guessing.

In your final response, summarize:

- the main wiki areas you updated
- important newly documented, changed, or removed behavior
- any remaining ambiguities or places that still need clarification from the source repository
