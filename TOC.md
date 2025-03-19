# Table of Contents

## List of Files

**Miscellaneous:** 

- [annotate.scad](#1-annotatescad) ([docs](annotate.scad))
Functions and modules for annotating models
- [bosl2\_geometry.scad](#2-bosl2_geometryscad) ([docs](bosl2_geometry.scad))

- [common.scad](#3-commonscad) ([docs](common.scad))

- [dimensioning.scad](#4-dimensioningscad) ([docs](dimensioning.scad))
dimensioning methods and functions
- [flyout.scad](#5-flyoutscad) ([docs](flyout.scad))
dimensioning methods and functions
- [mechanical.scad](#6-mechanicalscad) ([docs](mechanical.scad))


## 1. [annotate.scad](annotate.scad)

Functions and modules for annotating models  
- [Applying Annotations to Shapes and Modules](annotate.scad#section-applying-annotations-to-shapes-and-modules)  
    - [`label()`](annotate.scad#functionmodule-label) Func/Mod – Return or apply a label annotation to a hierarchy of children modules
    - [`desc()`](annotate.scad#functionmodule-desc) Func/Mod – Return or apply a description annotation to a hierarchy of children modules
    - [`spec()`](annotate.scad#functionmodule-spec) Func/Mod – Return or apply a specification annotation to a hierarchy of children modules
    - [`obj()`](annotate.scad#functionmodule-obj) Func/Mod – Apply an Object annotation to a hierarchy of children modules
    
- [Annotating Part Numbers, and Parting Out Modules](annotate.scad#section-annotating-part-numbers-and-parting-out-modules)  
    - [`partno()`](annotate.scad#functionmodule-partno) Func/Mod – Return or apply a part-number annotation to a hierarchy of children modules
    - [`partno_attach()`](annotate.scad#module-partno_attach) Mod – attachable-aware partno() module
    - [`expand_parts()`](annotate.scad#functionmodule-expand_parts) Func/Mod – Determines or gates the expansion of parts
    - [`collapse_parts()`](annotate.scad#functionmodule-collapse_parts) Func/Mod – Determines or un-gates the expansion of parts
    - [`isolate_part()`](annotate.scad#functionmodule-isolate_part) Func/Mod – Determines or starts the isolation of a single part
    - [`isolated_part()`](annotate.scad#function-isolated_part) Func – Returns the current part number to isolate
    
- [Displaying Annotations onto Shapes and Models](annotate.scad#section-displaying-annotations-onto-shapes-and-models)  
    - [`annotate()`](annotate.scad#module-annotate) Mod – Annotate a shape or model within scene
    

## 2. [bosl2\_geometry.scad](bosl2_geometry.scad)

- [Geometry Debugging Modules](bosl2_geometry.scad#section-geometry-debugging-modules)  
    - [`parent_geom_debug()`](bosl2_geometry.scad#module-parent_geom_debug) Mod – Display geometry debugging information
    - [`parent_geom_debug_axis()`](bosl2_geometry.scad#module-parent_geom_debug_axis) Mod – Display geometry axis information
    - [`parent_geom_debug_anchors()`](bosl2_geometry.scad#module-parent_geom_debug_anchors) Mod – Display named anchor debugging information for a given shape
    - [`parent_geom_debug_bounding_box()`](bosl2_geometry.scad#module-parent_geom_debug_bounding_box) Mod – Draw a bounding box around a given shape
    
- [Geometry Debugging Functions](bosl2_geometry.scad#section-geometry-debugging-functions)  
    - [`parent_geom_bounding_box()`](bosl2_geometry.scad#function-parent_geom_bounding_box) Func – Obtain a boundary box surrounding an attachable shape
    - [`position_from_center_to_vector()`](bosl2_geometry.scad#function-position_from_center_to_vector) Func – Return the 3D position of a cardinal or named anchor based on a shape's geometry
    - [`path_from_center_to_vector()`](bosl2_geometry.scad#function-path_from_center_to_vector) Func – return a path from the center of a shape to a cardinal vector or anchor point
    

## 3. [common.scad](common.scad)

- [Common Functions and Modules](common.scad#section-common-functions-and-modules)  
    - [`ok_to_annotate()`](common.scad#functionmodule-ok_to_annotate) Func/Mod – Determine if annotation should be done
    

## 4. [dimensioning.scad](dimensioning.scad)

dimensioning methods and functions  
- [Modules](dimensioning.scad#section-modules)  
    - [`dimension()`](dimensioning.scad#functionmodule-dimension) Func/Mod – Set or augment a shape's list of applicable dimensions
    - [`measure()`](dimensioning.scad#module-measure) Mod – Create dimension annotations around an attachable 3D shape, or "measure a shape"
    

## 5. [flyout.scad](flyout.scad)

dimensioning methods and functions  
    - [`flyout()`](flyout.scad#module-flyout) Mod
    - [`flyout_to_pos()`](flyout.scad#module-flyout_to_pos) Mod
    

## 6. [mechanical.scad](mechanical.scad)

- [Mechanical Annotation Modules](mechanical.scad#section-mechanical-annotation-modules)  
    - [`mech()`](mechanical.scad#functionmodule-mech) Func/Mod – assign mechanical metadata to models
    - [`mechanical()`](mechanical.scad#module-mechanical) Mod – produce mechanical annotation for a model
    

