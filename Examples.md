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
// Insert this anywhere within the above partno_attach() script:
EXPAND_PARTS = true; 
```
![partno_attach_2](images/Examples/partno_attach_2.png)
Parts remain oriented as they are originally modeled and attached, but for clarity they are displaced from each other some distance. Each distinct part in the model has a leader line indicating how it fits within the rest of the model. 

The leader lines are only shown when previewing the model. The primary goal of `partno()` expansion is to produce a model with distinct parts in a quick hierarchy, with an easy way to separate distinct parts in that model, for either clarity or part printing or whatever. The leader lines make it really easy to see how parts fit together, but they're illustrative and not a part of the model per se. So, when fully rendering the model (as with F6), the leaders aren't produced. 

### Animating models with `partno_attach()`

`partno_attach()` already honors OpenSCAD's `$t` time variable, so animating the expansion of a collection of parts needs no extra OpenSCAD code: pull up the Animation tab in OpenSCAD and set the FPS and Steps like normal, and OpenSCAD will produce frames of the distinct parts collapsing in on themselves. 

![partno_attach_animate_1](images/Examples/partno_attach_animate_1.gif)

If you just want to animate your model *without* part expansion, set `EXPAND_PARTS` to `false` (or, just remove the variable declaration). 

