## CSS CASCADING STYLE SHEET
--css is the language used to style html content
--it controls how web elements like colour, font layout, size ,spacing etc
--html structure
--css styling

## basic selector /syntax
 h1 {

    colour : red;

 }

 ## selector
 --universal      *
 --element
 --class .<classname>
 --id    #<id-value>
 
## types of styling
--external stylesheet
--internal style
--inline style

## color property
-- eg color: aqua;
--used to set the color of foreground

## background color property
--eg. background-color: aquamarine;
--used  to set the colour of background

## color systems
--rgb (red, green ,blue)
--max value 255

--hex hexadecimal hex6 decimal 0-9
--16 digits 
--0-9  (a,b,c,d,e,f)
--color: #ee0000


## text property
textalign
-- left /right/center/justify

text decoration
-- none underline /overline /linethorung
--text-decoration: underline;


text decoration style
--text-decoration-style: dotted;

text transform 
--text-transform: lovercase;

text shadow
-- text shadow : 5px 10px 20px black;
         hori(-2px)  ver(-2px)  spread color

letter- spacing
--letter-spacing: normal,2px ,-5px;    

word spacing
wod-spacing :normal,2px,-10px;

line height
line-height:normal,10% ,30px;

## font properties
--font-size : 20px;
--font-weight : normal /bold/ lighter/bolder/(100-900)
--font-family :serif/roboto;
--font-style : al/italic/oblique

## box model
-margin
-border
-padding
-content

## height
-it is used to set the height of the content
-height:20px;

## width
-it is used  to set the width of the content
-width: 20px;

## border
--it is used to set border in the content
--border-width;2px;
--boder-style: solid,dotted,dashed;
--border-colour:black,blue,pink;
-------shorthand
-------border:2px solid pink

## border radius
--it is used to round the corner if div
-- border-radius:10px;
-- border-radius:100px;
--border-top-left-radius:20px;

## padding
--padding: 20px
--padding-left/right/bottom/top: 20px;
--------shorthand
--------padding: 5px 10px 15px 20px;
-------- padding: 5px 10px;   vertical, horizontal

## margin
--margin: 20px
--margin-left/right/bottom/top: 20px;
--------shorthand
--------margin: 5px 10px 15px 20px;
-------- margin: 5px 10px;   vertical, horizontal

## inline/block
- inline- it takes the require space
- block- it takes full width

## display  property
display : inline/block/inline-block/none 
inline- margin is not counted
inline-block =margin is counted


## visibility
visibility:visible,hidden;
note:when we apply hidden the will be hidden but the space is set or reserved

## alpha channel
-----RGBA(A denotes opacity(0-1))
----color;rgba (22,232,12,0.5)

-----HSLA(hue,saturation,lightness,alpha)
 ----color;hsla (22,100%,50%,0.5)

 -----hex with alpha
 color:#ff000080~50%    (ef ff~100%)

## flexbox property
-it  is one dimensonal layout method for arranging item in row and column.

## flexbox model
--.tldr

## flexbox direction
--it shows the direction of flexbox;
--flexbox-direction: row;(default)
--flexbox-direction: column;
--flexbox-direction: row-reverse
--flexbox-direction: column-reverse;

## flex properties
-it is for flex container
-justify content : flex-start,flex-end,center,space-evenly,left,right(main axis)
-align-item :  flex-start,flex-end,center,space-evenly,left,right(cross axis)


## css flexbox order 
.box1{
   order2
}
.box2{
   order1
}

## cursor changing property
.container{
   cursor:pointer,zoomin,zoomout;
}

## box shadow
box-shadow : 2px 2px 5px red
            hor ver  spre color


## opacity
--(0-1)
--.div{opacity:0.5}

## pseudo -class concept
.box1:hover{
    background-color: aquamarine;
}


