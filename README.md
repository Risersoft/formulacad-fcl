# FormulaCAD FCL — Language and Examples

[FCL](https://formulacad.com/fcl-language) brings an Excel-like, formula-driven approach to engineering design: express dimensions and relationships as formulas, then build the model they describe. Named parameters, reusable functions and readable CAD features keep the design editable.

[FormulaCAD](https://formulacad.com/) brings together an FCL editor, parameter forms, visual tools and built-in AI on the web and Desktop. Work with documents in GitHub, local documents on Desktop, or managed components that other designs can reference by key.

**[Explore this repository's models interactively →](https://formulacad.com/repo/list/github/Risersoft/formulacad-fcl)** — view the CAD and inspect its editable FCL in your browser.

This repository contains the AI authoring entry guide and editable example models. The deployed [FCL reference](https://formulacad.com/fcl/reference) serves shared environment guidance, rules and functions; reusable libraries are published through the FormulaCAD web app. The FormulaCAD application and CAD engine are separate from this repository.

FormulaCAD connects parts, assemblies, sheet metal, 2D drafting, drawings, presentations, BOM, FEM and CAM in one formula-driven engineering environment. Architectural, structural and MEP design use the same approach and authoring tools.

[FormulaCAD](https://formulacad.com/) is free for personal and commercial use, including professional projects and paid client work.

## Start here

- [Explore the bundled sample gallery](https://formulacad.com/sample/list) for examples covering FormulaCAD's supported design environments. The repository gallery linked above contains additional models shared through FormulaCAD posts and demonstrations.
- [Browse the component library](https://formulacad.com/library/list) for reusable definitions.
- [Open FormulaCAD](https://formulacad.com/app) to sign in and work on your own designs. Editing and hosted builds follow your account and workspace permissions.

## Repository contents

| Path | Contents |
| --- | --- |
| [`context.md`](context.md) | Entry guide for AI and agents, with reference-loading instructions. |
| [`index.json`](index.json) | Catalog of the new samples published from this repository. |
| [`Samples/FCL`](Samples/FCL) | Editable source for those samples. |

The bundled examples are maintained in FormulaCAD's [main gallery](https://formulacad.com/sample/list), rather than duplicated here. The root sample index includes only models published from this repository. Browse reusable libraries separately through the web links below.

## FCL reference

Explore the [FCL reference](https://formulacad.com/fcl/reference) for authoring guidance, rules and functions across FormulaCAD's design environments. Each guide explains the workflow, supported operations and working examples.

| Environment | Design workflow | Authoring guide | Rules |
| --- | --- | --- | --- |
| Part | Solid and sheet-metal modeling | [Guide](https://formulacad.com/fcl/reference/context/part.md) | [JSON](https://formulacad.com/fcl/reference/rules/part.json) |
| Assembly | Components, placement and inline parts | [Guide](https://formulacad.com/fcl/reference/context/assy.md) | [JSON](https://formulacad.com/fcl/reference/rules/assy.json) |
| 2D | Profiles, curves and annotations | [Guide](https://formulacad.com/fcl/reference/context/twod.md) | [JSON](https://formulacad.com/fcl/reference/rules/twod.json) |
| Drawing | Views, dimensions and documentation | [Guide](https://formulacad.com/fcl/reference/context/draw.md) | [JSON](https://formulacad.com/fcl/reference/rules/draw.json) |
| Presentation | Motion and visual explanations | [Guide](https://formulacad.com/fcl/reference/context/pres.md) | [JSON](https://formulacad.com/fcl/reference/rules/pres.json) |
| Architecture | Levels, walls, rooms and building components | [Guide](https://formulacad.com/fcl/reference/context/architecture.md) | [JSON](https://formulacad.com/fcl/reference/rules/architecture.json) |
| Structure | Analytical members, load cases and foundation bearing | [Guide](https://formulacad.com/fcl/reference/context/structure.md) | [JSON](https://formulacad.com/fcl/reference/rules/structure.json) |
| MEP | Equipment, ports and building-service routes | [Guide](https://formulacad.com/fcl/reference/context/mep.md) | [JSON](https://formulacad.com/fcl/reference/rules/mep.json) |
| FEM | Linear-static member and continuum analysis | [Guide](https://formulacad.com/fcl/reference/context/fem.md) | [JSON](https://formulacad.com/fcl/reference/rules/fem.json) |
| CAM | Stock, tools and three-axis machining operations | [Guide](https://formulacad.com/fcl/reference/context/cam.md) | [JSON](https://formulacad.com/fcl/reference/rules/cam.json) |

[Function catalog](https://formulacad.com/fcl/reference/functions.json) · [Machine-readable reference index](https://formulacad.com/fcl/reference/index.json)

For AI authoring, start with [context.md](context.md) and load the environment's files from the index. Assembly also requires Part guidance and rules for inline part bodies; Structure and MEP use Architecture reference material for their physical companion. The app serves the shared files directly, so this repository does not maintain duplicate catalogs.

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

Authorized external AI agents can also work with FormulaCAD through the application's MCP capabilities. Developers building their own AI workflows can start with this repository's context.md and follow its links to the shared reference.

Published examples include their editable FCL so readers can inspect the design, change parameters and reproduce it. Sample descriptions explain relevant limitations; engineering concepts are not automatically manufacturing-ready or validated for strength.

## Component libraries

Browse the published libraries in FormulaCAD to inspect available families, member dimensions and FCL, then reference components by key in your designs. These libraries are maintained in the web app rather than duplicated in this repository.

Reference a library member by its exact key, for example:

```fcl
child name=Channel key="IS.ISMC200"
```

Find members and parameters on the library pages or in the JSON indexes below. In an index, combine `standard` with a member key under `families.<family>.items`: `IS` + `ISMC200` gives `IS.ISMC200`. Use that exact key in your design's `child` rule; consult `inputParams` for supported inputs.

| Library | Contents | JSON index |
| --- | --- | --- |
| [AISC](https://formulacad.com/library/list/AISC) | American steel sections. | [index.json](https://formulacad.com/library/AISC/index.json) |
| [ALU](https://formulacad.com/library/list/ALU) | Aluminium profiles. | [index.json](https://formulacad.com/library/ALU/index.json) |
| [BIM](https://formulacad.com/library/list/BIM) | Building, equipment and services components. | [index.json](https://formulacad.com/library/BIM/index.json) |
| [EN](https://formulacad.com/library/list/EN) | European steel sections. | [index.json](https://formulacad.com/library/EN/index.json) |
| [IS](https://formulacad.com/library/list/IS) | Indian steel sections. | [index.json](https://formulacad.com/library/IS/index.json) |
| [SAMPLES](https://formulacad.com/library/list/SAMPLES) | Reusable example components. | [index.json](https://formulacad.com/library/SAMPLES/index.json) |
| [Browse all libraries](https://formulacad.com/library/list) | The current published library collection. | Index links on each library page. |

## Contributing and license

Corrections to language guidance and sample models are welcome. Report published library issues with the web link, component key and supporting reference. See [CONTRIBUTING.md](CONTRIBUTING.md). Include enough information to reproduce a modeling issue and explain the intended geometry.

Repository contents are available under the [MIT License](LICENSE). Execution, rendering and application services are provided by FormulaCAD.

[FormulaCAD](https://formulacad.com/) · [FCL guide](https://formulacad.com/fcl-language) · [AI workflow](https://formulacad.com/generative-ai) · [Contact](https://formulacad.com/contact)
