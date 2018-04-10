*Heightmap customization* is a process of a Heightmap creation controlled by user in opposite to a random generation. There are 4 main customization flows available: 

* _draw_ heightmap from scratch
* apply existing _heightmap template_
* create new _heightmap template_
* _convert_ image into a heightmap.

 I would recommend to set up a template or convert image as a first step and then use _free draw_ tools to fine tune a Heightmap.

To start customization click on the arrow button to open the Options. Open _Customize_ tab and click on <kbd>Heightmap</kbd>. Click on <kbd>Clear all</kbd> button to remove the existing map and generate a new Voronoi diagram or <kbd>Roll back</kbd> to degrade a completed map (even a loaded one) to a heightmap.

* To _draw_ a map click on <kbd>Paint Brushes</kbd>
* To apply or edit template click on <kbd>Template Editor</kbd>
* To convert image click on <kbd>Image Converter</kbd>
* To see a semi-3d heightmap view click on <kbd>Perspective View</kbd>

Once you are satisfied with the Heightmap, click on <kbd>Complete</kbd>. To minimize the failure risk the button activates only where there are at least some land cells.

## Paint brushes

* Brush height (H; left slider) - slider to control Height value for brushes below
* Brush radius (R; right slider) - slider to control Radius for non-feature brushes
* Hill <kbd>H</kbd> - a round blob, drag the map for continuous placement
* Pit <kbd>P</kbd> - a round depression, drag the map for continuous placement
* Range <kbd>R</kbd> - an elongated blob, click once to set a start point, the second click to place a Range
* Trough <kbd>T</kbd> - an elongated depression, click once to set a start point, the second click to place a Trough
* Elevate <kbd>↥</kbd> - increase cell height, drag the map for continuous usage
* Depress <kbd>↧</kbd> - decrease cell height, drag the map for continuous usage
* Align <kbd>=</kbd> - fit cell's height to the first tagged cell, drag the map for continuous usage
* Smooth <kbd>~</kbd> - smooth cell height, drag the map for continuous usage

### Footer buttons:
* Un-do <kbd>↺</kbd> - step back, works only for a Heightmap customization
* Re-do <kbd>↻</kbd> - step forward, works only for a Heightmap customization
* Rescaler <kbd>⇄</kbd> - slider to rescale all cells
* Condition <kbd>_if_</kbd> - conditional Height rescaler
* Discrupt <kbd>෴</kbd> - randomize all heights a bit
* Smooth <kbd>~</kbd> - smooth all heights
* Clear <kbd>⌫</kbd> - clear the map

## Template Editor

Description is not ready. To be updated...


## Image Converter

Description is not ready. To be updated...