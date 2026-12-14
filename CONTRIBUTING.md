# Contributing to FormulaCAD FCL — Language and Examples

Thanks for your interest in contributing.

This repository contains the FCL language reference and editable sample models. Component libraries are published through the [FormulaCAD web app](https://formulacad.com/library/list), not maintained in this repository.

Models defined here are executed and rendered by the FormulaCAD platform. The platform itself is not part of this repository.

Changes here update the public reference and examples. They do not automatically publish library changes or update users' Documents and Components.

Because contributions affect downstream users, we review carefully and prioritize correctness.

---

## What you can contribute

**Library component corrections.**  
For a published library correction, open an issue with the web library link, component key, expected values and authoritative reference. The library files are maintained outside this repository.

**Specification clarifications.**  
If language in `context.md`, `rules.catalog.json`, or `functions.json` is ambiguous or incorrect, propose clearer wording.

**New sample models.**  
If a useful FCL pattern is not well represented in the `Samples/` directory, contribute a complete model that demonstrates it clearly.

**New regional standards.**  
If you want to propose adding JIS, GB, AS/NZS, BS, or another catalog, open an issue first to discuss scope and sourcing. Avoid starting large contributions without prior discussion.

**Function library specification extensions.**  
If a function would be genuinely useful and isn't documented in `functions.json`, propose an addition to the function library specification. The proposal should describe the function's name, parameters, return value, behavior, and expected edge cases.

You may also include an implementation sketch or reference algorithm where helpful, but note that `functions.json` defines the specification only. Actual function execution is implemented within the FormulaCAD platform.

---

## What you can't contribute here

**FCL language implementation changes.**  
The parser, engine, and runtime are not part of this repository. If you think there is a language design issue, open an issue to discuss.

**Platform features.**  
Requests or changes to the FormulaCAD platform (web editor, Desktop client, cloud service, rendering) are not implemented through this repository.

**Private catalogs.**  
If your organization has a proprietary component library, that belongs in your own FormulaCAD namespace, not in this repository.

---

## Before you open a PR

1. **Check the issue tracker.** Someone may already be working on the same thing.  
2. **Open an issue for anything non-trivial.** Small reference or sample corrections can be proposed directly. Report published library corrections as issues; larger changes should start with discussion.  
3. **Verify against the source standard.** Cite the specific clause, table, or page that supports your change.  
4. **Fork and branch.** One logical change per PR.

---

## Reporting a library correction

Open the component in the [web library](https://formulacad.com/library/list) and report:

- The library page link and component key.
- The current and expected dimensions or geometry.
- The source standard, clause, table or page supporting the correction.
- Whether the issue concerns catalog data or the FCL definition.

Use authoritative standards; commercial catalogs can provide secondary references where appropriate. Maintainers handle accepted library corrections in the library's own source and release workflow. Do not add replacement library directories here.

---

## Proposing a new standard catalog

Open an issue first.

Include:

- **Standard and scope** (e.g., JIS G 3192 hot-rolled sections)  
- **Estimated size** (families and components)  
- **Source availability** (published vs commercial)  
- **Template reuse vs new templates**

Maintainers will agree on the sourcing and contribution route for the web library before implementation.

---

## Writing new FCL samples

The `Samples/` directory contains complete, working models.

New samples should:

- Be complete and buildable in FormulaCAD  
- Demonstrate a specific pattern clearly  
- Follow existing conventions  
- Be tested before submission  

Keep samples focused — one model should illustrate one idea.

---

## Specification changes

Changes to `context.md`, `rules.catalog.json`, or `functions.json` affect all users and AI systems grounded on this repository.

- Wording clarifications are generally safe  
- Structural changes should start with an issue  

If the specification contradicts observed behavior, file an issue with both spec text and actual behavior.

---

## Issues and feedback

GitHub issues are the primary way to ask questions, share ideas, or suggest improvements.

You can open an issue for:

- Suggestions for improvements (language, samples, library, or overall workflow)  
- Questions about FCL usage  
- Ideas for new samples, functions, or library components  
- Problems with sample models (`Samples/`)  
- Errors or inconsistencies in the library  
- Issues with the FormulaCAD sample viewer or platform behavior  

If you’re unsure, go ahead and open an issue — we’ll guide you or redirect as needed.

---

## Review and merge process

**Who reviews.**  
Risersoft maintainers review all PRs, with domain expertise as needed.

**Review criteria:**
- Correctness against source  
- Consistency with existing patterns  
- Backward compatibility  
- Clarity  

**Review time.**  
We aim to review simple data corrections within a few days. Larger contributions may take longer.

**After merge.**  
Merged reference and sample changes become available in this repository. Web library and application changes follow their own release workflow.

---

## Licensing your contribution

By submitting a pull request, you agree that your contribution is licensed under the repository's MIT License.

If your contribution is derived from published standards, you are licensing your transformation of the data into FCL form — not the original standard.

---

## Code of conduct

Keep discussions constructive. Technical disagreement is fine; disrespectful behavior is not.

---

## Getting help

- Unsure if a contribution is appropriate? Open an issue  
- Questions about FCL? See https://formulacad.com/fcl-language  
- Want to discuss ideas? Open an issue with `discussion` tag  

Thanks for contributing.
