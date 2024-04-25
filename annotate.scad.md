# LibFile: annotate.scad

Functions and modules for annotating OpenSCAD models
Annotations are in-scene flyout blocks of information on specific models.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";

## File Contents

1. [Section: Modules that Apply Annotations to Models](#section-modules-that-apply-annotations-to-models)
    - [`label()`](#module-label) – Apply a label annotation to a hierarchy of children modules
    - [`desc()`](#module-desc) – Apply a description annotation to a hierarchy of children modules
    - [`partno()`](#module-partno) – Apply a part-number annotation to a hierarchy of children modules
    - [`partno_attach()`](#module-partno_attach) – attachable-aware partno() module
    - [`spec()`](#module-spec) – Apply a specification annotation to a hierarchy of children modules
    - [`obj()`](#module-obj) – Apply an Object annotation to a hierarchy of children modules

2. [Section: Annotating Modules](#section-annotating-modules)
    - [`annotate()`](#module-annotate) – Annotate a shape or model within scene


## Section: Modules that Apply Annotations to Models

Labeling and describing shapes and models with Annotations happens in two steps. The first step applies the annotation,
be it a simple label ("tab-A"), a descriptive block of text ("fits into slot B"), a part-number ("A-001-X"), or
whatever; the second step produces the in-scene textual elements applied to the shape, the actual act of annotation.

The modules in this section do the first step: they apply the notes and annotation to child shapes and models, to be
rendered into an annotation in the next step.

### Module: label()

**Synopsis:** Apply a label annotation to a hierarchy of children modules

**Usage:** 

- label(name) [CHILDREN];

**Description:** 

Applies `name` as a label. A label is a simple, discrete name useful in directions or
explanations, such as "tab A" or "slot B". When annotated, labels have the largest and
most prominent display.

Label assignment is hierarchical, in that all children beneath the `label()` call will
have the same label. Label assignment is singular, in that there is only ever
one label assigned to a 3D element when annotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | A string to set as the label for all child elements.


Calling `label()` with no `name` argument clears the presence of a label annotation
for subsequent children.

**Example 1:** assigning a label: the cuboid is assigned label "A", and when annotated, that label appears:

<img align="left" alt="label() Example 1" src="images/annotate/label.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10)
        annotate(show=["label"]);

<br clear="all" /><br/>

**Example 2:** labels apply to all models within the child hierarchy: the cuboid is assigned label "A" and that shows when annotated as in Example 1; the child sphere inherits that same label, and shows that when annotated:

<img align="left" alt="label() Example 2" src="images/annotate/label_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10) {
        annotate(show=["label"]);
        up(10)
          sphere(6)
            annotate(show=["label"]);
      }

<br clear="all" /><br/>

**Example 3:** Changing labels in the hirearchy: the cuboid is assigned label "A", and later in the hirearchy the sphere is assigned an `undef` label, clearing its assignment of "A". The child to that sphere, the smaller cuboid, is assigned label "B". All three elements show the correct label (or lack of label) when annotated:

<img align="left" alt="label() Example 3" src="images/annotate/label_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10) {
        annotate(show=["label"]);
        up(10)
          label(undef)
          sphere(6) {
            annotate(show=["label"]);
            label("B")
              back(12)
                cuboid(6)
                  annotate(show=["label"]);
          }
      }

<br clear="all" /><br/>

---

### Module: desc()

**Synopsis:** Apply a description annotation to a hierarchy of children modules

**Usage:** 

- desc(name) [CHILDREN];

**Description:** 

Applies `name` as a description. A description is additional context, a few short words.

Descriptions are hierarchical, in that all children beneath the `desc()` call will
have the same description. Description assignment is singular, in that there is only ever
one description assigned to a model when annotated.

This is a convienence module for setting the description without calling `annotate()`,
and should be used sparingly.
Ideally, descriptions are specified at annotation time, to provide additional
context to the model part, alongside the label, part-number, specification, and object
details. Using `desc()` allows context to be created within models without forcing
an `annotate()` call in the model.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | A string to set as the desc for all child elements.


Calling `desc()` with no `name` argument clears the presence of a label annotation
for subsequent children.

**Example 1:** assigning a description:

<img align="left" alt="desc() Example 1" src="images/annotate/desc.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    desc("A very special cuboid")
      cuboid(10)
        annotate(show=["desc"]);

<br clear="all" /><br/>

**Example 2:** a description applies to all models within the child hierarchy: a description is assigned above the cuboid, and it is present for all elements below that hirearchy:

<img align="left" alt="desc() Example 2" src="images/annotate/desc_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    desc("Special cube")
      cuboid(10) {
        annotate(show=["desc"]);
        up(10)
          sphere(6)
            annotate(show=["desc"]);
      }

<br clear="all" /><br/>

**Example 3:** Precedence is given to `annotate()` for descriptions: when `desc()` is used in the same hirearchy as an `annotate()` call with a description, the description provided to `annotate()` will be shown:

<img align="left" alt="desc() Example 3" src="images/annotate/desc_3.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    desc("A good cuboid")
      cuboid(10)
        annotate("Not such a great cube, actually", show=["desc"]);

---

### Module: partno()

**Synopsis:** Apply a part-number annotation to a hierarchy of children modules

**Usage:** 

- partno(val) [CHILDREN];

**Description:** 

Appends `val` to existing part-numbers. A part-number is an identifier for discrete sub-sections of
a model.

Appends `val` to existing part-numbers to all children hirearchically beneath the `partno()` call.
Part-numbers are hirearchical and cumulatively collected, implying a chain of parentage.
Calling `partno()` multiple times in a child hirearchy will add each call's `val` to the part-number
element list.
When annotated, the elements in the list of part-numbers are collected with a hyphen (`-`) at the
specified level.

A fully-collected part-number has the following format:
```
partno = mech-number, sep, [ label, sep ], part-number, sep, { part-number, sep } ;
sep = "-" ;
chars = a .. z, A .. Z, 0 .. 9, _ ;
mech-number = { chars } ;
label = { chars } ;
part-number = { chars } ;
```
Examples: `EX-1`, `EX-B-1`, `EX-B-1-02-2a`

Part-numbers are predicated on the existance of `MECH_NUMBER`, that uniquely identifies the entire
mechanism being modeled (eg, `002`). *(OpenSCAD doesn't offer the facility to query the filename
being operated on for reasons beyond knowing, and this variable must be set somehow.)* Ideally
the `MECH_NUMBER` value is set in your model just after where `openscad_annotations/annotate.scad` is included.)*


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`val`                | A string to append to the current part numbers.
`start_new`          | A boolean which, if set to `true`, clears previous part numbers from the hirearchy before applying `val`. Default: `false`


**Parting out:** Part-numbers have a second use, in addition to providing annotation markings for models: `partno()`
provides a deliniation of parts within the model. Parts within the model that are delineated
can be automatically expanded, parted-out, for examination or construction. This is especially
useful for visualizing the internal aspects of models with that have moving parts not easily seen.

Part expansion applies to the entire scene, by setting `EXPAND_PARTS` within the .scad file to `true`.
When `EXPAND_PARTS` is set to `true`, calls to `partno()` will translate its children to a
new position in the scene. The position is derived *from* the part-number, and should reasonably
relocate deliniated parts via `move()` so that inspection or construction is eased.


**Example 1:** simple `partno()` use: the cube is part number `1`, and is annotated to show that:

<img align="left" alt="partno() Example 1" src="images/annotate/partno.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      cuboid(30)
        annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 2:** hirearchical part-number use: children inherit the part-number of their ancestors; this single child tree yields parts `EX-30`, `EX-30-16`, and `EX-30-16-5`

<img align="left" alt="partno() Example 2" src="images/annotate/partno_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(30)
      cuboid(30) {
        annotate(show=["partno"]);
          attach(TOP, BOTTOM)
            partno(16)
              cuboid(16) {
                annotate(show=["partno"]);
                  attach(TOP, BOTTOM)
                    partno(5)
                      cuboid(5)
                        annotate(show=["partno"]);
            }
       }

<br clear="all" /><br/>

**Example 3:** setting, then clearing, a part-number, to start a new part-number inheritance; the cube at part-number `5` has its inheritance reset, yielding parts `EX-30`, `EX-30-16`, and `EX-5`, even though they are all within the same child tree

<img align="left" alt="partno() Example 3" src="images/annotate/partno_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(30)
      cuboid(30) {
        annotate(show=["partno"]);
          attach(TOP, BOTTOM)
            partno(16)
              cuboid(16) {
                annotate(show=["partno"]);
                  attach(TOP, BOTTOM)
                    partno(5, start_new=true)
                      cuboid(5)
                        annotate(show=["partno"]);
            }
       }
    

<br clear="all" /><br/>

**Example 4:** part-number values can be strings:

<img align="left" alt="partno() Example 4" src="images/annotate/partno_4.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno("r2")
      cuboid(30)
        annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 5:** if present, part-numbers incorporate labels when annotated:

<img align="left" alt="partno() Example 5" src="images/annotate/partno_5.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      partno(1)
        cuboid(30)
          annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 6:** if you're working with a BOSL2 distributor that sets `$idx` as a side-effect, naturally you can leverage that within `partno()`:

<img align="left" alt="partno() Example 6" src="images/annotate/partno_6.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      zrot_copies(n=5, r=20, subrot=false)
        partno($idx)
          sphere(r=3)
            annotate(show=["partno"], anchor=TOP, leader_len=3);

<br clear="all" /><br/>

**Example 7:** un-parted sphere-within-sphere: a sphere (`EX-1-2`) exists within another, hollow sphere (`EX-1`), but isn't visible by design:

<img align="left" alt="partno() Example 7" src="images/annotate/partno_7.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
       diff()
         sphere(d=20) {
           attach(CENTER)
             tag("remove")
               sphere(d=19);
    
           annotate(show="ALL");
    
           attach(CENTER)
             tag("keep")
               partno(2)
                 sphere(d=10)
                   annotate(show="ALL");
         }

<br clear="all" /><br/>

**Example 8:** parted-out sphere-within-sphere: same example as above, a sphere-within-a-sphere, but expanded: `EX-1-2` and `EX-1` are relocated via `partno()`, and both parts of the model are shown:

<img align="left" alt="partno() Example 8" src="images/annotate/partno_8.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    EXPAND_PARTS = true;
    partno(1)
       diff()
         sphere(d=20) {
           attach(CENTER)
             tag("remove")
               sphere(d=19);
    
           annotate(show="ALL");
    
           attach(CENTER)
             tag("keep")
               partno(2)
                 sphere(d=10)
                   annotate(show="ALL");
         }

<br clear="all" /><br/>

---

### Module: partno\_attach()

**Synopsis:** attachable-aware partno() module

**Usage:** 

- [ATTACHABLE] partno_attach() [CHILDREN];

**Description:** 

Combines the functionality of BOSL2's `attach()` and `partno()`.

You'll need to review the documentation for `attach()`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`from`               | The vector, or name of the parent anchor point to attach to.
`to`                 | Optional name of the child anchor point.  If given, orients the child such that the named anchors align together rotationally.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`overlap`            | Amount to sink child into the parent.  Equivalent to `down(X)` after the attach.  This defaults to the value in `$overlap`, which is `0` by default.
`partno`             | A string to append to the current part numbers. When `partno` is unspecified, `partno_attach()` behaves the same as `attach()`. If `partno` is set to the literal value `"idx"`, the attach value `$idx` will be used. Default: `undef`
`norot`              | If true, don't rotate children when attaching to the anchor point.  Only translate to the anchor point. Default: `false`
`start_new`          | A boolean which, if set to `true`, clears previous part numbers from the hirearchy before applying `val`. Default: `false`
`distance`           | When parting out, use `distance` to specify how far away to place attached elements. Default: `60`

**Side Effects:** 

- `$idx` is set to the index number of each anchor if a list of anchors is given.  Otherwise is set to `0`.
- `$attach_anchor` for each `from=` anchor given, this is set to the `[ANCHOR, POSITION, ORIENT, SPIN]` information for that anchor.
- `$attach_to` is set to the value of the `to=` argument, if given.  Otherwise, `undef`
- `$attach_norot` is set to the value of the `norot=` argument.
- `$_anno_partno` is set to the combined value of previously set `$_anno_partno` plus the new `partno`.


**Parting out:** Part-numbers have a second use, in addition to providing annotation markings for models: `partno_attach()`
provides a deliniation of parts within the model. Parts within the model that are delineated
can be automatically expanded, parted-out, for examination or construction. This is especially
useful for visualizing the internal aspects of models with that have moving parts not easily seen.

Part expansion applies to the entire scene, by setting `EXPAND_PARTS` within the .scad file to `true`.
When `EXPAND_PARTS` is set to `true`, calls to `partno_attach()` will translate its children to a
new position in the scene, along the vector of their attachment. Unlike `partno()` (which places
parted elements throughout the scene based on the value of the partno), `partno_attach()` negatively increases
the `overlap`, dragging the child along its attached vector to a position hopefully far enough away
from the parent to illustrate its placement. In addition, a thin leader line is drawn between the
parent and child, clarifying placement and relation.

**Todo:** 

- leader lines between children, parents are drawn with a cylinder, itself attached to the anchor point. I'd much rather that be a dashed stroke.

**Example 1:** `partno()`'s Example 2, above, but with using `partno_attach()`: a hirearchical part-number use, showing inheritance of the part-numbers within a tree:

<img align="left" alt="partno\_attach() Example 1" src="images/annotate/partno_attach.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(30)
      cuboid(30) {
        annotate(show=["partno"]);
        partno_attach(TOP, BOTTOM, partno=16)
          cuboid(16) {
            annotate(show=["partno"]);
            partno_attach(TOP, BOTTOM, partno=5)
              cuboid(5)
                 annotate(show=["partno"]);
          }
      }

<br clear="all" /><br/>

**Example 2:** `partno()`'s Example 6, above, but with `partno_attach()`: using `$idx` as a value doesn't work with `partno_attach()` (because at the time of invocation, `$idx` isn't set correctly), but you *can* use the literal string `"idx"` as a value, and `partno_attach()` will do the right thing. This works in a distributor, and also when specifying multiple attachable anchor points in a single attach call:

<img align="left" alt="partno\_attach() Example 2" src="images/annotate/partno_attach_2.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      cuboid(30)
        partno_attach([TOP,BOTTOM,LEFT,RIGHT,FWD,BACK], BOTTOM, partno="idx")
          sphere(r=3)
            annotate(show=["partno"], anchor=TOP, leader_len=3);

**Example 3:** a simple `partno_attach()` relation, with `EXPAND_PARTS` set as `false` (which is the default):

<img align="left" alt="partno\_attach() Example 3" src="images/annotate/partno_attach_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    EXPAND_PARTS = false;
    label("A")
        tube(id=4, od=8, h=5) {
            annotate(show=["label", "partno"]);
            partno_attach(CENTER, undef, 0, 1)
                cyl(d=4, h=10)
                    annotate(show=["label", "partno"]);
        }

<br clear="all" /><br/>

**Example 4:** the same `partno_attach()` relation, with expansion enabled:

<img align="left" alt="partno\_attach() Example 4" src="images/annotate/partno_attach_4.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    EXPAND_PARTS = true;
    label("A")
        tube(id=4, od=8, h=5) {
            annotate(show=["label", "partno"]);
            partno_attach(CENTER, undef, 0, 1)
                cyl(d=4, h=10)
                    annotate(show=["label", "partno"]);
        }

<br clear="all" /><br/>

---

### Module: spec()

**Synopsis:** Apply a specification annotation to a hierarchy of children modules

**Usage:** 

- spec(list) [CHILDREN];

**Description:** 

Applies given `list` as a series of `[key, value]` pair specifications to all children hirearchially beneath the `spec()` call.
When annotated, the specification will have its pairs displayed in a *key=value* layout.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`list`               | A list of specifications. Specifications are *assumed* to be lists, of the `[key, value]` format.


Calling `spec()` with no `list` argument clears the presensce of the specification annotation for all
subsequent children.

**Todo:** 

- Currently, `spec()` and `obj()` conflict with each other, and until that gets resolved, don't use them both on the same annotation.

**Example 1:** a basic specification:

<img align="left" alt="spec() Example 1" src="images/annotate/spec.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    spec([["cuboid"], ["s", 10]])
      cuboid(10)
        annotate(show=["spec"]);

<br clear="all" /><br/>

**Example 2:** explicit argument specification:

<img align="left" alt="spec() Example 2" src="images/annotate/spec_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    spec([
        ["cuboid"],
        ["x", 10], ["y", 20], ["z", 8],
        ["anchor", CENTER]
        ])
      cuboid([10, 20, 8], anchor=CENTER)
        annotate(show=["spec"]);

<br clear="all" /><br/>

---

### Module: obj()

**Synopsis:** Apply an Object annotation to a hierarchy of children modules

**Usage:** 

- obj(object) [CHILDREN];

**Description:** 

Applies given `object` as a model specification to all children hirearchically beneath the `obj()` call.
When annotated, the object will have its attributes and values displayed in a *key=value* layout.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`object`             | An object of any type.


Object modules *should* call `obj()` with their own object entries immediately before calling `attachable()`,
to prevent accidental hierarchical transfer of objects when it's not desired.

Calling `obj()` with no `object` argument clears the presence of the object annotation
for subsequent children.

**Todo:** 

- Currently, `spec()` and `obj()` conflict with each other, and until that gets resolved, don't use them both on the same annotation.
- obj() documentation is lacking, only because I don't feel like providing a mythical Object handler. 507common has the best examples, it'll be clearer in that repo.

---

## Section: Annotating Modules

Labeling and describing shapes and models with Annotations happens in two steps. The first step applies the annotation;
the second step produces the in-scene textual elements applied to the shape, the actual act of annotation, where the
various labels and tags are assembled into a flyout that provides context to the viewer as to what exactly they're
looking at.

The modules in this section do the second step: they pull together the locally-scoped variables, create a text block with
all the relevant and selected annotations, and drop it in-scene with a flyout attached to the shape or model.

### Module: annotate()

**Synopsis:** Annotate a shape or model within scene

**Usage:** 

- [ATTACHABLE] annotate();
- [ATTACHABLE] annotate(<desc>, <show=["label", "desc"]>, <anchor=RIGHT>, <label=undef>, <partno=undef>, <spec=undef>, <obj=undef>, <leader_len=30>, <color=undef>, <alpha=undef>);

**Description:** 

When called as a child to an attachable element, `annotate()` creates a flyout block of text
using scoped variables to describe the element being annotated. Text and flyout leader lines from
`annotate()` are shown while previewing models (as when a scene is shown using the Preview function, or by
using `<F5>`). Annotations are not generated during a proper render (as when using `<F6>`): if annotations
are needed within the scene in a render, set `RENDER_ANNOTATIONS` to `true` somewhere within your .scad file.

Annotation types displayed can be selected by passing a list via the `show` argument; valid types of annotation are
`label`, `partno`, `spec`, `obj`, and `desc`. The `show` argument will also accept the string `ALL`, to display all
annotation types, as well as `NONE`, to show none. By default, `label` and `desc` will be shown, if they are set.

**Figure 1:** supported annotation types shown in the flyout below: a `label` of `L`, a singular `partno` of `001`, a `desc` set to `descriptive text`, a `spec`, and an `obj`:

<img align="left" alt="annotate() Figure 1" src="images/annotate/annotate_fig1.png" width="320" height="240">

<br clear="all" />


These flyouts are connected to their parent model via a leader-line. The leader-line attaches to the anchor point on the parent
as set by the `anchor` argument given to `annotate()`. If there isn't an `anchor` specified, `annotate()` will use `RIGHT`.
The leader-line length can be adjusted with the `leader_len` argument.
Flyouts are constructed in the `color` color, with their transparency set with `alpha`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`desc`               | An optional description that only applies to this annotation text block. No default.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`show`               | A list of annotation types to display, if there is a value for them. Default: `["label", "desc"]`
`anchor`             | A named standard anchor **on the parent** to the `annotate()` call. Default: `RIGHT`
`label`              | Sets a label if one is not already set within the child hirearchy above this `annotate()` call. No default.
`partno`             | Sets a part-number if one is not already set within the child hirearchy above this `annotate()` call. No default.
`spec`               | Sets a specification list if one is not already set within the child hirearchy above this `annotate()` call. No default.
`obj`                | Sets an object if one is not already set within the child hirearchy above this `annotate()` call. No default.
`leader_len`         | Defines the length of the leader lines used for flyouts. Default: `30`
`color`              | Sets the color the annotation is displayed in. Default: `black`
`alpha`              | Sets the transparency the annotation is displayed with. Default: `0.5`


Orientation is an oddly-solved problem for annotation models that are attached to parents.
`annotate()` takes steps to keep the text oriented forward to the default viewport, towards the negative Y-axis
or `FWD`. Those steps try to step in when the parent's orientation is other than `UP`: for
example, if the parent's orientation is `FWD`, the annotation's orientation is adjusted to
`BACK`, to keep the text viewable. This activity breaks down a little when parent orientation
is a combination, such as `TOP+RIGHT`. This activity breaks down completely when the parent
rotated after it and the annotation is rendered: avoid doing that.

**Todo:** 

- gotta document behavior on orientation vs rotation with flyouts.
- The default of blocks to be shown should be "ALL", and `show` should exist to *limit* what is shown.
- obj() documentation is lacking, only because I don't feel like providing a mythical Object handler. 507common has the best examples, it'll be clearer in that repo.

**Example 1:** A simple annotation with just a label:

<img align="left" alt="annotate() Example 1" src="images/annotate/annotate.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10)
        annotate();

<br clear="all" /><br/>

**Example 2:** Same as Example 1, but with some descriptive text:

<img align="left" alt="annotate() Example 2" src="images/annotate/annotate_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10)
        annotate("critical part");

<br clear="all" /><br/>

**Example 3:** Annotating a part with its inherited part-numbers, and its label `A`, and the `MECH_NUMBER` for the entire model `EX`:

<img align="left" alt="annotate() Example 3" src="images/annotate/annotate_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      partno("01")
        cuboid(10)
          attach(BOTTOM, TOP)
            partno("01")
              cuboid(20)
                annotate(show=["ALL"]);

<br clear="all" /><br/>

**Example 4:** Excluding annotation types from being annotated, even if they are present, won't show them. In this case, only the part-number is shown:

<img align="left" alt="annotate() Example 4" src="images/annotate/annotate_4.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      partno(10)
        cuboid(10)
          annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 5:** If none of the annotations selected to be shown have values, no annotation flyout will be created:

<img align="left" alt="annotate() Example 5" src="images/annotate/annotate_5.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      cuboid(10)
        annotate(show=["partno"]);

<br clear="all" /><br/>

---

