## Basic idea ##
![image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/bldg2/zaandam_division.jpg)

Everything starts from a building **Footprint**. A number of levels, roof shape and other attributes can be defined for the **Footprint**:
```css
footprint[condition] {
    numLevels: 5;
    roofShape: gabled;
}
```
Here and below a domain specific language is used to describe the style of the building. The language is designed to be human-readable. A text file with the domain specific language can be used to share and exhange the building style. Other means are possible to describe the building style. For example XML, visual node-based editor (see below), etc. In each case the text, binary or visual representation of the building style must parsed and a Python structure similar to [the one](https://github.com/vvoovv/blender-osm/blob/release/style/default.py) used in the code must be created.

A building volume is generated for the **Footprint** definition. The building volume contains a number of **Facade**s, **RoofSide**s, **Ridge**s. A style can be defined for them. For example, the front **Facade** is divided into repeating sections or divisions (**Div**s):

[Window and Balcony] [Staircase] [Balcony and Window symmemtrically and flipped]

The above **Div** is repeated 3 times for the example building.

The look of a **Facade** is defined through the concept of _markup_. A **Facade** element can have a _markup_ which can contain a number of **Div**s or **Level**s. A **Level** is the special case of the **Div** element where its elements are arranged horizontally and the level's index should be taken into account.
```css
facade@brown_brick {
    claddingMaterial: brick
    claddingColor: brown;    
}
facade[front] {
    use: brown_brick;
    symmetry: middle-of-last;
    symmetryFlip: true;
    markup: [
        div{
            id: main_section;
            label: Window and Balcony;
            markup: [
                level{
                    markup: [
                        window{
                            width: 1.8;
                            height: 2.10;
                            rows: 1;
                            panels: 2;
                        }
                        balcony{

                        }
                    ]
                }
                basement{
                    markup: [
                        window{
                            width: 1;
                            height: 1;
                            rows: 1;
                            panels: 1;
                        }
                    ]
                }
            ]
        }
        div{
            label: Staircase;
            level {
                offset: 0.5 level;
            }
            markup: [
                level {
                    markup: [
                        window{
                            width: 0.8;
                            height: 0.8;
                            rows: 1;
                            panels: 1; 
                        }
                    ]
                }
                level[i=0] {
                    markup: [
                        door{
                            label: entrance door;
                        }
                    ]
                }
            ]
        }      
    ]
}


facade[back] {
    symmetry: rightmost-of-last;
    markup: [
        level {
            markup: [
                balcony{}
                window{
                    id: back_facade_window;
                    width: 1.2;
                    height: 1.8;
                    panels: 1;
                }
                window{
                    use: back_facade_window;
                }
            ]
        }
    ]
}


roof_side[front] {
    markup: [
        div{
            width: from(main_section);
            symmetry: rightmost-of-last;
            markup: [
                window{
                    id: roof_window;
                    width: 0.8;
                    height: 0.8;
                    rows: 1;
                    panels: 1;
                }
                window{
                    use: roof_window;
                }
            ]
        }
    ]
}

roof_side[back] {
    markup: [
        div {
            width: from(main_section);
            symmetry: rightmost-of-last;
            markup: [
                Dormer{}
            ]
        }
    ]
}

ridge {
   markup: [
       div {
           width: from(main_section);
           repeat: no;
           markup: [
               chimney{}
           ]
       }
   ]
}
```

The first style block defines the cladding (material and color) for all facades.

The second style block defines the appearance of the front facade. A pair of square brackets is **[ ]** is used to define a markup. Which facade is taken as the front, back, side one, is to be defined. The facade is divided into two **Div**s with the names _Window and Balcony_ and _Staircase_. They are totally symmetrical relative to the middle of the _Staircase_.

Now we define how each **Level** and the **Basement** look like.

Note, how the _Staircase_ is defined. Within the **Div** we have the style block next to the markup definition:
```css
level {
    offset: 0.5 level;
}
```
The attributes of that style block are applied to all style blocks of the type **Level** within the markup definition.

Only one type of the elements **Div**s or **Level**s is allowed within a markup definition. We define the markup for each level as **Window** and **Balcony**.

## Style block: further notes ##
A style block can have a condition in the header of the style block. The condition must be surrounded be the square brackets:
```css
footprint[condition] {
    levels: 5;
    roof-shape: gabled;
}
```
The style block is taken into account only if the _condition_ is evaluated to _true_.

The structure of a style block is shown below:
```
element[condition] {
    <pairs: attribute: value;>
    <style blocks used to calculated the the resulting style for the markup elements>
    [
        <markup definition>
    ]
}
```
There can 3 parts in each style block. All parts are optional, but at least one part is required. The order of the parts is important.

The first part is one or more pairs:
```
attribute: value;
```
It resembles CSS. Each pair attribute-value must end with a semicolon.

Next, a number of style blocks can be defined. They are used to calculate the resulting style for the markup elements.

Finally, a markup can be defined within the square brackets **[ ] **.

## Style calculation ##
Two cases are to distinguish: the element is a part of the markup definiton and the element is not a part of the markup definition.

### Element is NOT a part of the markup definition
If two elements of the same type are located on the same level of hierarchy, the attributes of the element defined later in the hierarchy override the attributes of the elements defined earlier.

If two element of the same type are located on different levels of hierarchy, the attributes of the element defined deeper in the hierarchy override the attributes of the elements defined closer to the top of the hierachy.

If two elements of the same type are located on the same level of hierarchy, the markup of the element defined earlier in the hierarchy overrides _completely_ the markup of the elements defined earlier.

If there are elements located next to the markup definition, the resulting attributes calculated as described above are applied to the elements of the same type in the markup definition.

If there are nested markups and there are elements next to one of the markup definitions, the resulting attributes of the elements next to the markup definition are also applied to the elements of the same type lower in the hierarchy of markups.

However existing attributes of an element in the markup definition stay intact.

Special case: attributes for the cladding material and cladding color in the elements **Facade**, **Div**, **Level**.

### Element is a part of the markup definition
A markup elements defined within two square brackets **[ ]** do not affect each other. However, as described above, attributes of the elements located next to the markup definition are taken into account.

Markup in the elements **Facade**, **Div**, **Level** define how the related element looks like.

Elements of the type **Footprint** and **Facade** are also possible within two square brackets **[ ]** for the element **Footprint**. However, they do not define markup. If an element **Footprint** is located within two square brackets **[ ]**, it defines another **Footprint** to generate.

## Node-based visual editor

An initial code for the editor has been already created. It can be found in the repository [blosm-nodes](https://github.com/vvoovv/blosm-nodes/). There is also a [list](https://github.com/vvoovv/blosm-nodes/issues) of some tasks and ideas.

Each node has its counterpart in the above domain specific language and in the [Python classes](https://github.com/vvoovv/blender-osm/tree/dev/item/).

Each node has the output sockets:

* markup
* defs

The _markup_ socket is used to start a markup: connect it with the input socket _markup or previous_ of the first node of the markup definition. Once connected, the input socket changes its label to _markup_. To add additional nodes to the markup definiton, connect the output socket _next_ of the preceding node in the markup definition with the input socket _markup or previous_ of the subsequent node. Once connected with the output socket _next_, the input socket _markup or previous_ changes its label to _previous_.

The nodes connected to the _defs_ sockets correspond to the items located next to the markup definition as described above.

The task is to create the parser for the nodes that can produce a number of outputs:

* The Python structures similar to [the ones](https://github.com/vvoovv/blender-osm/tree/dev/style/default.py) from the source code. If both _blender-osm_ and _blosm-nodes_ are installed, a style created and saved in the node editor can be directly read by the _blender-osm_ addon.
* A text Python file that contains the same Python structures. In this way, a building style can be quickly designed with the node-based visual editor, then exported to a Python file and used by the _blender-osm_ addon without the need to have the _blosm-nodes_ installed.
* A text file with the domain specific language used in this document (this option is less important at the moment). An importer is also required to create the nodes setup out of a text file with the domain specific language.

## Domain specific language: further notes
The [ANTLR](https://www.antlr.org) framework can be used to parse a building style expressed in the domain specific language in Python and other programming languages. See also the [notes](https://github.com/vvoovv/notes/wiki/antlr) how to install and use the ANTLR and a [tutorial](https://tomassetti.me/antlr-mega-tutorial/).


# Updated concept

Instead of having the concept of implicitly overriden attributes, it is suggested to control explicitly which style blocks take part in overriding the attributes by specifying their names in the related style block. Then it should be easier to track which style blocks make contributions to the resulting style of an element, since those style blocks are referenced by name in the style definition.

Also, explicit referencing of other style blocks by name should allow sharing and reusing the styles of building elements, i.e. creating libraries of styles.

It is also to allow better handling resources for rendering (e.g. reusing the same material or 3D geometry).

Style blocks to be referenced by name must be defined in the very top of style hierarchy. The following syntaxis is proposed to define style blocks that can be referenced by name:
```css
element_type@style_block_name {
...
}
```
If a style block is defined using the syntaxis above, it is not used in style calculation in any way, unless it is referenced by name in another style block.

Here is how a style block can be referenced by name in another style block:
```css
    use: style_block_name;
```
Names of style blocks must be comma separated if several of them are to be used. The order of the names is important in that case. A style block referenced by name later, overrides the attributes of the style blocks referenced earlier
```css
    use: style_block_name1, style_block_name2, style_block_name3;
```

Below is the updated building style. A new syntaxis has been introduced:
```css
    levels: attr("building:levels") | random_weighted((4, 10), (5, 40), (6, 10));
```

It means: if the attribute _building:levels_ is undefined, then the alternative to the right is used.



```css

footprint[condition] {
    levels: attr("building:levels") | random_weighted((4, 10), (5, 40), (6, 10));
    roof-shape: gabled;
}

facade@brown_brick {
    cladding: brick brown;    
}

level@staircase {
    offset: 0.5 level;
}

window@back_facade_window {
    width: 1.2;
    height: 1.8;
    panels: 1;
}

window@roof_window{
    width: 0.8;
    height: 0.8;
    rows: 1;
    panels: 1;
}

div@window_and_balcony{
    label: Window and Balcony;
    [
        level{
            [
                window{
                    width: 1.8;
                    height: 2.10;
                    rows: 1;
                    panels: 2;
                }
                balcony{

                }
            ]
        }
        basement{
            [
                window{
                    width: 1;
                    height: 1;
                    rows: 1;
                    panels: 1;
                }
            ]
        }
    ]
}

div@staircase {
    use: staircase;
    label: Staircase;
    [
        level {
            [
                window{
                    width: 0.8;
                    height: 0.8;
                    rows: 1;
                    panels: 1; 
                }
            ]
        }
        level[i=0] {
            [
                door{
                    label: entrance door;
                }
            ]
        }
    ]
}

div@roof_side {
    width: from(main_section);
    symmetry: rightmost-of-last;
}



facade[front] {
    use: brown_brick;
    symmetry: middle-of-last;
    symmetry-flip: flip;
    [
        div{
            use: window_and_balcony;
            id: main_section;
            label: Window and Balcony;
        }
        div{
            use: staircase;
            label: Staircase;
        }      
    ]
}

facade[back] {
    use: brown_brick;
    symmetry: rightmost-of-last;
    [
        level {
            balcony{}
            window{
                use: back_facade_window
            }
            window{
                use: back_facade_window;
            }
        }
    ]
}


roof_side[front] {
    [
        div{
            use: roof_side;
            [
                window{
                    use: roof_window;
                }
                window{
                    use: roof_window;
                }
            ]
        }
    ]
}

roof_side[back] {
    [
        div {
            use: roof_side;
            [
                Dormer{}
            ]
        }
    ]
}

ridge {
   [
       div {
           width: from(main_section);
           repeat: no;
           [
               chimney{}
           ]
       }
   ]
}

```