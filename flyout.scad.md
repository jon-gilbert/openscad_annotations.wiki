# LibFile: flyout.scad

Methods for producing flyout elements.

To use, add the following lines to the beginning of your file:

    include <openscad_annotations/flyout.scad>

## File Contents

- [`flyout()`](#module-flyout)
- [`flyout_to_pos()`](#module-flyout_to_pos)


### Module: flyout()

**Usage:** 

- flyout();
- flyout() [CHILDREN];
- flyout(<leader=5>, <thickness=0.5>, <text=undef>, <color="black">, <alpha=0.5>, <leg1=undef>, <leg2=undef>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Creates a flyout line from one attachable point to another. Flyouts have two line leg segments angled between them, and
provide two named anchors for positioning between model elements, suitable for calling attention to model aspects.

The leg lengths are directed by the `leader` argument; if `leg1` or `leg2` are specified, they will be applied instead to
the two leg lengths.

The flyout and all subsequent children (attached or not) to the flyout will be colored with the `color` argument.
If you need finer control on the colorization of the flyout and its attachments, you can do something like:
```
recolor("black")
   flyout(leader=20, color=undef)
      attach("flyout-text", LEFT)
         recolor("red")
            attachable_text3d("A!");
```

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`leader`             | The length of each part of flyout lines. Default: `5`
`thickness`          | The thickness of the leader lines used in the flyout. Default: `0.5`
`text`               | A string of text to be positioned at the flyout's ending. Default: `undef` (for no text)
`color`              | A string naming the color to render the flyout and children attached to the flyout (*including* the value of `text`, if present). Default: `black`
`alpha`              | Sets the alpha transparancy of the flyout and children attached to the flyout. Default: `0.5`
`leg1`               | Set the length of the leg between the flyout's point and the flyout's angle. Default: the value of `leader`
`leg2`               | Set the length of the leg between the flyout's angle and the flyout's text point. Default: the value of `leader`
`anchor`             | Translate so anchor point is at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchoring. Default: `0`
`orient`             | Vector direction to which the model should point after spin. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`flyout-point`       | The start, pointy-end of the flyout, where the arrow is, oriented downwards.
`flyout-text`        | The end, text-end of the flyout, where descriptive text is placed, oriented rightwards.

**Figure 1:** Available named anchors:

<img align="left" alt="flyout() Figure 1" src="images/flyout/flyout_fig1.png" width="320" height="240">

<br clear="all" />

**Example 1:** a basic flyout:

<img align="left" alt="flyout() Example 1" src="images/flyout/flyout.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    flyout();

<br clear="all" /><br/>

**Example 2:** a basic flyout with a simple line of text:

<img align="left" alt="flyout() Example 2" src="images/flyout/flyout_2.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    flyout(text="Some text");

<br clear="all" /><br/>

**Example 3:** attaching the flyout to a specific object; and, attaching some text to the flyout:

<img align="left" alt="flyout() Example 3" src="images/flyout/flyout_3.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    sphere(d=20)
      attach(TOP+RIGHT, "flyout-point", norot=true)
         flyout()
            attach("flyout-text", LEFT)
               attachable_text3d("Sphere", size=5);

<br clear="all" /><br/>

**Example 4:** because `flyout()` is just a regular old attachable shape, text isn't the only thing that can be attached to it:

<img align="left" alt="flyout() Example 4" src="images/flyout/flyout_4.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    sphere(d=20)
      attach(TOP+RIGHT, "flyout-point", norot=true)
         flyout()
            attach("flyout-text", LEFT)
               sphere(3);

<br clear="all" /><br/>

**Example 5:** leg adjustment: `flyout()` will permit differing lengths of each leg:

<img align="left" alt="flyout() Example 5" src="images/flyout/flyout_5.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    flyout(text="a", leg1=10, leg2=3);

<br clear="all" /><br/>

---

### Module: flyout\_to\_pos()

**Usage:** 

- flyout_to_pos(pos);
- flyout_to_pos(pos) [CHILDREN];
- flyout(pos, <leader=5>, <thickness=0.5>, <text=undef>, <color="black">, <alpha=0.5>, <leg1=undef>, <leg2=undef>);

**Description:** 

Creates a flyout line from one attachable point to another, and moves that flyout so that its point is at the absolute position `pos`.
Flyouts have two line leg segments angled between them, and provide two named anchors for positioning between
model elements, suitable for calling attention to model aspects.

The leg lengths are directed by the `leader` argument; if `leg1` or `leg2` are specified, they will be applied instead to
the two leg lengths.

The flyout and all subsequent children (attached or not) to the flyout will be colored with the `color` argument.
If you need finer control on the colorization of the flyout and its attachments, you can do something like:
```
recolor("black")
   flyout([10,10,10], leader=20, color=undef)
      attach("flyout-text", LEFT)
         recolor("red")
            attachable_text3d("A!");
```

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pos`                | The absolute `[x,y,z]` position at which the flyout's point is to be. No default

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`leader`             | The length of each part of flyout lines. Default: `5`
`thickness`          | The thickness of the leader lines used in the flyout. Default: `0.5`
`text`               | A string of text to be positioned at the flyout's ending. Default: `undef` (for no text)
`color`              | A string naming the color to render the flyout and children attached to the flyout (*including* the value of `text`, if present). Default: `black`
`alpha`              | Sets the alpha transparancy of the flyout and children attached to the flyout. Default: `0.5`
`leg1`               | Set the length of the leg between the flyout's point and the flyout's joint. Default: the value of `leader`
`leg2`               | Set the length of the leg between the flyout's joint and the flyout's text point. Default: the value of `leader`
`spin`               | Rotate this many degrees around the Z axis after anchoring. Default: `0`


It is an error to not specify a `pos` position to `flyout_to_pos()`, and if `pos` is undefined an error will be logged and
`[0,0,0]` will be used in its place.

**Example 1:** a basic flyout, manually positioned at `[10,0,0]`:

<img align="left" alt="flyout\_to\_pos() Example 1" src="images/flyout/flyout_to_pos.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    flyout_to_pos([10, 0, 0]);

<br clear="all" /><br/>

**Example 2:** a basic flyout, manually positioned at `[10,0,0]`, with a block of text attached:

<img align="left" alt="flyout\_to\_pos() Example 2" src="images/flyout/flyout_to_pos_2.png" width="320" height="240">

    include <openscad_annotations/flyout.scad>
    flyout_to_pos([10, 0, 0])
       attach("flyout-text", LEFT)
          attachable_text3d("Point", size=5);

<br clear="all" /><br/>

---

