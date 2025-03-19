# LibFile: annotate.scad

Functions and modules for annotating OpenSCAD models
Annotations are in-scene flyout blocks of information on specific models.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";


*(Some aspects of annotation depend on the use of a file-wide global value
`MECH_NUMBER`, which uniquely identifies the entire mechanism being
modeled; eg, "002". OpenSCAD doesn't offer the facility to query the filename
being operated on for reasons beyond knowing, and this variable must be set somehow. Ideally
the `MECH_NUMBER` value is set in your model just after where `openscad_annotations/annotate.scad`
is included, as shown here. You should set it to whatever best makes sense to your project; within
this documentation, the value `"EX"` is used, to signal it is an example.)*

## File Contents

1. [Section: Applying Annotations to Shapes and Modules](#section-applying-annotations-to-shapes-and-modules)
    - [`label()`](#functionmodule-label) – Return or apply a label annotation to a hierarchy of children modules
    - [`desc()`](#functionmodule-desc) – Return or apply a description annotation to a hierarchy of children modules
    - [`spec()`](#functionmodule-spec) – Return or apply a specification annotation to a hierarchy of children modules
    - [`obj()`](#functionmodule-obj) – Apply an Object annotation to a hierarchy of children modules

2. [Section: Annotating Part Numbers, and Parting Out Modules](#section-annotating-part-numbers-and-parting-out-modules)
    - [`partno()`](#functionmodule-partno) – Return or apply a part-number annotation to a hierarchy of children modules
    - [`partno_attach()`](#module-partno_attach) – attachable-aware partno() module
    - [`expand_parts()`](#functionmodule-expand_parts) – Determines or gates the expansion of parts
    - [`collapse_parts()`](#functionmodule-collapse_parts) – Determines or un-gates the expansion of parts
    - [`isolate_part()`](#functionmodule-isolate_part) – Determines or starts the isolation of a single part
    - [`isolated_part()`](#function-isolated_part) – Returns the current part number to isolate

3. [Section: Displaying Annotations onto Shapes and Models](#section-displaying-annotations-onto-shapes-and-models)
    - [`annotate()`](#module-annotate) – Annotate a shape or model within scene


## Section: Applying Annotations to Shapes and Modules

Labeling and describing shapes and models with Annotations happens in two steps. The first step applies the annotation,
be it a simple label ("tab-A"), a descriptive block of text ("fits into slot B"), a part-number ("A-001-X"), or
whatever; the second step produces the in-scene textual elements applied to the shape, the actual act of annotation.

The modules in this section do the first step: they apply the notes and annotation to child shapes and models, to be
rendered into an annotation in the next step.

### Function/Module: label()

**Synopsis:** Return or apply a label annotation to a hierarchy of children modules

**Usage:** as a function:

- str = label();

**Usage:** as a module:

- label(name) [CHILDREN];

**Description:** 

Applies `name` as a label. A label is a simple, discrete name useful in directions or
explanations, such as "tab A" or "slot B". When annotated, labels have the largest and
most prominent display.

Label assignment is hierarchical, in that all children beneath the `label()` call will
have the same label. Label assignment is singular, in that there is only ever
one label assigned to a 3D element when annotated.

When invoked as a function, `label()` returns the current hierarchical label `str`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | A string to set as the label for all child elements.


Invoking `label()` as a module with no `name` argument clears the presence of a label annotation
for subsequent children. Invoking `label()` as a function with a `name` argument makes no changes.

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

### Function/Module: desc()

**Synopsis:** Return or apply a description annotation to a hierarchy of children modules

**Usage:** as a function:

- str = desc();

**Usage:** as a module:

- desc(desc) [CHILDREN];

**Description:** 

Applies `desc` as a description. A description is additional context, a few short words.

Descriptions are hierarchical, in that all children beneath the `desc()` call will
have the same description. Description assignment is singular, in that there is only ever
one description assigned to a model when annotated.

This is a convienence module for setting the description without calling `annotate()`,
and should be used sparingly.
Ideally, descriptions are specified at annotation time, to provide additional
context to the model part, alongside the label, part-number, specification, and object
details. Using `desc()` allows context to be created within models without forcing
an `annotate()` call in the model.

When invoked as a function, `desc()` returns the current hierarchical description `str`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`desc`               | A string to set as the desc for all child elements.


Invoking `desc()` as a module with no `desc` argument clears the presence of a label annotation
for subsequent children. Invoking `desc()` as a function with a `desc` argument makes no changes.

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

### Function/Module: spec()

**Synopsis:** Return or apply a specification annotation to a hierarchy of children modules

**Usage:** as a function:

- list = spec();

**Usage:** as a module:

- spec(list) [CHILDREN];

**Description:** 

Applies given `list` as a series of `[key, value]` pair specifications to all children hirearchially beneath the `spec()` call.
When annotated, the specification will have its pairs displayed in a *key=value* layout.

When invoked as a function, `spec()` returns the current specification `list`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`list`               | A list of specifications. Specifications are *assumed* to be lists, of the `[key, value]` format.


Invoking `spec()` as a module with no `list` argument clears the presensce of the specification annotation for all
subsequent children. Invoking `spec()` as a function with a `list` argument makes no changes.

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

### Function/Module: obj()

**Synopsis:** Apply an Object annotation to a hierarchy of children modules

**Usage:** as a function:

- object = obj();

**Usage:** as a module:

- obj(object) [CHILDREN];

**Description:** 

Applies given `object` as a model specification to all children hirearchically beneath the `obj()` call.
When annotated, the object will have its attributes and values displayed in a *key=value* layout.

When invoked as a function, `obj()` returns the current hierarchical object `object`.

A openscad_object Object of any type can be used. You'll want to review
[the documentation on Objects](https://github.com/jon-gilbert/openscad_objects/wiki) for
more information on how these work.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`object`             | An object of any type.


Object modules *should* call `obj()` with their own object entries immediately before calling `attachable()`,
to prevent accidental hierarchical transfer of objects when it's not desired.

Invoking `obj()` as a module with no `object` argument clears the presence of the object annotation
for subsequent children. Invoking `obj()` as a function with an `object` argument makes no changes.

**Todo:** 

- Double-check that `spec()` and `obj()` no longer conflict with each other
- `obj()` example documentation is lacking

---

## Section: Annotating Part Numbers, and Parting Out Modules

A part-number is an identifier for discrete sub-sections of a model. Part-numbers are
hirearchical and cumulatively collected, implying a chain of parentage. Specifying part
numbers for models works roughly the same as labels and descriptions, in that a module
sets a value for the hierarchy underneath it. What differes is that part numbers stack
hierarchically, and allow parts of models to be arranged apart from each other to ease
inspection of complex pieces.

**Figure 1:** A relatively simple-complex model with individually-parted models within it: a plate with a hole, in which a screw with a nut is inserted. In the scene, neither the screw's nut, nor the plate's hole, can be easily examined.

<img align="left" alt="Annotating Part Numbers, and Parting Out Modules Figure 1" src="images/annotate/section-annotating-part-numbers-and-parting-out-modules_fig1.png" width="320" height="240">

<br clear="all" />


A fully-collected part-number has a mechanical number, an optional label, and one or more part numbers,
all separated with hyphens. It's akin to the following format:
```
partno = mech-number, [ sep, label ], sep, part-number, { sep, part-number } ;
sep = "-" ;
chars = a .. z, A .. Z, 0 .. 9, _ ;
mech-number = { chars } ;
label = { chars } ;
part-number = { chars } ;
```
Examples: `EX-1`, `EX-B-1`, `EX-B-1-02-2a`

Part-numbers are predicated on the existance of `MECH_NUMBER`, that uniquely identifies the entire
mechanism being modeled (eg, `002`). *(OpenSCAD doesn't offer the facility to query the filename
being operated on for reasons beyond knowing, and this variable must be set somehow.) Ideally
the `MECH_NUMBER` value is set in your model just after where `openscad_annotations/annotate.scad` is included.)*

When annotated, a model or shape with a part-number assigned will have the part-number in-scene as a flyout to the respective
model.

**Figure 2:** The model above, but with its part numbers annotated:

<img align="left" alt="Annotating Part Numbers, and Parting Out Modules Figure 2" src="images/annotate/section-annotating-part-numbers-and-parting-out-modules_fig2.png" width="320" height="240">

<br clear="all" />



**Parting out:** Both `partno()` and `partno_attach()` below provide
a deliniation of parts within the model. Parts within the model that are delineated
can be automatically expanded, parted-out, for examination or construction. This is especially
useful for visualizing the internal aspects of models with that have moving parts not easily seen.
The distances between parts is adjusted by the current value of `$t`, and animating the scene
within OpenSCAD will produce parts that coalesce into place over time.

Part expansion applies to the entire scene, by setting `EXPAND_PARTS` within the .scad file to `true`;
or within a partial subset of the scene by using `expand_parts()`.

**Figure 3:** The above example model, but with part expansion enabled:

<img align="left" alt="Annotating Part Numbers, and Parting Out Modules Figure 3" src="images/annotate/section-annotating-part-numbers-and-parting-out-modules_fig3.png" width="320" height="240">

<br clear="all" />



**Highlighting Parts:** Individual parts can be isolated and selectively displayed by setting
the `ISOLATED_PART` global variable, or by calling the `isolated_part()` module somewhere in the
hirearchy. This will exclude all but the specified part number when producing models.

If you're unsure what parts are available for isolating, or if you're running openscad
non-interactively, you can set `LIST_PARTS` to `true`: it will emit all the parts found
as it produces the scene to STDOUT (or to the console, if run within the GUI).

**Figure 4:** The above example model again, but this time with only part `EX-2` (the screw) shown:

<img align="left" alt="Annotating Part Numbers, and Parting Out Modules Figure 4" src="images/annotate/section-annotating-part-numbers-and-parting-out-modules_fig4.png" width="320" height="240">

<br clear="all" />

### Function/Module: partno()

**Synopsis:** Return or apply a part-number annotation to a hierarchy of children modules

**See Also:** [partno\_attach()](#module-partno_attach), [expand\_parts()](#functionmodule-expand_parts), [collapse\_parts()](#functionmodule-collapse_parts), [isolate\_part()](#functionmodule-isolate_part), [isolated\_part()](#function-isolated_part)

**Usage:** as a function:

- partno_str = partno();
- partno_lst = partno(as_string=false);

**Usage:** as a module:

- partno(partno) [CHILDREN];

**Description:** 

When invoked as a function, `partno()` returns the current active part-number string `partno_str`
from the child hierarchy. When the option `as_string` is set to `false`, the value returned is
a list of all the part number elements `partno_lst`.

When invoked as a module, `partno()` sets or extends the model's part-numbers by appending
`partno` to the existing part-numbers to all children hirearchically beneath the `partno()` call.
Calling `partno()` multiple times in a child hirearchy will add each call's `partno` to the part-number
element list.

When `EXPAND_PARTS` is set to `true`, calls to `partno()` will translate its children to a
new position in the scene. The position is derived *from* the part-number, and should reasonably
relocate deliniated parts via `move()` so that inspection or construction is eased. The `distance`
argument controls how far each step away from a part's origin to move the part; the number of steps
is derived in part by how many part number sequences there are (so, part `1-1` would probably be closer to
the part's origin than `1-1-1-1-1` would be).

When `LIST_PARTS` is set to `true`, `partno()` will emit part numbers to the console, or to STDOUT, as
it is called throughout the hirearchy.

**Arguments:** when invoked as a function:

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`as_string`          | A boolean flag that, when set, instructs `partno()` to return the part number as a string. Default: `true`

**Arguments:** when invoked as a module:

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`partno`             | A string to append to the current part numbers.
`start_new`          | A boolean which, if set to `true`, clears previous part numbers from the hirearchy before applying `partno`. Default: `false`
`distance`           | When parting out, use `distance` to specify how far each step away from their origin to place elements. Default: `20`


It is an error to invoke `partno()` as a function with any of the module-specific arguments; and, it is an
error to invoke `partno()` as a module with any of the function-specific arguments.

There is no way for `partno()` to be aware of duplicate part numbers; and, there is every possibility that
modules' echos will be called multiple times; therefore when using `LIST_PARTS`-triggered part listings, you
will probably want to de-duplicate part numbers before programmatically iterating through them.

**Example 1:** setting a chain of part-numbers, and then echoing it to the console:

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
     partno(1)
      partno(2)
       partno("4a")
        partno(5)
         echo(partno());
    // yields: ECHO: "EX-1-1-2-4a-5"

<br clear="all" /><br/>

**Example 2:** setting a chain of part-numbers, resetting it in the middle, and then echoing it to the console as a list, not a string:

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
     partno(1)
      partno(2)
       partno("4a", start_new=true)
        partno(5)
         echo(partno(as_string=false));
    // yields: ECHO: ["EX", "4a", 5]

<br clear="all" /><br/>

**Example 3:** a simple `partno()` module example: the cube is part number `1`, and is annotated to show the same:

<img align="left" alt="partno() Example 3" src="images/annotate/partno_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      cuboid(30)
        annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 4:** hirearchical part-number use: children inherit the part-number of their ancestors; this single child tree yields parts `EX-30`, `EX-30-16`, and `EX-30-16-5`

<img align="left" alt="partno() Example 4" src="images/annotate/partno_4.png" width="320" height="240">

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

**Example 5:** setting, then clearing, a part-number, to start a new part-number inheritance; the cube at part-number `5` has its inheritance reset, yielding parts `EX-30`, `EX-30-16`, and `EX-5`, even though they are all within the same child tree

<img align="left" alt="partno() Example 5" src="images/annotate/partno_5.png" width="320" height="240">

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

**Example 6:** part-number values can be strings:

<img align="left" alt="partno() Example 6" src="images/annotate/partno_6.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno("r2")
      cuboid(30)
        annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 7:** if present, part-numbers incorporate labels when annotated:

<img align="left" alt="partno() Example 7" src="images/annotate/partno_7.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    label("A")
      partno(1)
        cuboid(30)
          annotate(show=["partno"]);

<br clear="all" /><br/>

**Example 8:** if you're working with a BOSL2 distributor that sets `$idx` as a side-effect, naturally you can leverage that within `partno()`:

<img align="left" alt="partno() Example 8" src="images/annotate/partno_8.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      zrot_copies(n=5, r=20, subrot=false)
        partno($idx)
          sphere(r=3)
            annotate(show=["partno"], anchor=TOP, leader_len=3);

<br clear="all" /><br/>

**Example 9:** un-parted sphere-within-sphere: a sphere (`EX-1-2`) exists within another, hollow sphere (`EX-1`), but isn't visible by design:

<img align="left" alt="partno() Example 9" src="images/annotate/partno_9.png" width="320" height="240">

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

**Example 10:** parted-out sphere-within-sphere: same example as above, a sphere-within-a-sphere, but expanded: `EX-1-2` and `EX-1` are relocated via `partno()`, and both parts of the model are shown:

<img align="left" alt="partno() Example 10" src="images/annotate/partno_10.png" width="320" height="240">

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

**See Also:** [partno()](#functionmodule-partno), [expand\_parts()](#functionmodule-expand_parts), [collapse\_parts()](#functionmodule-collapse_parts), [isolate\_part()](#functionmodule-isolate_part), [isolated\_part()](#function-isolated_part)

**Usage:** 

- [ATTACHABLE] partno_attach([attach args...], <partno=undef>, <start_new=false>, <distance=20>) [CHILDREN];

**Description:** 

`partno_attach()` combines the functionality of BOSL2's `attach()` and openscad_annotation's `partno()`.
Individual models are attached to each other as normal, and in the same attach call can be assigned
part numbers. When modeling two functionally distinct shapes (say, two gears) together, `partno_attach()`
gives you the attachability of the pieces, while later making it easy to separate for examination,
annotation, slicing, whatever.

The `partno_attach()` module differs from `attach()` in the following specific four ways:

1. part-number assignent: when the `partno` argument is set to something, that value (a number or string) will be
appended to the sequence of part numbering in the current hierarchy, as `partno()` does.
When parent anchors are specified as multiple vectors, using the literal `"idx"` as a `partno` will tell `partno_attach()` to use the internally
generated `$idx` as the partno (but see the caveats below).

2. part expansion: if the `EXPAND_PARTS` global is set to `true`, `partno_attach()` will place
models `distance` length away from their parents' attachment points. Unlike `partno()` which
flings parts in a determinstic but unstructured direction, this relocation is determined by
the attachment points. The distances are
`$t`-time modified to space models away from their parents; if animated, the parts will
move towards their attachments.
Because attachments are specific vectors between the parent and child, `partno_attach()` can describe
that connection with a dashed line between the parted models; unlike `partno()`, a visual relationship
of how the child connects to the parent is made obvious.

3. part listing: if the `LIST_PARTS` global is set to `true`, `partno_attach()` will
emit part numbers to the console as it finds them. If run from the command-line non-interactively,
the part numbers will be emitted to STDOUT. Part numbers are emitted whether or not the
child is modeled in-scene.

4. singular part isolating: if `ISOLATED_PART` is set to a partno-string value, `partno_attach()`
works with `attachable()` to _only_ that part will be modeled in-scene. This is
contingent on a re-implemention of the `_is_shown()` function, which is queried within `attachable()`.
The result is similar to how `show_only()` works, but without conflicting with BOSL2's tags functions.

The changes were kept to an absolute minimum; BOSL2's `attach()` functionality is otherwise as-is, as of
2025-02-13. You'll need to review the
[documentation for `attach()`](https://github.com/BelfrySCAD/BOSL2/wiki/attachments.scad#module-attach)
as well as [the Attachments tutorial](https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments)
for a full understanding of how attachments work;
explaining this is outside the scope of the `partno_attach()` documentation here. You'll also need to review
the documentation for `partno()` above for a full understanding of how part numbers are assigned and displayed.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`parent`             | The parent anchor point to attach to or a list of parent anchor points.
`child`              | Optional child anchor point.  If given, orients the child to connect this anchor point to the parent anchor.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`align`              | If `child` is given you can specify alignment or list of alistnments to shift the child to an edge or corner of the parent.
`inset`              | Shift aligned children away from their alignment edge/corner by this amount.  Default: 0
`overlap`            | Amount to sink child into the parent.  Equivalent to `down(X)` after the attach.  This defaults to the value in `$overlap`, which is `0` by default.
`inside`             | If `child` is given you can set `inside=true` to attach the child to the inside of the parent for diff() operations.  Default: false
`shiftout`           | Shift an inside object outward so that it overlaps all the aligned faces.  Default: 0
`spin`               | Amount to rotate the parent around the axis of the parent anchor.  Can set to "align" to align the child's BACK with the parent aligned edge.  (Only permitted in 3D.)
`partno`             | A string to append to the current part numbers. No default.
`start_new`          | A boolean which, if set to `true`, clears previous part numbers from the hirearchy before applying `partno`. Default: `false`
`distance`           | When parting out, use `distance` to specify how far away to place attached elements. Default: `60`

**Side Effects:** 

- `$anchor` set to the parent anchor value used for the child.
- `$align` set to the align value used for the child.
- `$idx` set to a unique index for each child, increasing by alignment first.
- `$attach_anchor` for each anchor given, this is set to the `[ANCHOR, POSITION, ORIENT, SPIN]` information for that anchor.
- if `inside` is true and no `partno` was set then set default tag to "remove"
- `$attach_to` is set to the value of the `child` argument, if given.  Otherwise, `undef`
- `$edge_angle` is set to the angle of the edge if the anchor is on an edge and the parent is a prismoid or vnf with "hull" anchoring
- `$edge_length` is set to the length of the edge if the anchor is on an edge and the parent is a prismoid or vnf with "hull" anchoring
- `$_anno_partno` is set to the combined value of previously set `$_anno_partno` plus the new `partno`.


Note that because `partno_attach()` can process and apply multiple parental anchors, it can behave like a
BOSL2 distributor, attaching multiple identical children to various anchors on the parent. Each of
those distributed model copies is assigned an index via a `$idx` scoped variable. `partno_attach()`
recognizes a `partno` of `"idx"` as the signal to use `$idx` as the new part-number value. Naturally, this
precludes the future ability to use the literal string `"idx"` as a part number element (which is
a trade-off that I'm OK with).

Note also there is no way for `partno_attach()` to be aware of duplicate part numbers; and, there is every possibility that
modules' echos will be called multiple times; therefore when using `LIST_PARTS`-triggered part listings, you
will probably want to de-duplicate part numbers before programmatically iterating through them.

**Example 1:** `partno()`'s Example 4, above, but with using `partno_attach()`: a hirearchical part-number use, showing inheritance of the part-numbers within a tree:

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

**Example 2:** `partno()`'s Example 8, above, but with `partno_attach()`: using `$idx` as a value doesn't work with `partno_attach()` (because at the time of invocation, `$idx` isn't set correctly), but you *can* use the literal string `"idx"` as a value, and `partno_attach()` will do the right thing. This works in a distributor, and also when specifying multiple attachable anchor points in a single attach call:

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
            partno_attach(CENTER, undef, partno=1)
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
            partno_attach(CENTER, undef, partno=1)
                cyl(d=4, h=10)
                    annotate(show=["label", "partno"]);
        }

<br clear="all" /><br/>

**Example 5:** A sphere attached to the top of a cube, but with `ISOLATED_PART` set to limit only the sphere:

<img align="left" alt="partno\_attach() Example 5" src="images/annotate/partno_attach_5.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    ISOLATED_PART = "EX-1-1";
    partno(1)
       cuboid(5)
          partno_attach(TOP, BOTTOM, partno=1)
             sphere(3);

<br clear="all" /><br/>

---

### Function/Module: expand\_parts()

**Synopsis:** Determines or gates the expansion of parts

**See Also:** [partno()](#functionmodule-partno), [partno\_attach()](#module-partno_attach), [collapse\_parts()](#functionmodule-collapse_parts)

**Usage:** as a function:

- bool = expand_parts();

**Usage:** as a module:

- expand_parts() [CHILDREN];

**Description:** 

When called as a function, `expand_parts()` returns a
boolean `bool`. A `true` value indicating that models capale of
being parted out should do so; `false` otherwise.

When called as a module, `expand_parts()` instructs
children to expand their parts if possible.

---

### Function/Module: collapse\_parts()

**Synopsis:** Determines or un-gates the expansion of parts

**See Also:** [partno()](#functionmodule-partno), [partno\_attach()](#module-partno_attach), [expand\_parts()](#functionmodule-expand_parts)

**Usage:** as a function:

- bool = collapse_parts();

**Usage:** as a module:

- collapse_parts() [CHILDREN];

**Description:** 

When called as a function, `collapse_parts()` returns a
boolean `bool`. A `true` value indicating that models capale of
being parted out should no longer do so; `false` otherwise.

When called as a module, `collapse_parts()` instructs
children to expand their parts if possible.

---

### Function/Module: isolate\_part()

**Synopsis:** Determines or starts the isolation of a single part

**See Also:** [isolated\_part()](#function-isolated_part), [partno\_attach()](#module-partno_attach)

**Usage:** as a function:

- bool = isolate_part();
- bool = isolate_part(<partno=partno()>, <isolated_part=isolated_part()>);

**Usage:** as a module:

- isolate_part() [CHILDREN];
- isolate_part(<partno=undef>) [CHILDREN];

**Description:** 

When called as a function when a part is to be isolated in the
current hierarchy, returns a boolean `bool` as whether the
part number is to be isolated and displayed, indicated with a `true` value; or to be ignored and not
shown in-scene, indicated with a `false` value.
If optionally called with a part number string `partno`,
that part number will be used for consideration instead of the
currently active part-number gleaned from the child hirearchy.
The option `isolated_part` will take precedence
over either globally set via `ISOLATED_PART` or previous
calls of `isolate_part()`.

When called as a module, `isolate_part()` instructs the
hirearchy to restrict producing models in-scene that do not
match the value of `ISOLATED_PART`. If optionally called with a
part number string `partno`, that part number will be used for consideration
over any set in the hirearchy.

In both function and module modes, `isolate_part()` will examine
an optional `partno` argument, the locally scoped `$_ISOLATED_PART`,
and finally the global `ISOLATED_PART`, in that order, to make its
decisions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`partno`             | An optional part-number; if specified, will take precedence over the locally scoped and global values. Default: `undef`
`isolated_part`      | When used as a function, will use this as the comparison over a globally set value.


Generally speaking, *you need not call `isolate_part()` manually.* The isolation activity that
that `isolate_part()` provides as a module happens automatically within `attachable()`, and bases
its decisions on the globally set `ISOLATED_PART`. Invoking `isolate_part()` at the top of a
child hierarchy duplicates that effort; and, inserting an `isolate_part()` module call in the
middle of a hierarchy won't ensure that models above it, or in another hirearchy, won't also
be displayed (thus negating the notion of "isolation"). Use of `isolate_part()` as a module
should be done sparingly, perhaps only while in testing.

**Example 1:** simple function use:

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    ISOLATED_PART = "EX-1";
    echo(isolate_part());
    // yields: false
    partno(1)
      cuboid(10)
        echo(isolate_part());
    // yields: true

<br clear="all" /><br/>

**Example 2:** simple module use: tell a child hirearchy to isolate part `EX-1-2-3`, without the use of a globally defined variable:

<img align="left" alt="isolate\_part() Example 2" src="images/annotate/isolate_part_2.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    isolate_part("EX-1-2-3")
      partno(1)
        recolor("red") cuboid(30)
          partno_attach(TOP, BOTTOM, partno=2)
            recolor("blue") cuboid(20)
              partno_attach(TOP, BOTTOM, partno=3)
                recolor("yellow") cuboid(10)
                  partno_attach(TOP, BOTTOM, partno=4)
                    recolor("green") cuboid(5);

<br clear="all" /><br/>

**Example 3:** same example as above, but the `isolate_part()` call is inserted in the middle of the hirearchy. It still shows `EX-1-2-3`, but also all the parts that came before it:

<img align="left" alt="isolate\_part() Example 3" src="images/annotate/isolate_part_3.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    partno(1)
      recolor("red") cuboid(30)
        partno_attach(TOP, BOTTOM, partno=2)
          recolor("blue") cuboid(20)
            isolate_part("EX-1-2-3")
              partno_attach(TOP, BOTTOM, partno=3)
                recolor("yellow") cuboid(10)
                  partno_attach(TOP, BOTTOM, partno=4)
                    recolor("green") cuboid(5);

<br clear="all" /><br/>

**Example 4:** same example as above, but using the globally-set `ISOLATED_PART` variable instead. This allows you to model as normal, and selectively isolate a complex scene without inserting `isolate_part()` calls throughout your source:

<img align="left" alt="isolate\_part() Example 4" src="images/annotate/isolate_part_4.png" width="320" height="240">

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    ISOLATED_PART = "EX-1-2-3";
    partno(1)
      recolor("red") cuboid(30)
        partno_attach(TOP, BOTTOM, partno=2)
          recolor("blue") cuboid(20)
            partno_attach(TOP, BOTTOM, partno=3)
              recolor("yellow") cuboid(10)
                partno_attach(TOP, BOTTOM, partno=4)
                  recolor("green") cuboid(5);

<br clear="all" /><br/>

---

### Function: isolated\_part()

**Synopsis:** Returns the current part number to isolate

**Usage:** 

- part_str = isolated_part();
- part_str = isolated_part(<partno=undef>);

**Description:** 

When a part is to be isolated in the
current hierarchy, returns the part number `partno` as a string of the
part to be isolated. If optionally called with a part number string `partno`,
that part number will be used for consideration. If no part is meant to be isolated,
`isolated_part()` should return `undef`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`partno`             | An optional part-number; if specified, will take precedence over the locally scoped and global values. Default: `undef`

**Example 1:** 

    include <openscad_annotations/annotate.scad>
    MECH_NUMBER = "EX";
    echo(isolated_part());
    // yields: "ECHO: undef"
    partno(1)
      cuboid(10)
        echo(isolated_part());
    // yields: "EX-1"

<br clear="all" /><br/>

---

## Section: Displaying Annotations onto Shapes and Models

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
- [ATTACHABLE] annotate(<description>, <show=["label", "desc"]>, <anchor=RIGHT>, <label=undef>, <partno=undef>, <spec=undef>, <obj=undef>, <leader_len=30>, <color=undef>, <alpha=undef>);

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
`description`        | An optional description that only applies to this annotation text block. No default.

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
- obj() documentation is lacking, only because I don't feel like providing a simulated Object handler. Literally any openscad_object Object will work with `annotate()`, and 507common has the best examples; when that repo is made public, I'll crib some from there to here.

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

