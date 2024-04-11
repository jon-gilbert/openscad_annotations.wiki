# LibFile: bosl2\_geometry.scad

Reinterpretaion & abstraction of BOSL2's `$parent_geom` list into an Object, and
modules and functions to help debug parent geometries.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/bosl2_geometry.scad>

## File Contents

1. [Section: Geometry Debugging Modules](#section-geometry-debugging-modules)
    - [`parent_geom_debug()`](#module-parent_geom_debug) – Display geometry debugging information
    - [`parent_geom_debug_axis()`](#module-parent_geom_debug_axis) – Display geometry axis information
    - [`parent_geom_debug_anchors()`](#module-parent_geom_debug_anchors) – Display named anchor debugging information for a given shape
    - [`parent_geom_debug_bounding_box()`](#module-parent_geom_debug_bounding_box) – Draw a bounding box around a given shape

2. [Section: Geometry Debugging Functions](#section-geometry-debugging-functions)
    - [`parent_geom_bounding_box()`](#function-parent_geom_bounding_box) – Obtain a boundary box surrounding an attachable shape
    - [`position_from_center_to_vector()`](#function-position_from_center_to_vector) – Return the 3D position of a cardinal or named anchor based on a shape's geometry
    - [`path_from_center_to_vector()`](#function-path_from_center_to_vector) – return a path from the center of a shape to a cardinal vector or anchor point


## Section: Geometry Debugging Modules


### Module: parent\_geom\_debug()

**Synopsis:** Display geometry debugging information

**Usage:** 

- [ATTACHABLE] parent_geom_debug();

**Description:** 

Displays various geometry information surrounding an attachable parent.

**Arguments:** `parent_geom_debug()` accepts no arguments.

**Todo:** 

- currently uses `flyout_to_pos()` to the shape's centerpoint, but what if instead it was to the RIGHT+TOP edge of the shape?

**Example 1:** 

<img align="left" alt="parent\_geom\_debug() Example 1" src="images/bosl2_geometry/parent_geom_debug.png" width="320" height="240">

    include <openscad_annotations/bosl2_geometry.scad>
    sphere(20)
        parent_geom_debug();

<br clear="all" /><br/>

---

### Module: parent\_geom\_debug\_axis()

**Synopsis:** Display geometry axis information

**Usage:** 

- parent_geom_debug_axis();
- parent_geom_debug_axis(<geom=undef>, <thickness=0.5>);

**Description:** 

As a child module, display axis information for a shape's
geometry. The axis as pulled from the attachable shape,
or from an optional geometry as passed as a `geom`
argument, is shown as a dashed stroke.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`geom`               | An instantiated Geom object. Default: `undef`, in which case the geometry is pulled from the parent shape
`thickness`          | Used to set the width of the flyout and text. Default: `0.5`

**Example 1:** 

<img align="left" alt="parent\_geom\_debug\_axis() Example 1" src="images/bosl2_geometry/parent_geom_debug_axis.png" width="320" height="240">

    include <openscad_annotations/bosl2_geometry.scad>
    cyl(d1=30, d2=13, h=30, orient=FWD+UP)
        #parent_geom_debug_axis();

<br clear="all" /><br/>

---

### Module: parent\_geom\_debug\_anchors()

**Synopsis:** Display named anchor debugging information for a given shape

**Usage:** 

- parent_geom_debug_anchors();
- parent_geom_debug_anchors(<geom=undef>, <full=false>, <thickness=0.5>);

**Description:** 

As a child module, display anchor information for geometry
named anchors. Named anchors listed within the parent's
attachable geometry, or optionally within the `geom` argument,
are displayed as individual flyouts that point to the
anchor's position. If the argument `full` is set to `true`,
the anchor's position, orientation, and spin values are
displayed beneath the anchor's name.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`geom`               | An instantiated Geom object. Default: `undef`, in which case the geometry is pulled from the parent shape
`full`               | If set to `true`, the full information of a named anchor is displayed. Default: `false`
`thickness`          | Used to set the width of the flyout and text. Default: `0.5`

**Example 1:** 

<img align="left" alt="parent\_geom\_debug\_anchors() Example 1" src="images/bosl2_geometry/parent_geom_debug_anchors.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/bosl2_geometry.scad>
    // this "plate" module sets up four named anchors:
    module plate(anchor=CENTER, spin=0, orient=UP) {
        size = [20, 20, 1];
        anchors = [
            named_anchor("A", [-10, -10, 1], UP, 0),
            named_anchor("B", [-10, 10, 1], UP, 0),
            named_anchor("C", [10, 10, 1], UP, 0),
            named_anchor("D", [10, -10, 1], UP, 0),
            ];
        attachable(anchor, spin, orient, size=size, anchors=anchors) {
            cuboid(size, anchor=CENTER);
            children();
        }
    }
    // now, invoke the plate, and debug its named anchors. For fun, spin the plate a bit:
    plate(spin=20)
        #parent_geom_debug_anchors();

---

### Module: parent\_geom\_debug\_bounding\_box()

**Synopsis:** Draw a bounding box around a given shape

**Usage:** as a module

- [ATTACHABLE] parent_geom_bounding_box( [vnf=vnf | geom=geom | size=size] );
- [ATTACHABLE] parent_geom_bounding_box( [vnf=vnf | geom=geom | size=size], <width=0.5>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Given one of three different sources - a BOSL2 parent geometry `geom`, a
supplied VNF list `vnf`, or direct sizing list `size`, establish the outer bounding
box as a set of cube dimensions. `parent_geom_debug_bounding_box()` will model a VNF wireframe cube,
centered at the parent attachable's location, describing the outer boundary box of the shape.
The wireframe structure's line width is adjustable with the `width` argument.

**Arguments:** as a module

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`vnf`                | a list of VNF coordinates. No default
`geom`               | BOSL2 parent geomety. If unspecified, and `$parent_geom` is set, `$parent_geom` will be used. No default
`size`               | a list of dimensions, form of `[x-len, y-len, z-len]`. No default

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`width`              | the width of lines to draw for the boundary box. Default: `0.5`
`anchor`             | Translate so anchor point is at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchoring. Default: `0`
`orient`             | Vector direction to which the model should point after spin. Default: `UP`

**Example 1:** a basic boundary around a basic sphere:

<img align="left" alt="parent\_geom\_debug\_bounding\_box() Example 1" src="images/bosl2_geometry/parent_geom_debug_bounding_box.png" width="320" height="240">

    include <openscad_annotations/bosl2_geometry.scad>
    sphere(d=20)
       #parent_geom_debug_bounding_box();

<br clear="all" /><br/>

---

## Section: Geometry Debugging Functions


### Function: parent\_geom\_bounding\_box()

**Synopsis:** Obtain a boundary box surrounding an attachable shape

**Usage:** 

- boundary = parent_geom_bounding_box();
- boundary = parent_geom_bounding_box( [vnf=vnf | geom=geom | size=size] );

**Description:** 

Given one of three different sources - a BOSL2 parent geometry `geom`, a
supplied VNF list `vnf`, or direct sizing list `size`, establish the outer bounding
box as a set of cube dimensions.
`parent_geom_bounding_box()` returns those cube dimensions as `boundary`, which
should reasonably approximate the outer boundaries of a shape, in the form `[x, y, z]`

`parent_geom_bounding_box()` will look at the arguments `size`, `vnf`, and `geom` in
that order to determine the dimensions of the shape. `geom` will be filled with
`$parent_geom` if `geom` is unspecified and `$parent_geom` is available.
When the geometry type of `geom` is  `vnf_extents`, `parent_geom_bounding_box()`
will do the right thing and interpret it as a VNF.

**Arguments:** as a function

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`vnf`                | a list of VNF coordinates. No default
`geom`               | BOSL2 parent geomety. If unspecified, and `$parent_geom` is set, `$parent_geom` will be used. No default
`size`               | a list of dimensions, form of `[x-len, y-len, z-len]`. No default

**Example 1:** specifying an established VNF shape to build a bounding box:

    include <openscad_annotations/bosl2_geometry.scad>
    shape = sphere(r=10);
    boundary = parent_geom_bounding_box(vnf=shape);
    // boundary = [20, 20, 20]

<br clear="all" /><br/>

**Example 2:** specifying `size` as a boundary argument:

    include <openscad_annotations/bosl2_geometry.scad>
    boundary = parent_geom_bounding_box(size=[20, 20, 20]);
    // boundary == [20, 20, 20]

<br clear="all" /><br/>

---

### Function: position\_from\_center\_to\_vector()

**Synopsis:** Return the 3D position of a cardinal or named anchor based on a shape's geometry

**Usage:** 

- point = position_from_center_to_vector(vec);
- point = position_from_center_to_vector(vec, <geom=undef>, <cp=CENTER>);

**Description:** 

Given a vector `vec` and optionally a Geom geometry object `geom`,
return the position of the outer edge of the boundary in the
direction of the vector, from the centerpoint.
This currently ONLY works with cardinal vectors and named anchors: arbtrary
vectors are not yet supported.
Optionally, `path_from_center_to_vector()` can take a `cp` argument to use
that as the centerpoint of the shape instead of `CENTER`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`vec`                | A cardinal or named anchor point. No default

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`geom`               | An instantiated Geom object. Default: `undef` (in which case, the geometry will be gleaned from Geom() directly)
`cp`                 | An alternate centerpoint to be used as the path's starting point. Default: `CENTER`

**Todo:** 

- Support arbitrary vectors beyond just `TOP`, `BOTTOM+RIGHT+FWD`, `my-named-anchor`

---

### Function: path\_from\_center\_to\_vector()

**Synopsis:** return a path from the center of a shape to a cardinal vector or anchor point

**Usage:** 

- path = path_from_center_to_vector(vec);
- path = path_from_center_to_vector(vec, <geom=undef>, <cp=CENTER>);

**Description:** 

Given a vector `vec`, and optionally a Geom object describing a shape `geom`,
return the path from the shape's centerpoint to the cardinal or anchorable
position at the specified vector, as `path`.
Optionally, `path_from_center_to_vector()` can take a `cp` argument to use
that as the centerpoint of the shape instead of `CENTER`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`vec`                | A cardinal or named anchor point. No default

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`geom`               | An instantiated Geom object. Default: `undef` (in which case, the geometry will be gleaned from Geom() directly)
`cp`                 | An alternate centerpoint to be used as the path's starting point. Default: `CENTER`

---

