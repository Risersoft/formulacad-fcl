# FCL authoring guide for AI and agents

This is the entry guide for authoring FormulaCAD Language (FCL) using the public reference. Read it together with the relevant environment files before generating a design.

## Load the reference

1. Read the [reference index](https://formulacad.com/fcl/reference/index.json). The [reference page](https://formulacad.com/fcl/reference) lists the same files for browsing.
2. Choose the document environment. Fetch every URL in that environment's `read` list, including the [function catalog](https://formulacad.com/fcl/reference/functions.json). A relative URL is relative to https://formulacad.com.
3. For **Assembly**, read **both Assembly and Part guidance and rules**. Apply Part operations only inside inline `part ... endpart` bodies; keep the outer document `#Env Assembly`.
4. Structure and MEP require Architecture guidance and rules for their physical companion; follow the index read list. If a document references another design, read that source and the reference material for its environment as needed to understand it. Do not invent source names, dimensions or occurrence paths.
5. Consult relevant [built-in examples](https://formulacad.com/sample/list), [repository examples](https://formulacad.com/repo/list/github/Risersoft/formulacad-fcl) and [library members](https://formulacad.com/library/list).

The raw Markdown and JSON endpoints require no sign-in. The index includes content checksums and a version fingerprint. Revalidate cached references when the deployed version changes. If a required reference cannot be retrieved, report that rather than guessing unsupported syntax.

## Discover component keys

Discover libraries through the [README library table](README.md#component-libraries), which links each library's browse page and anonymous JSON index, for example [IS/index.json](https://formulacad.com/library/IS/index.json).

Read `standard`, then choose an existing member under `families.<family>.items`. The full component key is `<standard>.<item-key>`; for example, `IS` and `ISMC200` produce `IS.ISMC200`. The family name is a grouping, not an additional key segment. Library pages also display the exact full key.

Read family and member `inputParams`, member `params`, and any catalog usage notes before authoring. Respect the published inputs; catalog dimensions are not automatically override parameters. Use the complete key in the `child` rule and do not invent members or keys. Dependencies outside the public library must be supplied with the design.

## Author and verify

Produce complete FCL with the correct `#Env` declaration. Preserve formulas, units and references. Ask for missing essential inputs; describe deliberate simplifications. Build and inspect the design in FormulaCAD when execution is available, using diagnostics to correct errors. If you cannot execute it, state that the source is unbuilt; never claim validation or visual inspection you did not perform. A rendered image alone does not establish engineering suitability.

The sections below explain shared FCL conventions. Environment catalogs define the available rules and arguments; follow their scope and do not invent operations.

---

# 1. What is FCL?

FCL (FormulaCAD Language) is a **declarative DSL for parametric CAD**.

It describes:

* 3D **parts**
* 3D **assemblies**
* reusable **curve** definitions
* **2D geometry**
* **drawings**
* **presentations**
* **architectural buildings and spaces**
* **structural analysis and foundation bearing**
* **MEP equipment and service routes**
* **finite element studies (FEM)**
* **machining operations (CAM)**

Properties:

* deterministic — same FCL → same CAD
* rule-based
* no loops / conditionals
* Co-ordinate system is Z-UP (X=Longitudinal, Y=Transverse, Z=Height)
* geometry produced through **rules with parameters and explicitly evaluated expressions**

---

# 2. External Data You May Be Given

## 2.1 `rules.{env}.json`

Defines all **available rules**.

Example rules:

```text
circle
line
rect
extrude
revolve
child
```

Each rule contains:

* `ShortKey`
* `Variants`
* `Params`

Each parameter defines:

* `Key`
* `Type`
* `Required`
* optional `Aliases`
* optional `Enums`

### Important rule

You must only emit **rules and parameters defined here**.

The only universal parameter typically available across rules is:

```text
qty
```

---

## 2.2 `functions.json`

Defines allowed functions.

Examples:

```text
@rotZDeg(angle)
@rotXDeg(angle)
@mulMat(A,B)
```

Rules:

* use only listed functions
* respect argument types
* respect argument counts

Example:

```text
rotation=@rotZDeg(90)
```

---

## 2.3 Component and library keys

Browse https://formulacad.com/library/list, open the appropriate family/member page, and use the exact displayed Library key. For example:

```fcl
child name=Channel key="IS.ISMC200"
```

Read that member's available parameters before supplying overrides. Do not invent keys. For other referenced designs, use only definitions and dependencies that the user has provided or made available.

---

# 3. Component Parameters (`params`)

FCL supports **first-class parameter declarations**.

Syntax:

```text
params name=value
params name:type=value
params a=10, b=20, c=30
```

Use singular `param` for one declaration with viewer metadata. It uses the same
parameter scope and evaluator as compact `params`:

```text
param width:number=100mm input=true name="Width" group="Size" unit="mm" min=10 max=200 step=5
param size:string="S" input=true choices=[["S","Small"],["L","Large"]]
```

Supported metadata: `name`, `notes`, `group`, `unit`, `input`, `inprint`,
`inputformula`, `check`, `order`, `min`, `max`, `step`, `control`, and `choices`.
Metadata values are literals; formula attributes contain quoted expressions.
Only eligible inputs are exposed by the viewer. Bounds and choices are validated
by the shared evaluator as well as the controls. Duplicate declarations in the
same scope (including mixed `param`/`params`) and duplicate metadata are errors.

Rules:

* multiple parameters per line allowed
* multiple `params` statements allowed
* may appear at file top
* may appear inside inline parts/assemblies
* parameters are evaluated **in source order** within the same scope
* later parameters may reference earlier parameters in the same `params` block or previous `params` lines in that scope

---

## 3.1 Allowed Types

```text
number
bool
string
ref
point
list
axis
plane
matrix
expr
```

Type may be omitted when obvious.

---

## 3.2 Type inference rules

Type inference is **structure-based**.

### number

```text
800
20.5
800mm
8deg
```

### bool

```text
true
false
```

### string

```text
"ABC"
'IPE200'
```

### ref

```text
#Something
```

### point

Both forms are valid:

```text
(x,y)
(x,y,z)
@point(x,y)
@point(x,y,z)
```

### axis / vector

Both forms are valid:

```text
((x,y,z))
@vector(x,y,z)
```

### list

Both forms are valid:

```text
[a,b,c]
@list(a,b,c)
```

### matrix

Both forms are valid:

```text
[[a,b,c],[d,e,f],[g,h,i]]
@matrixl(@list(a,b,c),@list(d,e,f),@list(g,h,i))
```

### expr

```text
@( ... )
```

### Parenthesis semantics

* `( ... )` → point
* `(( ... ))` → vector / axis
* `( ... )` is **not** top-level expression grouping
* top-level expressions must use `@(...)`

### Structured literal forms

The following shorthand forms are valid:

```text
(x,y)
((x,y,z))
[a,b,c]
[[...],[...]]
```

The following explicit function forms are also valid:

```text
@point(x,y)
@vector(x,y,z)
@list(a,b,c)
@matrixl(@list(...),@list(...))
```

### Notes

* No heuristic inference such as list length is used
* Structure determines type
* Both shorthand and explicit function syntax are valid where the target type permits them

---

## Evaluation Model

FCL does not evaluate expressions implicitly.

All **top-level** evaluation must be explicitly marked using `@`.

Examples:

```text
param=10
param=$x
param=@func(...)
param=@(...)
```

This ensures:

* no ambiguity about evaluation
* clear separation between FCL and formula engine

Rules:

* Bare expressions like `$a+$b` are **not allowed as top-level values**
* Inside structured values and function arguments, bare expressions are allowed
* `$param` alone is allowed
* `@function(...)` is allowed

Examples:

```text
param=@($x+$y)
c=($edge + $index*$pitch, $width/2)
.translate=@vector($dx,$dy,$dz)
@foo($a+$b, 10)
```

---

## 3.3 Example parameter declarations

```text
params plate_len=800, plate_wid=400, plate_thk=20
params hole_r=12, hole_edge=50
params beamProfile="IPE200"
params basePlane:plane=#XY_Plane
params origin:point=(0,0,0)
params dir:axis=((0,0,1))
params vals:list=[10,20,30]
params rot:matrix=[[1,0,0],[0,1,0],[0,0,1]]
params gap:expr=@($a+$b)
```

---

# 4. Feature Syntax

General form:

```text
featureKey key=value key=value ...
```

Example:

```text
circle name=hole1 c=(0,0) r=10
rect p1=(0,0) p2=(100,50) mode=2p
extrude profile=#base distance=20 mode=add
```

Explicit-function forms are also valid:

```text
rect p1=@point(0,0) p2=@point(100,50) mode=2p
```

---

## 4.1 Multiline features

Features may span multiple lines.

Continuation lines must contain **only key=value pairs**.

Example:

```text
circle
    c=(10,0)
    r=5
```

Do **not repeat the feature key** on continuation lines.

---

## 4.2 Optional grouping braces

```text
{
    circle
        c=(10,0)
        r=5
}
```

---

# 6. Expressions

Expressions must be explicitly evaluated using `@(...)` when they appear as top-level values.

Examples:

```text
@($a + $b)
@($edge + $index*$pitch)
```

Rules:

* Bare expressions like `$a+$b` are **not allowed** as top-level values
* All top-level expressions must be wrapped in `@(...)`
* `$param` alone is allowed
* `@function(...)` is allowed
* Inside structures and function arguments, bare expressions are allowed

Valid examples:

```text
param=@($x+$y)
circle c=($edge + $index*$pitch, $width/2) r=10
@foo($a+$b, $c/2)
(( $dx , $dy , $dz ))
[[1,0,0],[0,$c/2,0],[0,0,1]]
```

Invalid example:

```text
param=$x+$y
```

---

# 7. `$index` Pattern

Used with `qty`.

Example:

```text
circle
    c=($edge + $index*$pitch, $width/2)
    r=10
    qty=4
```

`$index` values are **1-based**:

```text
1,2,3
```

---

# 10. Topology Tags

Tags label faces or edges inside parts.

Example:

```text
tag name=MountFace sel=faces.top color="orange"
tag name=MountEdge sel=edges[7]
```

Parameters:

* `name`
* `sel`
* optional `color`

Selectors include:

```text
faces.top
faces.bottom
faces.left
faces.right
faces.front
faces.back
edges[n]
```

References:

```text
#Bracket1.MountFace
#Bracket1.faces.top
#Bracket1.edges[7]
```

---

# 11. BOM Blocks

Assemblies and drawings may contain BOM blocks.

Example:

```text
bom
    params part_no="A1"
    params qty=4
endbom
```

Rules:

* may contain `params`
* represent metadata
* do not create geometry

---

# 12. Rule & Param Correctness (using `rules.{env}.json`)

For every feature (rule) you emit:

1. The feature key (e.g. `circle`, `rect`, `extrude`, `child`) must exist in `rules.{env}.json` as `ShortKey`.

2. If the rule has multiple `Variants`, choose parameters that match exactly one variant.

   Use `mode=...` if required to disambiguate.

3. Every parameter must:

   * exist in the variant’s `Params` list, or be `qty`
   * have a compatible type

4. Missing required parameters → **do not emit the feature**.

Do **not invent** new rule names or parameters.

Inline placement operations (`.rx=`, `.translate=`, `.xy:mate(...)`) are **not part of catalog parameters** and are validated separately.

---



Use the relevant environment rules and function signatures, check parameter defaults against their constraints, and keep the design consistent with the requested engineering intent.
