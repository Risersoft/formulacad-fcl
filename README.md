# FormulaCAD FCL — Language, Samples and Library

[FCL](https://formulacad.com/fcl-language) brings an Excel-like, formula-driven approach to engineering design: express dimensions and relationships as formulas, then build the model they describe. Named parameters, reusable functions and readable CAD features keep the design editable.

[FormulaCAD](https://formulacad.com/) brings together an FCL editor, parameter forms, visual tools and built-in AI on the web and Desktop. Work with documents in GitHub, local documents on Desktop, or managed components that other designs can reference by key.

**[Explore this repository's models interactively →](https://formulacad.com/repo/list/github/Risersoft/formulacad-fcl)** — view the CAD and inspect its editable FCL in your browser.

This repository contains the public language reference, editable example models and standard-library definitions. The FormulaCAD application and CAD engine are separate from this repository.

FormulaCAD connects parts, assemblies, sheet metal, 2D drafting, drawings, presentations, BOM, FEM and CAM in one formula-driven engineering environment. Architectural, structural and MEP design use the same approach and authoring tools.

[FormulaCAD](https://formulacad.com/) is free for personal and commercial use, including professional projects and paid client work.

## Start here

- [Explore the bundled sample gallery](https://formulacad.com/sample/list) for examples covering FormulaCAD's supported design environments. The repository gallery linked above contains additional models shared through FormulaCAD posts and demonstrations.
- [Browse the component library](https://formulacad.com/library/list) for reusable definitions.
- [Open FormulaCAD](https://formulacad.com/app) to sign in and work on your own designs. Editing and hosted builds follow your account and workspace permissions.

## Repository contents

| Path | Contents |
| --- | --- |
| [`context.md`](context.md) | Language context and authoring guidance. |
| [`rules.catalog.json`](rules.catalog.json) | FCL rules and their supported arguments. |
| [`functions.json`](functions.json) | Expression functions and signatures. |
| [`index.json`](index.json) | Catalog of the new samples published from this repository. |
| [`Samples/FCL`](Samples/FCL) | Editable source for those samples. |
| [`Library/IS`](Library/IS), [`Library/EN`](Library/EN), [`Library/AISC`](Library/AISC) | Regional steel-section catalogs and FCL definitions. |

The bundled examples are maintained in FormulaCAD's [main gallery](https://formulacad.com/sample/list), rather than duplicated here. The root sample index includes only models published from this repository; it does not replace the regional library indexes.

## From text to CAD

A small part definition:

```fcl
#Env Part
params plate_len=100, plate_thk=4
box name=Plate length=$plate_len width=@($plate_len*0.6) height=$plate_thk
```

Change `plate_len` and the width stays at 60% of its length. Parameters make dimensions explicit, formulas preserve relationships, and features describe how the geometry is constructed. Assemblies can reuse managed components by key, for example `child name=Beam key="EN.IPE200" span=3000`. Use the current catalogs and examples for the environment and operations you need.

Documents preserve readable FCL in files. Managed components provide reusable keys and inputs. Rebuild referencing designs when you want them to pick up changes to their definitions or dependencies.

## AI-assisted design

Chat with FormulaCAD's [built-in assistant](https://formulacad.com/generative-ai) on the web or Desktop to create and revise editable CAD, then develop drawings and presentations from the same design. The assistant works with document context, CAD tools and build feedback; you inspect the result and choose what to apply and save.

Authorized external AI agents can also work with FormulaCAD through the application's MCP capabilities. Developers building their own AI workflows can use this repository's context, catalogs and examples directly.

Published examples include their editable FCL so readers can inspect the design, change parameters and reproduce it. Sample descriptions explain relevant limitations; engineering concepts are not automatically manufacturing-ready or validated for strength.

## Standard components

The library contains IS, EN and AISC steel-section definitions with regional indexes and parametric FCL. Inspect the corresponding catalog for available keys and dimensions, then pass the required inputs when referencing a component. These definitions can be reviewed as text alongside the designs that use them.

## Contributing and license

Corrections to language guidance, sample models and library definitions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Include enough information to reproduce a modeling issue and explain the intended geometry.

Repository contents are available under the [MIT License](LICENSE). Execution, rendering and application services are provided by FormulaCAD.

[FormulaCAD](https://formulacad.com/) · [FCL guide](https://formulacad.com/fcl-language) · [AI workflow](https://formulacad.com/generative-ai) · [Contact](https://formulacad.com/contact)
