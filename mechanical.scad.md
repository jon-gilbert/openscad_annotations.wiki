# LibFile: mechanical.scad

Methods for managing and annotating mechanical assignments onto 3D shapes and objects.
Elements that are "mechanically aware" may be decorated with movement annotations
that describe how they are meant to move; further more, aware elements may be
attached to other elements with an movement-aware `mech_attach()`.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/mechanical.scad>

## File Contents

1. [Section: Mechanical Annotation Modules](#section-mechanical-annotation-modules)
    - [`mech()`](#functionmodule-mech) – assign mechanical metadata to models
    - [`mechanical()`](#module-mechanical) – produce mechanical annotation for a model


## Section: Mechanical Annotation Modules


### Function/Module: mech()

**Synopsis:** assign mechanical metadata to models

**Usage:** as a function

- mech_object = mech(type);
- mech_object = mech(type, <...>);

**Usage:** as a module

- mech(type) [CHILDREN];
- mech(type, <...>) [CHILDREN];

**Description:** 

As a function, `mech()` returns a Mech mechanical object `mech_object` that describes movement for a specified 3D shape. Arguments passed
to `mech()` are bounds-checked for sanity and suitable defaults are applied before calling `Mech()` to obtain
`mech_object`. The returned object `mech_object` is suitable for use as a `$_mech` scoped variable, usable within the module version
of `mech()`, as an argument to `mech_attach()`, or as a comparator with `mech_compare()`.

As a module, `mech()` applies a set of attributes as a mechanical description to children. Mechanical descriptions in this context
assign out movement for one or more shapes, that can be later queried or annotated. Given a movement
type `type` as a string, and any number of supported Mech attributes, `mech()` constructs a Mech
object and passes it to the children beneath the `mech()` call.

Arguments for function vs module use are identical.
A mechanical type `type` must be provided, and that value must be one of the values listed in `MECH_TYPES`.
All remaining arguments to `mech()` strive to have sensible defaults based on `type`.
In some cases, the meaning of the argument changes based on the `type` of mechanical movement specified: for example,
the `limit` argument when `type` is `rotational` or `oscillatory` is degrees of rotation, but when `type` is
a `lateral` or `reciprocal`, `limit` is a measurement of linear distance traveled.

A particularly noteworthy example of dual-use arguments is `direction`: both the meaning, and the allowable defaults, change
based on the mechanical type `type`. When `type` is `rotational` or `oscillatory`, `direction` may be a list containing
`cw`, or `ccw`, or both (eg, `["cw"]`, `["ccw"]`, or `["cw", "ccw"]`); when `type` is `lateral` or `reciprocal`,
`direction` may be a list containing one or two vectors (eg, `[UP]`, `[RIGHT+FWD, LEFT+BACK]`).
Setting defaults with `direction` changes based on `type` as well. When `type` is `lateral` or `rotational`,
`direction` defaults to a single directional listing: `[UP]` for `lateral`, `["cw"]` for `rotational`.
When `type` is `reciprocal` or `oscillatory`, `direction` will default to forward-back pairings:
`[UP, DOWN]` for `reciprocal`, versus `["cw", "ccw"]` for `oscillatory`. `direction` will attempt to pair
single values given: for `oscillatory` it'll match the opposite movement of `["ccw"]` to become `["ccw", "cw"]`;
for `reciprocal`, it'll determine the opposite vector to whatever given, so a `direction` of just `UP` will become
a list of `[UP, DOWN]`.

Mechanical assignment via module is hierarchical, in that all children beneath the `mech()` module call will
have the same assignment. Mech assignment is singular, in that there is only ever one
mech description assigned to a 3D element.

Argument defaults are informed from the Mech defaults listed above.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | One of `rotational`, `oscillatory`, `lateral`, or `reciprocal`. No default

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`direction`          | For `rotational` and `oscillatory` types, can be one of `cw`, `ccw`. For `lateral` and `reciprocal` types, can be one of `up`, `down`, or `both`. Default: `up` for a type of `lateral`; `both` for a type of `reciprocal`, `oscillatory`, and `rotational`.
`limit`              | For `rotational` and `oscillatory` types, a measure of degrees, from `0` through `360`. For `lateral` and `reciprocal` types, a measure of a travelable length. Default: `360` for a type of `rotational` or `oscillatory`; `undef` otherwise.
`geom`               | Specifies a geometry, with a BOSL2-derived Geom() object. Default: `undef`, meaning it will pull its value from the underlying shape. *(See bosl2_geometry.scad within 507common for details on this object type.)*
`axis`               | Specifies a central axis around which the movement will rotate. Default: `UP`
`pivot_radius`       | For movements that pivot or rotate, sets the radius of the pivot. Default: `undef` (indicating the underlying model's dimensions will be used)
`visual_offset`      | When annotating in a visual scene, use this value to offset the annotation from the underlying model. Default: `2`
`visual_color`       | When annotating in a visual scene, use this color to identify movement annotation. Default: `blue`
`visual_alpha`       | When annotating in a visual scene, use this value to set the transparency of the annotations. Default: `0.2`
`visual_placements`  | When annotating in a visual scene, position annotations at this list of attachment points. Default: `[RIGHT]` *(as in, a list with a single element of `RIGHT` within it)*
`visual_thickness`   | When annotating in a visual scene, set the annotations to this thickness. Default: `2`
`visual_spin`        | When annotating in a visual scene, rotate the annotation around `pivot_radius` by this number of degrees. Default: `undef` (for no rotatation)
`visual_limit`       | When annotating in a visual scene, apply this limit value without changing the `limit` attribute. Default: `undef`
`visual_dashed`      | When annotating in a visual scene, if set to `true`, the annotation will be shown as a dashed line. Default: `false`
`clear`              | If set to `true`, will clear the current Mech assignment in the hirearchy, and ignore all other arguments in the call to `mech()`. Default: `false`


It is an error to specify a mechanical movement type that is not listed within `MECH_TYPES`.
It is an error to specify a direction that is not a vector when working with a `lateral` or `reciprocal` movement type.
It is an error to specify a direction that is neither `cw` nor `ccw` for a `rotational` or `oscillatory` movement type.

**Todo:** 

- consider implementing progressively adaptable mech() calls (eg, `mech(limit=1) mech("rot") shape(r=10) mech("osc") shape2(r=20)`)

**Example 1:** assigns a basic reciprocal movement to a rod:

    include <openscad_annotations/mechanical.scad>
    mech("reciprocal", direction=[LEFT, RIGHT])
       cuboid([40, 5, 5])

<br clear="all" /><br/>

**Example 2:** assigns a basic rotational movement to a cylinder, like a wheel:

    include <openscad_annotations/mechanical.scad>
    mech("rotational")
       cyl(d=20, h=2, orient=FWD);

<br clear="all" /><br/>

**Example 3:** similar assignment as above, but in this context the wheel is only meant to rotate clockwise:

    include <openscad_annotations/mechanical.scad>
    mech("rotational", direction="cw")
       cyl(d=20, h=2, orient=FWD);

<br clear="all" /><br/>

**Example 4:** both cylinders in the hirearchy have the same rotational assignment:

    include <openscad_annotations/mechanical.scad>
    mech("rotational", direction="cw")
       cyl(d=20, h=2, orient=FWD)
         attach(BOTTOM, TOP)
           cyl(d=3, h=10);

<br clear="all" /><br/>

**Example 5:** the top cylinder has a clockwise rotation, the bottom cylinder has no mechanical assignment:

    include <openscad_annotations/mechanical.scad>
    mech("rotational", direction="cw")
       cyl(d=20, h=2, orient=FWD)
         attach(BOTTOM, TOP)
           mech(clear=true)
             cyl(d=3, h=10);

<br clear="all" /><br/>

**Example 6:** the top cuboid has a lateral assignment pointing down, and the bottom has a lateral assignment pointing up (the default); the sphere in the middle has no assignment:

    include <openscad_annotations/mechanical.scad>
    mech("lateral", direction=DOWN)
       cuboid([10, 10, 20])
          attach(BOTTOM, TOP)
             mech(clear=true)
                sphere(10)
                   attach(BOTTOM, TOP)
                      mech("lateral")
                         cuboid([10, 10, 20]);

<br clear="all" /><br/>

---

### Module: mechanical()

**Synopsis:** produce mechanical annotation for a model

**Usage:** 

- [ATTACHABLE] mechanical();
- [ATTACHABLE] mechanical(mech_obj);

**Description:** 

When called as a child to an attachable element, `mechanical()` creates movement annotation arrows
using a scope variable to describe the motion or movement of the element being annotated.

Mechanical annotations such as directional arrows from `mechanical()` are shown while previewing models (as when a scene is shown using
the Preview function, or by using `<F5>`). Annotations are not generated during a proper
render (as when using `<F6>`): if annotations are needed within the scene in a render,
set `RENDER_ANNOTATIONS` to `true` somewhere within your .scad file.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`m`                  | An instatiated Mech object. No default, which should pull from the attachable parent's $_mech assignment

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`visual_offset`      | If specified, this value will be used in place of the Mech object's `visual_offset` attribute. Default: `undef`
`visual_color`       | If specified, this value will be used in place of the Mech object's `visual_color` attribute. Default: `undef`
`visual_alpha`       | If specified, this value will be used in place of the Mech object's `visual_alpha` attribute. Default: `undef`
`visual_placements`  | If specified, this list of placements will be used in place of the Mech object's `visual_placements` attribute. Default: `undef`
`visual_thickness`   | If specified, this value will be used in place of the Mech object's `visual_thickness` attribute. Default: `undef`
`visual_spin`        | If specified, this value will be used in place of the Mech object's `visual_spin` attribute. Default: `undef`
`visual_limit`       | If specified, this value will be used in place of the Mech object's `visual_limit` attribute. Default: `undef`
`visual_dashed`      | If set to `true`, the mechanical annotation will be a dashed line instead of a solid line. Default: `false`


It is an error to call `mechanical()` without first instantiating a Mech object (as with `mech()`).
It is an error to call `mechanical()` against a Mech object with a type that isn't listed in `MECH_TYPES`.
It is an error to call `mechanical()` as a child of a module that doesn't provide a positional geometry.

**Todo:** 

- I hate visual_spin's use to get oscillatory annotations placed where I want them, and would much rather use visual_placements[0] and automatically rotate the correct number of degrees round the pivot.

**Example 1:** Basic lateral movement annotation: describes a bar that is meant to move upwards:

<img align="left" alt="mechanical() Example 1" src="images/mechanical/mechanical.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", direction=UP)
        cuboid([10, 10, 50])
            mechanical();

<br clear="all" /><br/>

**Example 2:** Same basic lateral movement annotation, but the annotation is dashed:

<img align="left" alt="mechanical() Example 2" src="images/mechanical/mechanical_2.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", direction=UP)
        cuboid([10, 10, 50])
            mechanical(visual_dashed=true);

<br clear="all" /><br/>

**Example 3:** Basic lateral movement annotation: describes a bar that is meant to move down:

<img align="left" alt="mechanical() Example 3" src="images/mechanical/mechanical_3.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", direction=DOWN)
        cuboid([10, 10, 50])
            mechanical();
    

<br clear="all" /><br/>

**Example 4:** Lateral movement for a bar oriented to the left. Reorientation of the object doesn't change the mechanical movement of the object: the motion is still "up", even when the orientaiton of the object is to the left:

<img align="left" alt="mechanical() Example 4" src="images/mechanical/mechanical_4.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", direction=UP)
        cuboid([10, 10, 50], orient=LEFT)
            mechanical();
    

<br clear="all" /><br/>

**Example 5:** Lateral movement for a bar oriented up, but that moves to the right: specifying an axis other than that of the geometry changes the movement. This is the opposite of the previous example: the orientation remains "up", but the movement is to the right. If you were to reorient the object to the right, the motion would appear in this scene to move down:

<img align="left" alt="mechanical() Example 5" src="images/mechanical/mechanical_5.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", axis=RIGHT, direction=UP)
        cuboid([10, 10, 50])
            mechanical();

<br clear="all" /><br/>

**Example 6:** Lateral movement for a bar, but that moves to back and to the left:

<img align="left" alt="mechanical() Example 6" src="images/mechanical/mechanical_6.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("lateral", axis=BACK+RIGHT, direction=UP)
        cuboid([10, 10, 50])
            mechanical();
    

<br clear="all" /><br/>

**Example 7:** Basic reciprocal movement annotation: describes a bar that is meant to move upwards:

<img align="left" alt="mechanical() Example 7" src="images/mechanical/mechanical_7.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("reciprocal", direction=[UP, DOWN])
        cuboid([10, 10, 50])
            mechanical();
    

<br clear="all" /><br/>

**Example 8:** Reciprical movement for a bar oriented to the left. Note that the `direction` argument is not given: reciprocal movements default to `[UP, DOWN]` as a direction.

<img align="left" alt="mechanical() Example 8" src="images/mechanical/mechanical_8.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("reciprocal")
        cuboid([10, 10, 50], orient=LEFT)
            mechanical();
    

<br clear="all" /><br/>

**Example 9:** Reciprical movement for a bar oriented up, but that moves to the right: specifying an axis other than that of the geometry changes the movement:

<img align="left" alt="mechanical() Example 9" src="images/mechanical/mechanical_9.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("reciprocal", axis=RIGHT)
        cuboid([10, 10, 50])
            mechanical();
    

<br clear="all" /><br/>

**Example 10:** Reciprical movement for a bar, but that moves to back and to the left:

<img align="left" alt="mechanical() Example 10" src="images/mechanical/mechanical_10.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("reciprocal", axis=BACK+RIGHT)
        cuboid([10, 10, 50])
            mechanical();
    

<br clear="all" /><br/>

**Example 11:** Basic rotation: describes a rod that may freely spin on its axis:

<img align="left" alt="mechanical() Example 11" src="images/mechanical/mechanical_11.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("rotational")
        cyl(d=10, h=50)
            mechanical();
    

<br clear="all" /><br/>

**Example 12:** Limited rotation: a rod that can only rotate 180 degrees around:

<img align="left" alt="mechanical() Example 12" src="images/mechanical/mechanical_12.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("rotational", limit=180)
        cyl(d=10, h=50)
            mechanical(visual_offset=10);
    

<br clear="all" /><br/>

**Example 13:** Rotation annotated at multiple positions:

<img align="left" alt="mechanical() Example 13" src="images/mechanical/mechanical_13.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("rotational")
        cyl(d=10, h=50)
            mechanical(visual_placements=[TOP, BOTTOM]);
    

<br clear="all" /><br/>

**Example 14:** Limited rotation and direction annotated: this cylinder may only rotation 270 degrees, and only counter-clockwise:

<img align="left" alt="mechanical() Example 14" src="images/mechanical/mechanical_14.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("rotational", limit=270, direction="ccw")
        cyl(d=50, h=8)
            mechanical();
    

<br clear="all" /><br/>

**Example 15:** Placing a rotational annotation within a torus: setting a negative `visual_offset` contracts the annotation arrow to appear within the torus:

<img align="left" alt="mechanical() Example 15" src="images/mechanical/mechanical_15.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("rotational", limit=270)
        torus(od=50, id=40)
            mechanical(visual_offset=-8);

<br clear="all" /><br/>

**Example 16:** Basic oscillatory movement with a limit of 300-degrees of movement. Note that the placement of where the arrows are placed may not be where you want them:

<img align="left" alt="mechanical() Example 16" src="images/mechanical/mechanical_16.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("oscillatory", limit=300)
        cyl(d=40, h=4)
            mechanical();

<br clear="all" /><br/>

**Example 17:** Basic oscillatory movement with a 300-degree limit as above, but using the `visual_spin` argument the annotation can be rotated to present the center of the annotation towards FWD. (This is similar in practice to using `zrot()` or the `spin` argument to `attachable()`.)

<img align="left" alt="mechanical() Example 17" src="images/mechanical/mechanical_17.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech(type="oscillatory", limit=300)
        cyl(d=40, h=4)
            mechanical(visual_spin=120);
    

<br clear="all" /><br/>

**Example 18:** Oscillational movement of a cobbled-together swinging pendulum. The oscillatory movement belongs to the pivoting "axle" at the top, since there's no overall attachable geometry for the whole shape. To do this in a way that makes sense, `pivot_radius` needs to be defined and set to the full length of the pendulum (in this case, the length of the stroke plus half the diameter less the overlap), and to clarify to where the movement is shown, `visual_spin` twists the annotation so that it's presented at the bottom:

<img align="left" alt="mechanical() Example 18" src="images/mechanical/mechanical_18.png" width="320" height="240">

    include <openscad_annotations/mechanical.scad>
    mech("oscillatory", limit=120, pivot_radius=22)
      cyl(d=8, h=5, orient=FWD){
          attach(FWD, TOP, overlap=2)
              cyl(d=3, h=20);
        mechanical(visual_placements=[BOTTOM], visual_spin=210);
      }

<br clear="all" /><br/>

---

