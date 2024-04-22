A short collection of examples.

## Expanding parts with `partno_attach()`
We start with a model with four simple but distinct parts: a collar or slot (made of the first `tube()` call); a rod that has a fastener mounted to its top; and two rods that fit into that fastener. 
```openscad
include <openscad_annotations/annotate.scad>

tube(id=4, od=8, h=5)
    partno_attach(CENTER, undef, 0, 2)
        cyl(d=4, h=10)
            attach(TOP, RIGHT, overlap=2)
                tube(id=4, od=8, h=8)
                    partno_attach([TOP, BOTTOM], BOTTOM, overlap=4, partno="idx")
                        cyl(d=4, h=10, anchor=BOTTOM);
```
On its own, the entire in-scene model looks like this:
![partno_attach_1](images/Examples/partno_attach_1.png)

When an `EXPAND_PARTNO` variable is inserted and set to `true`, the individual parts will be expanded outwards from each other:
```openscad
include <openscad_annotations/annotate.scad>
EXPAND_PARTS = true; 
// remainder of the example is as above
```
![partno_attach_2](images/Examples/partno_attach_2.png)
Parts remain oriented as they are originally modeled and attached, but for clarity they are displaced from each other some distance. Each distinct part in the model has a leader line indicating how it fits within the rest of the model. 

### Animating models with `partno_attach()`

`partno_attach()` already honors OpenSCAD's `$t` time variable, so animating the expansion of a collection of parts needs no extra OpenSCAD code: pull up the Animation tab in OpenSCAD and set the FPS and Steps like normal, and OpenSCAD will produce frames of the distinct parts collapsing in on themselves. 

![partno_attach_animate_1](images/Examples/partno_attach_animate_1.gif)

If you just want to animate your model *without* part expansion, set `EXPAND_PARTS` to `false` (or, just remove the variable declaration). 

