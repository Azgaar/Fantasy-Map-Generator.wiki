*Heightmap customization* is a process of Heightmap creation controlled by user in opposite to a random generation. There are 5 main customization flows available:

* _edit_ the current heightmap
* _draw_ heightmap from the scratch
* apply one of existing heightmap _templates_
* edit or create a new heightmap _template_
* _convert_ image into a heightmap.

I would recommend to set up a template or convert image as a first step and then use paint brushes to fine tune the heightmap.

![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/Menu.png)

![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/Menuedit.png)

To start customization click on the arrow button to open the _Menu_. Open the _Tools_ tab and click on <kbd>Heightmap</kbd>.

Click on:
* the <kbd>Erase</kbd> button to remove everything except the Heightmap and edit the pure heightmap.
* the <kbd>Keep</kbd> button to keep data assigned to every cell and edit only the landmass without changing the coastline.
* the <kbd>Risk</kbd> button to keep all data assigned to every cell and edit the whole Heightmap*.
* the <kbd>Cancel</kbd> button to abort changing the heightmap.

![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/popup.png)

\* Like the button says the <kbd>Risk</kbd> option is risky and can cause some issues. Use this option only if you know what you are doing and save a .map file before using it.

* To draw a map click on <kbd>Paint Brushes</kbd>
* To apply or edit template click on <kbd>Template Editor</kbd>
* To convert image click on <kbd>Image Converter</kbd>
* To see a heightmap preview click on <kbd>Heightmap Preview</kbd>
* To see a semi-3d Heightmap view click on <kbd>Perspective View</kbd>

Once you are satisfied with the Heightmap, click on <kbd>Exit Customization</kbd>. To minimize the failure risk the button activates only where there are at least 200 land cells.

## Paint brushes

![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/brushes.png)

* Radius (top slider) - slider to control Radius for brushes
* Power (bottom slider) - slider to control the intensity of brushes
* Raise ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/raise.png) - increase cell height by power value, drag for continuous usage
* Elevate ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/elevate.png) - drag to gradually increase cell height by power value
* Lower ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/lower.png) - decrease cell height by power value, drag for continuous usage
* Depress ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/depress.png) - drag to gradually decrease cell height
* Align ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/align.png) - fit cell's height to the first tagged cell, drag for continuous usage
* Smooth ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/smooth.png) - smooth cell height, drag the map for continuous usage
* Disrupt ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/disrupt.png) - randomize heights a bit, drag for continuous usage
* Checkbox “_change only land cells_” - this option allows you to prevent you from changing the coastline

### Footer buttons:
* Un-do ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/undo.png) - step back, works only for a Heightmap customization
* Re-do ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/redo.png) - step forward, works only for a Heightmap customization
* Rescaler ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/rescale.png) - slider to rescale all cells
* Condition ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/if.png) - conditional Height rescaler
* Smooth ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/smooth.png) - smooth all heights a bit
* Disrupt ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/disrupt2.png) - randomize all heights a bit
* Clear ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/clear.png) - set all heights to 0

## Template Editor

Please see [template editor](../wiki/Heightmap-template-editor)


## Image Converter

![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/converter.png)

* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/upload.png) - Upload image
    * Here you can upload the image you’d like to convert into a Heightmap.
    * You can upload colored or b/w images.
    * Recommended are b/w images with black beeing ocean
* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/auto.png) - Auto-assign colors based on luminosity
    * This option assigns the colors to heights based on their luminosity.
* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/auto2.png) - Auto-assign colors based on hue
    * This option assigns the colors to heights based on their hue.
* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/reduce.png) - Reduce the number of colors
    * Here you can reduce the number of colors of the image.
    * This obviously reduces the number of heights to assign.
    * The minimal number is 3.

* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/increase.png) - Increase the number of colors
    * Here you can increase the number of colors of the image.
    * This also increases the number of heights to assign.
    * The maximal number is 256.
* ![](https://github.com/Kamau97/storage/blob/master/Azgaar's/heightmap/complete.png) - Complete the assignment
    * This completes the assignment of colors.
    * All not assigned colors will be considered an ocean.

You also can assign the colors by hand.
To do so click on a color and then select a height by clicking on the bar above.