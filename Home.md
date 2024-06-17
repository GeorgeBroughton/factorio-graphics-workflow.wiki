Welcome to the factorio-graphics-workflow wiki!

This is going to be very disorderly for now.

[sprites]()
[dirt layers]()
[rust layers]()
[scripting layers]()

## Graphics Workflow
This document is incomplete.

### 0. Create your sprite's basic shape
---
 - Open [Inkscape](https://inkscape.org/)
 - Create a vector image using the grid. Opt for flat textures etc. We'll add layering later to make this look more natural, rusty and dirty etc. No shading in this step either. It's just nicer to work with than the vector tools in GIMP.
 - Anything that is supposed to pop and appear above another part of your sprite, make a separate later.
 - Any text or other graphics you wish to apply like symbols or logos, add in this stage.
 - Save object layers separately as PNG files. Keep the SVG files for later edits though.

### 1. Create a rust texture
---
 - Open [GIMP](https://www.gimp.org/)
   > Make an image of size:  
   > `128x128` for a `1x1` tile object  
   > `256x256` for a `2x2` tile object  
   > `384x384` for a `3x3` tile object  
 - Create a brown layer. Preferably a very light brown because this will affect the mapping later on in the compositing stage
 - Create a white layer
   - On that white layer:
     - Run `Filters` -> `Render` -> `Noise` -> `Solid Noise`
       - Increase the `X` and `Y` size to affect how many clusters of peaks and valleys there are
       - Increase `detail` to affect how rough the rust texture looks
     - Run `Filters` -> `Render` -> `Noise` -> `Difference Clouds` about 10 times to affect the topology of the pattern, like how many levels there are to the rust depth
     - Run `Filters` -> `Noise` -> `HSV Noise`
       - Turn all of the parameters to `0` other than `value`, which you probably want around `0.2` to `0.5` to add roughness to the rust
     - Run `Colors` -> `Curves` and put a whole bunch of big waves in it to adjust how much definition the different levels in the rust pattern have. Preferably have the points on the graph trend upwards.
     - Change the layer mode to `Soft light`. Now you will see the white rust patterning texture start to shade the brown layer. It probably looks alright as-is depending on your settings but we can do better
 - On the brown layer:
   - Run `Filters` -> `Map` -> `Bump Map`
     - Set the aux input to the black & white layer
     - Set the depth, azimuth, elevation etc to affect how deep the rust pitting looks
 - Move back to the white layer
   - Go to `Color` -> `Levels`
     - Adjust the output levels to taste to affect how deep it looks
     - Adjust the center point of the input levels to adjust the darkness of the texture
 - Save the texture as a PNG file

### 2. Create a dirt texture
---
 // add stuff here  
 // this one's a bit weird because it requires you to edge detect the object and then smudge lines from the edges somewhat. Once i've got something reproducible to share, it'll go here.

### 3. 
---

// add more stuff here

### 4. 
---

// add more stuff here

### 5. Compositing
---
![image](images/allcomingtogether.png)
 - Layer the components you saved from inkscape in GIMP in a separate image
 - Create a layer group
 - Place the rust layer inside the group
 - Create another white layer similar to above, but just run solid noise