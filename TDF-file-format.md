# Text Document Format
`.tdf` files\
Allows easy color formatting in text files.
### Structure
* Headers
* Main document
### Example file
```tdf
#tdf:1.4
#title:Example
#resolution:80x23
#format:%&
#colormap:wool
#background:0
#foreground:F
#main
This is example document!
%3Formatting color %r example.
&8Background color &r example.
```
### Result
![result](https://github.com/user-attachments/assets/edc4fa9c-18ba-47ab-9384-d02cda99344f)
## Headers
Headers start with `#`, and value is given after `:`\
### `#tdf:1.4`
First header is required to be `#tdf`, with TDF version information.
### `#title:<name>`
Defines page title.
### `#resolution:<width>x<height>`
Defines size of document. Example: `#resolution:80x23`
### `#format:<foreground><background>`
Defines special symbols for formatting.\
Example: `#format:%$`, `%` will be used for foreground colors, `$` for background
### `#colormap:[text/wool>]`
Defines used colormap in document(see below for more info about formatting)
### `#background:<char>`
Defines default background color via formatting character, according to colormap (see below)
### `#foreground:<char>`
Same as with `#background`, but for text color.
### `#main`
After that header, main file is starting(required)
# Formatting
Formatting is done with special characters defined at `#format` header, by adding a color-resembling char to special symbol(from colormap), like this: `%e`, `%9`. Note that space after the special character chain is ignored, so writing `text%e text` will leave only `texttext` in result(though, second text will be colored). You should write like this: `text %e text` or `text %etext`, which leaves the space.
## Colormaps
Colormaps are sets of 16 colors, there are 2 colormaps - `wool` and `text`. `wool` is the same as minecraft wool color order in creative menu(white, orange etc), and `text` is more like minecraft text formatting(though, with some changes due to OC palette being different from that of minectaft).\
It is recommended to use `wool` palette, as its more convenient to use.
### wool
["0"]=0xFFFFFF white\
["1"]=0xFFCC33 gold\
["2"]=0xCC66CC magenta\
["3"]=0x6699FF lightblue\
["4"]=0xFFFF33 yellow\
["5"]=0x33CC33 lime\
["6"]=0xFF6699 pink\
["7"]=0x333333 darkgray\
["8"]=0xCCCCCC lightgray\
["9"]=0x336699 cyan\
["A"]=0x9933CC purple\
["B"]=0x333399 darkblue\
["C"]=0x663300 brown\
["D"]=0x336600 darkgreen\
["E"]=0xFF3333 red\
["F"]=0x000000 black 
### text
["0"]=0x000000 black\
["1"]=0x333399 darkblue\
["2"]=0x336600 darkgreen\
["3"]=0x336699 cyan\
["4"]=0x663300 brown\
["5"]=0x9933CC purple\
["6"]=0xFFCC33 gold\
["7"]=0xCCCCCC gray\
["8"]=0x333333 darkgray\
["9"]=0x6699FF blue\
["A"]=0x33CC33 green\
["B"]=0xFF6699 aqua\
["C"]=0xFF0000 red\
["D"]=0xCC66CC magenta\
["E"]=0xFFFF33 yellow\
["F"]=0xFFFFFF white
