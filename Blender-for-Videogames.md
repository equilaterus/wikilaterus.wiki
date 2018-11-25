> This is a WIP wikilaterus page

## Settings

* Interface
    * View manipulation > **Auto depth**: turn on for a better navigation between closer and far objects.

    * Activate Layer managment add on

    * Better performance: System > anisotropic filtering > VBOS

* Viewport
    * N > GSL > **Backface culling** to show only visible faces (not as if always they were are double-sided).

## Hotkeys

|Shorcut             |Action                                             
|---------           |---------        
|t                   | Toolshef                                 
|Home                | View all objects                                  
|.                   | Focus selected object                             
|shift + f           | Pilot view mode                                   
|ctrl + alt + q      | 4 view screen (top, front, right, perspective)    
|shift + s           | snap                                              
|z                   | Display mode solid                                
|alt + z             | Display mode textured                             
|o                   | proportial                                        
|shift tab           | snap
|ctrl                | while moving snap on the fly
|ctrl + b            | bevel (edit mode)
|ctrl + a            | apply
|alt + s             | undo scale
|ctrl + tab          | mesh select mode
|w                   | specials
|alt                 | EDGE LOOP SELECT
|ctrl + r            | Add ring loop
|g+g                 | Special move
|f                   | Add face
|j                   | Add face between vertex
|i                   | Inset
|alt+m               | Merge
|alt+p               | Generate center vertex and faces
|ctrl+m              | Mirror

## Modeling

> **Tab to enter edit mode**

* **Selecting**
    * **Misc**
        * Mesh select mode [ ctrl + tab]
        * All [ A + A ]
        * Marker border select [ B ]
        * Marker border un-select [ B + Middle mouse ]
    * **Loose parts**
        * Current selection [ ctrl + L ]
        * Current pointer [ L ]

* **Common Tools**
    * Extrude [ E ]
    * Bevel [ B ]
    * Inset [ I ]


* **Transforming**
    * Move [ G ]
        * Vertex slide [ G + G]
    * Scale [ S ]
    * Rotate [ R ]
    * Options
        * Select transformation axis [ X, Y or Z ]
        * Lock transformation axis [ shift + (X, Y or Z)]
    * **Snapping**
        * Toogle snap [ shift + tab ]
        * Snap on the fly [ ctrl ]

* **Cutting - Adding extra elements**
    * **General**
        * Subdivide [ W > subdivide]
        * Add faces and edges between vertex [ J ]
        * Generate center vertex and faces [ alt + P ]
    * **Knife** [ K ]
        * Center [ ctrl ]  
        * Angle constraint [ C ]
        * Cut through [ Z ]

* **Removing extra elements**
    * **General**
        * Remove doubles  [ W > remove doubles]
        * Remove or dissolve [ X ]

* **Shading**
    * Face options [ ctrl + f ]
        * Shade Smooth: smooth selected faces
    * Edge options [ ctrl + e ]
        * Mark sharp: "removes" smooth of an edge

* **Curves**
    * *Edit mode*
        * Set handle type to automatic before modeling [ v ]        
    * *Object mode*
        * Convert to mesh [ alt + c ]
    
## Smoothing

* Activate auto smooth at 180º.

  ![Autosmooth](https://equilaterus.github.io/wikilaterus/assets/img/blender/auto-smooth.PNG)

* Select faces and use **Shade Smooth** using [ ctrl + f ]

* Mark sharp required edges using option at [ ctrl + e] 

## High-poly (non-destructive)

* Select all and remove **marked as sharp** founded on [ ctrl + e ].

* Select edges where you want to add extra polygons:
    * Select them manually.
    * Or check **Sharp edges** from select menu and configure angle until it selects the parts where you want to add polygons.

        ![Select Sharp edges](https://equilaterus.github.io/wikilaterus/assets/img/blender/select-sharp-edges.PNG)  

* Use **bevel modifier** with a 1.00 of weight at edges data and play with *width* and *segments* values.

    ![Clone Github](https://equilaterus.github.io/wikilaterus/assets/img/blender/bevel-modifier-sharp-edges.PNG)

## Removing n-gons

* Selecting **n-gons**
    * Select menu > Select all by trait > Select faces by side
* Removing them
    * Add faces and edges between vertex [ j ]
    * Generate center vertex and faces [ alt + p ]
