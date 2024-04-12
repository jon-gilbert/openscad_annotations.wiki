# LibFile: dimensioning.scad

Methods for describing dimensioning elements around and against
simple 3D models. The attempt is made to be as frictionless
as possible for BOSL2 primitives, and equally easy to implement
for non-BOSL2 primitives and other custom models.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/dimensioning.scad>

## File Contents

1. [Section: Modules](#section-modules)
    - [`dimension()`](#functionmodule-dimension) – Set or augment a shape's list of applicable dimensions
    - [`measure()`](#module-measure) – Create dimension annotations around an attachable 3D shape, or "measure a shape"


## Section: Modules


### Function/Module: dimension()

**Synopsis:** Set or augment a shape's list of applicable dimensions

**Usage:** as a function

- dimension = dimension(dim);
- dimension = dimension(dim, <context=undef>, <tolerance=undef>, <units=undef> ...);
- dimension = dimension(Dimension);

**Usage:** as a module

- dimension(dim) CHILDREN;
- dimension(dim, <context=undef>, <tolerance=undef>, <units=undef> ...) CHILDREN;
- dimension(Dimension) CHILDREN;

**Description:** 

As a function, `dimension()` returns a Dimension object `dimension` that describes a measured dimension.
Arguments passed to `dimension()` are bounds-checked for sanity and suitable defaults are applied before
calling `Dimension()` to obtain the returned `dimension` object. The returned object is suitable for use
as applied to a shape via the locally-scoped `$_annotate_dimension` variable, or by reusing it
in a subsequent module call to `dimension()`, or as passed directly to `measure()`.

As a module, `dimension()` applies a set of given dimension attributes to children of the `dimension()`
module call. This and other dimensions can be later accessed, queried, or rendered into the 3D scene
with `measure()`. If one or more Dimension objects are already applied in the current
hierarchy, `dimension()` will add to that list.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dim`                | The dimension value. No default.
`Dimension`          | An already-instantiated Dimension object. No default.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`context`            | Additional context to present underneath or alongside the dimension value. No default.
`tolerance`          | A value of tolerance for the specified dimension. No default.
`units`              | A string to be used as the dimension units, if specified (eg, `"mm"`, `"ft"`). No default.
`isdiam`             | If set to `true`, the dimension will be considered a diameter, and have its labels and placements adjusted accordingly. Default: `false`
`israd`              | If set to `true`, the dimension will be considered a radius, and have its labels and placements adjusted. Default: `false`
`isdeg`              | If set to `true`, the dimension will be considered an angle in degrees, and have its label adjusted. Default: `false`
`isflyout`           | If set to `true`, the dimension will be treated as a flyout. Default: `false`
`ext`                | The length of the extension lines (and, the distance from the centerline of the model this dimension should be presented). No default.
`aso`                | A list tuple of three settings: the position anchor the Dimension should attach to (*on the parent*); a number of degrees to spin the Dimension model before positioning it onto the parent; and, the orientation to use for the Dimension model before positioning or spinning. Default: `[FWD+BOTTOM, 0, UP]`
`font_size`          | Size of the font the dimension and context will be presented in. Default: `2`
`font_thickness`     | The thickness (or height) the font will be produced at. Default: `0.5`
`color`              | Name of color to render dimensions, their lines & extensions, and context in. Default: `black`
`pos`                | Absolute position relative to the shape at which the dimension should be placed. Considered deprecated in favor of `aso`. No default.


It is not an error to invoke `dimension()` as a function without either a valid `dim` value, or an instatiated `Dimension` object,
however `dimension()` will return an undef value in this case, and the caller should check for that.
It is also not an error to invoke `dimension()` as a module in the same way: calling `dimension()` as a module when there is no
valid `dim` value or `Dimension` object won't change any existing dimensions, nor will it change the list of dimensions in
the current hierarchy, nor will it inhibit processing the child modules yet to be processed.

**Todo:** 

- fully support 2D shapes

**Example 1:** creating a basic Dimension object:

    include <openscad_annotations/dimensioning.scad>
    d = dimension(10);
    echo(obj_debug_obj(d));
    // yields to the console:
    // ECHO: "0: _toc_: Dimension
    // 1: dim (i: undef): 10
    // 2: context (s: undef): undef
    // 3: tolerance (i: undef): undef
    // ...

<br clear="all" /><br/>

**Example 2:** applying a dimension to a basic 3D shape: note that there's no appreciable change to the cube:

<img align="left" alt="dimension() Example 2" src="images/dimensioning/dimension_2.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(10)
       cube(10, center=true);

<br clear="all" /><br/>

**Example 3:** applying a dimension to a basic 3D shape: same example as above, but now `echo()` is called as a child to the `cube()`, displaying the Dimension object:

<img align="left" alt="dimension() Example 3" src="images/dimensioning/dimension_3.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(10)
        cube(10, center=true)
            echo(obj_list_debug_obj($_annotate_dimensions));
    // yields to the console:
    // ECHO: ["0: _toc_: Dimension
    // 1: dim (i: undef): 10
    // 2: context (s: undef): undef
    // 3: tolerance (i: undef): undef
    // ...

<br clear="all" /><br/>

**Example 4:** applying multiple dimensions to a basic 3D shape, one `dimension()` call at a time: note the second `Dimension` object with the `context` attribute set:

<img align="left" alt="dimension() Example 4" src="images/dimensioning/dimension_4.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(10)
        dimension(20, context="additional")
            cube(10, center=true)
                echo(obj_list_debug_obj($_annotate_dimensions));
    // yields to the console:
    // ECHO: ["0: _toc_: Dimension
    // 1: dim (i: undef): 10
    // 2: context (s: undef): undef
    // 3: tolerance (i: undef): undef
    // ...
    // 13: color (s: black): undef
    // 14: pos (l: []): []", "0: _toc_: Dimension
    // 1: dim (i: undef): 20
    // 2: context (s: undef): additional
    // 3: tolerance (i: undef): undef
    // ...

<br clear="all" /><br/>

**Example 5:** applying an invalid dimension to a basic 3D shape: note the empty list, instead of Dimension objects:

<img align="left" alt="dimension() Example 5" src="images/dimensioning/dimension_5.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(undef)
        cube(10, center=true)
            echo($_annotate_dimensions);
    // yields to the console:
    // ECHO: []

<br clear="all" /><br/>

---

### Module: measure()

**Synopsis:** Create dimension annotations around an attachable 3D shape, or "measure a shape"

**Usage:** 

- [PARENT] measure();
- [PARENT] measure(<dimensions=[]>, <bosl2_dims=true>);

**Description:** 

`measure()` provides dimensioning elements around a 3D model.
The measurements and dimensions are intended to mimic those seen in engineering diagrams, to
give a sense of scale and scope to models. *The results of measure() are not intended to support
precise engineering use-cases.*

Dimensioning elements
may be provided in one of three ways: as an argument, the `dimensions` list can specify zero or
more Dimension objects; as a special inherited variable `$_annotate_dimensions`, which is a list
containing one or more Dimension objects in its first element, as set by `dimension()`; and, as native BOSL2
geometry located in `$parent_geom`, which defines outer boundaries of models that are
attachable.

Base 507common objects that can support `obj()` should provide Dimension objects via that module.

If the Dimension object has a `pos` attribute set to a value, the resulting dimension line will be
moved to that position relative to `[0,0,0]` in the context of the parent shape `[PARENT]`.

If there is no `pos` attribute set, the dimension lines are arranged around an attachable model `[PARENT]` according to the Dimension's
`aso` attribute (short for "attach-point, spin, orient"). The Dimension is modeled into
a dimension line, then spun and oriented, and *then* positioned to the `attach-point` of `aso`.

Dimension extenders `ext` are automatically adjusted to accomodate all the Dimensions that are
placed at that anchor-point; Dimension objects are sorted by their dimension `dim` attribute,
with the smallest values closest to the model, and the largest values furthest away, providing
a nested set of dimensions that hopefully do not overlap. Multiple dimensions of the same `dim` value
will be displayed in no specific order to each other.

Calling `measure()` as a child to a model that neither declares any Dimensions nor
provides any `$parent_geom` geometry isn't an error, and shouldn't affect the
creation or rendering of the model.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dimensions`         | A list of Dimension objects. The Dimensions can be provided in any order. Default: `[]`
`bosl2_dims`         | If set to `false`, the `$parent_geom` geometry produced by BOSL2 won't be displayed as a measurement. Default: `true`


Though this will work with any BOSL2 3D attachable model, it currently will not work with any 2D models (eg, `circle()`).


Explain: Why do we use `aso` and its convoluted flipping and positioning and not just anchor?

**Todo:** 

- fully support 2D shapes
- Better support needed for: pie slice, wedge, onion, teardrop, vnf-extent, tube, torus: they have inside or extended aspects of their shape that are not represented by `$parent_geom`

**Example 1:** basic cuboid() measurement:

<img align="left" alt="measure() Example 1" src="images/dimensioning/measure.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    cuboid(15)
        measure();

<br clear="all" /><br/>

**Example 2:** basic prismoid measurement:

<img align="left" alt="measure() Example 2" src="images/dimensioning/measure_2.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    prismoid(size1=[25,30], size2=[12,15], h=15)
        measure();

<br clear="all" /><br/>

**Example 3:** basic VNF-extent type measurement: BOSL2's `octohedron()` produces its shape as a VNF, and `measure()` can't yet fully realize VNF's complexity, so it falls back to measuring a simple bounding box around the shape:

<img align="left" alt="measure() Example 3" src="images/dimensioning/measure_3.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    octahedron(size=20)
        measure();

<br clear="all" /><br/>

**Example 4:** basic rect\_tube measurement. Note there is no internal dimension measurement produced:

<img align="left" alt="measure() Example 4" src="images/dimensioning/measure_4.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    rect_tube(size=10, wall=2, h=15)
        measure();

<br clear="all" /><br/>

**Example 5:** basic wedge measurement. Note it's z-axis placement isn't ideal, but still functional:

<img align="left" alt="measure() Example 5" src="images/dimensioning/measure_5.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    wedge([20, 40, 15])
        measure();

<br clear="all" /><br/>

**Example 6:** basic cylinder measurement:

<img align="left" alt="measure() Example 6" src="images/dimensioning/measure_6.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    cyl(d=20, h=15)
        measure();

<br clear="all" /><br/>

**Example 7:** cylinder with two different diameter settings:

<img align="left" alt="measure() Example 7" src="images/dimensioning/measure_7.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    cyl(d=20, d2=10, h=15)
        measure();

<br clear="all" /><br/>

**Example 8:** same cylinder as above with two different diameter settings, but specified with radii (`r`, `r2`) instead of diameters (`d`, `d2`):

<img align="left" alt="measure() Example 8" src="images/dimensioning/measure_8.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    cyl(r=10, r2=5, h=15)
        measure();

<br clear="all" /><br/>

**Example 9:** same cylinder as above again, but with `xcyl()`, which has it oriented to the right:

<img align="left" alt="measure() Example 9" src="images/dimensioning/measure_9.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    xcyl(l=15, d=20, d2=10)
        measure();

<br clear="all" /><br/>

**Example 10:** basic tube measurement. Note there is no internal dimension measurement produced:

<img align="left" alt="measure() Example 10" src="images/dimensioning/measure_10.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    tube(or=15, wall=4, h=15)
        measure();

<br clear="all" /><br/>

**Example 11:** basic pie slice: the geometry dimensions are accurate, however there's not enough information provided to show the measure of the angle in the shape:

<img align="left" alt="measure() Example 11" src="images/dimensioning/measure_11.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    pie_slice(ang=45, l=20, r=10)
        measure();

<br clear="all" /><br/>

**Example 12:** to fully illustrate the angle shown with `pie_slice()`, a flyout can be slapped right on top:

<img align="left" alt="measure() Example 12" src="images/dimensioning/measure_12.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(45, isdeg=true, isflyout=true, aso=[TOP])
        pie_slice(ang=45, l=20, r=10)
            measure();

<br clear="all" /><br/>

**Example 13:** basic sphere measurement:

<img align="left" alt="measure() Example 13" src="images/dimensioning/measure_13.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    sphere(10)
        measure();

<br clear="all" /><br/>

**Example 14:** basic torus measurement:

<img align="left" alt="measure() Example 14" src="images/dimensioning/measure_14.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    torus(id=15, od=20)
        measure();

<br clear="all" /><br/>

**Example 15:** basic teardrop measurement. Note that while the radius and thickness are accurate, there is not measurement data made available for the point:

<img align="left" alt="measure() Example 15" src="images/dimensioning/measure_15.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    teardrop(r=15, h=10, ang=30)
        measure();

<br clear="all" /><br/>

**Example 16:** basic teardrop measurement: like with `pie_slice()` above, a flyout can be applied to note what the teardrop's angle is:

<img align="left" alt="measure() Example 16" src="images/dimensioning/measure_16.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(30, isdeg=true, isflyout=true, aso=[RIGHT+TOP])
        teardrop(r=15, h=10, ang=30)
            measure();

<br clear="all" /><br/>

**Example 17:** basic onion shape measurement. Note that while the diameter is accurate, there is not measurement data made available for the point:

<img align="left" alt="measure() Example 17" src="images/dimensioning/measure_17.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    onion(r=15, ang=30)
        measure();

<br clear="all" /><br/>

**Example 18:** dimensions can be pre-calculated and passed directly to `measure()` when it's not feasible to use `dimension()` to set them within the hierarchy:

<img align="left" alt="measure() Example 18" src="images/dimensioning/measure_18.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    d1 = dimension(15, units="mm", context="cuboid()");
    cuboid(15)
         measure(dimensions=[d1]);

<br clear="all" /><br/>

**Example 19:** built-in BOSL2 dimensions can be prevented from being displayed with the `bosl2_dims` argument (of course, they're still there; `measure()` simply ignores them):

<img align="left" alt="measure() Example 19" src="images/dimensioning/measure_19.png" width="320" height="240">

    include <openscad_annotations/dimensioning.scad>
    dimension(15, context="this is the only shown measurement")
        cuboid(15)
            measure(bosl2_dims=false);

<br clear="all" /><br/>

**Example 20:** dimensions can be displayed as flyouts, by setting `isflyout` to `true`:

<img align="left" alt="measure() Example 20" src="images/dimensioning/measure_20.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/dimensioning.scad>
    dimension(15^3, context="volume", units="mm^3", isflyout=true, aso=[TOP])
        cuboid(15)
            measure();

**Example 21:** flyouts can be positioned at any arbitrary position:

<img align="left" alt="measure() Example 21" src="images/dimensioning/measure_21.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/dimensioning.scad>
    dimension("X", context="marks the spot", isflyout=true, pos=[-3, 7.5, 7.5])
        cuboid(15)
            measure();

**Example 22:** flyouts can be positioned at any standard cardinal attachment point:

<img align="left" alt="measure() Example 22" src="images/dimensioning/measure_22.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/dimensioning.scad>
    dimension("X", context="marks the spot", isflyout=true, aso=[FWD+LEFT+TOP])
        cuboid(15)
            measure();

**Example 23:** both line and flyout dimensions can be mixed and matched when assigning to a shape, and can be applied in any order, and `measure()` will stack them in the right order:

<img align="left" alt="measure() Example 23" src="images/dimensioning/measure_23.png" width="320" height="240">

<br clear="all" />

    include <openscad_annotations/dimensioning.scad>
    dimension(2.02)
        dimension(1.2)
            dimension(1.62, aso=[RIGHT+TOP, 90, UP])
                dimension(11.0)
                    dimension(1.6, aso=[RIGHT+BOTTOM, 90, UP])
                        dimension(60, isflyout=true, isdeg=true, pos=[0,0,10])
                            cuboid(20)
                                measure();

---

