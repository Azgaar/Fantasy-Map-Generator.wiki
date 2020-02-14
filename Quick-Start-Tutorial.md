_The tutorial is for version 1.1_

![FMG Loading Screen](https://cdn.discordapp.com/attachments/587406457725779968/629674550791110656/loading.png)

## Introduction
_Fantasy Map Generator_ is a tool that creates highly customizable fantasy worlds for you. It runs in a browser and does not require any software installation. It’s free and you can use created maps for any purposes including commercial. You can also download a desktop version and run in without Internet connection available.

The tool generates a new fantasy map on opening. The map is auto-generated, but it doesn’t mean that you cannot control the generation. To open the controls click on the arrow button at the top left corner of the screen or press <kbd>Tab</kbd>. You can either change the generation parameters and generate a new map, or edit the current map. You can also create a new map from scratch using paint brushes.

![Menu button](https://cdn.discordapp.com/attachments/587406457725779968/615924098090008577/v1_2.png)

## Moving around
The map is generated fully zoomed out. Double click on the map to zoom into the clicked area. Double click again to zoom in even more. The maximum zoom level is 20x, but it can be increased in the options. To zoom out hold <kbd>Shift</kbd> and double click. Click and drag to move around the enlarged area.  

The same operations can be performed using keyboard. Press <kbd>+</kbd> to zoom in, <kbd>-</kbd> to zoom out. Use <kbd>1</kbd>-<kbd>9</kbd> number keys to set an exact zoom level. Press <kbd>0</kbd> to reset zoom to default. Use arrows keys to move around.

## Map layers
By default the map shows the world’s political situation, but it’s not the only available preset. Open the first tab of the menu – _Layers_ – to change the preset. _Preset_ is a set of layers to be toggled on. There are number of presets available by default: political, cultural, religions, provinces and biomes map, heightmap, places of interest and the pure landmass view. You can either select one of the presets or use buttons below to display or hide a particular label.

![Map presets and layers](https://cdn.discordapp.com/attachments/587406457725779968/629674129754423307/layers.png)

To make it simple each layer has a shortcut assigned. Hover the mouse over the layer button to see a tooltip showing what the button does and which key is assigned to it. Check out [the Hotkeys](https://github.com/Azgaar/Fantasy-Map-Generator/wiki/Hotkeys) wiki-page to get a full list of shortcuts. Click on the plus button next to the presets list to save the current layers as a custom preset. On Generator reload the map preset will be defaulted to the the previously selected one.

Some layers may not be visible if a upper (top) layer is toggled on. You can drag the layer button to change the layer's order.

## Styling and filters
There are cases when you may want to see several full map-covering layers simultaneously. The only way you can do it is to make the upper layer partially transparent. Open the _Style_ and choose the required layer from the _Select element_ drop-down list and change the opacity slider. Note that this may not work if clipping is enabled.

The same approach is used for styling all map elements. For example if you want to change the color of state borders, select _Borders_ element, then border group (type) and click on the color box to set a new color. Here you can also change border stroke width, its style and apply a visual filter. Different map elements have different styling controls. To restore the default style to all elements click on the counter-clockwise arrow next to the elements list.

![Styling borders](https://cdn.discordapp.com/attachments/587406457725779968/629674202240122890/style.png)

The _Toggle global filters_ section below allows to apply a color filter to the whole map.

## Performance tips
Some users report performance issues on map dragging and zooming. These are number of tips that will allow you to avoid problems with performance.
* Toggle off layers you are not working on. Especially take care of the _Relief Icons_ layer – it’s the most resource-demanding one.
* If you have a wide screen, open the Generator in a separate browser window, make it _much_ smaller (about 900 x 560 pixels) and re-generate the map. Then zoom in to see the map in detail. It will reduce the rending area and drastically improve the performance.
* Generate maps with _Points number_ = 10K. Points (cells) number highly affects performance. 
* Toggle off map and element filters.
* Close all irrelevant browser tabs and applications.
* Use the top-edge browser. As for now the best performance is observed in _Chrome_. _Firefox_ is also pretty fast, but there are some minor UI issues specific to this browser. Other browsers may not be supported.

## Saving the map
If you like the current map you probably want to save it for a later use. There are 5 saving options:
* _Save as .map_. It is an internal file format that stores all the map data including your manual changes. The file can be directly into the Generator and is used to proceed with the map creation. It's highly recommend to save the map you are working on at least every 30 minutes. 
* _Save as .png_. It makes a screenshot of the currently displayed map fragment. Just an image and nothing more. The png resolution can be set in the _Options_ tab. By default it is 5x of the map size. The file can be opened and edited in any image editor.
* _Save as .svg_. It is a vector image that can be rescaled to any size without quality loss. The Generator naturally renders maps in svg and hence saving as svg is faster than saving as png. To just open and view a saved file it's recommended to use your browser, not a vector images editor. To edit the file you need special software – the most common variants are _Inkscape_ (free) and _Illustrator_ (proprietary).
* _Save as .json_. It allows to export map data in format used in GIS software.
* _Save to storage_. Allows to save the map to the browser storage. Then it can be loaded as a fully-functional map. Press <kbd>F6</kbd> for a quick save and <kbd>F9</kbd> for a quick load.

![Saving options](https://media.discordapp.net/attachments/587406457725779968/620225213682024452/saving_options.png)

Please note file saving uses popups, so please allow browser to show popups for the site and ensure they are not blocked by your _adBlocker_, if you use one. Please don’t worry, there are no ads on the site. The file is getting saved to the browser's default Downloads folder. Press <kbd>Ctrl</kbd> + <kbd>J</kbd> to open the browser's downloads journal (in Chrome and Firefox).

## Generation and UI settings
Let’s move to the settings overview. Open the Menu and click on the _Options_ tab. There are multiple options split into 2 categories. Map generation options require a new map to be applied. Generator settings are getting applied immediately on change.

![Options](https://cdn.discordapp.com/attachments/587406457725779968/615924109318029322/v1_5.png)

* _Map size_: the size of the map canvas. By default the map size is the browser window's size, but it can be changed to any value. The button on the right expands the size back to the window size. Please note that there is no way to change the map size after the generation.
* _Map seed_: a number defining random values generation. If options and map size are the same, two maps generated with the same seed will be exactly the same. Obviously, the map seed cannot store user’s changes, so please don’t use the seed number as a save function. The small button next to the seed allows to browse through generated seeds and restore previous maps. 
* _Points number_: the number of generated points and cells. The more points are generated, the more detailed is map. Points number highly affects performance, so the only recommended value is 10K.
* _Map name_: the name of the map or the world. It's getting added to the names of downloaded files. Click on button with arrows to re-generate the name.
* _Map template_: the set of rules to be applied on heightmap generation. Basically a type of the landmass: high island, continents, archipelago etc. You can create your own template or change the existing in the _Template Editor_ (part of the _Heightmap Editor_ tools).
* _Cultures number_: the number of cultures to be generated. Cultures can be edited via the _Cultures Editor_.
* _Cultures set_: a set of cultures to be used for map generation. Can be a list of real-world based or fantasy cultures.
* _States number_: the number of countries/states to be generated. States can be edited via the _States Editor_.
* _Provinces ratio_: the percentage of burgs that will form their own province. Provinces are sub-units of states and can be edited via the _Provinces Editor_.
* _Size variety_:  defines how much states area should be different. The lower value, the more uniform state areas are.
* _Growth rate_: defines how far states and cultures will expand into neutral lands on generation. The lower value you have, the more lands will stay politically neutral.
* _Towns number_: the number of towns to be generated. Towns are non-capital settled areas (_burgs_). If there is not enough suitable space to put a requested number of towns, the Generator will place only a limited number of towns.
* _Religions number_: the number of religions to be generated. Controls only the number of organized religions cults as in any case each culture will have its own traditional (folk) religion. Religions can be edited via the _Religions Editor_.

Generator settings:
* _Onload behavior_: define what should be done when Generator is opened: a new map generated or a previously saved map is auto-opened.
* _Interface size_: size of the control panes. If the GUI size is too small, please also check out browser's zoom level (<kbd>Ctrl +</kbd>, <kbd>Ctrl -</kbd>).
* _Tooltip size_: size of the tooltips displayed at the bottom of the screen.
* _Transparency_: opacity of the control panes.
* _PNG resolution_: relative size of the png image saved. 1 means the downloaded image will have the same resolution as map size, 2 – 2x the size and so on. PNG resolution highly affects saving performance.
* _Zoom extent_: minimal and maximal zoom levels. Click on the button on the right to restore the default values.

There is also the _Reset to defaults_ button. The button cancels all user changes and refreshes the page.

## Climate configuration
Click on _Configure World_ to set up map position on a globe and climate. Toggle biomes, precipitation or temperature layers on to see how configuration changes affect the map. 
![World Configurator](https://cdn.discordapp.com/attachments/587406457725779968/615924111243476992/v1_6.png)

The Globe on the right shows relative position of the map as a brighter area. The map position is calculated based on two inputs: _Map size_ and _Latitudes_. The North is always on the top, the West is on the left and so on. Map size defines a relative size of the map to the whole world. With 100% size the generated map will cover all the world; with 50% - half of the world and so on. If the size is not 100%, the map can be shifted towards North or South. The shift is controlled by the _Latitudes_ input. With Latitudes equal to 0 the map North edge will be at the North pole, with 100 - South edge will be on the South pole, with 50 - the world equator will lie through the center of the map.

The map latitudes affects the temperature gradient and winds applied to the map. You can change the temperature on Equator and Poles and it will be re-calculated based on map position on a globe. To change winds use the arrows on the right. Please note that wind is also latitude-dependent.

The _precipitation_ value defines how much vapor clouds can bring and spread across the map. The bigger the precipitation value, the greater number of rivers and fewer deserts you get. With zero precipitation the entire world will be an unlivable desert.

## Heightmap editing
If you don’t like the heightmap generated automatically, you may edit it or even create a new one from the scratch. Open the _Tools_ tab in the menu and click on _Heightmap_. Now you need to select an edit mode. All secondary data (rivers, burgs, states, markers and so on) depend on the heightmap, so changing the height manually will break the default generation logic. The best practice here is to use the _Erase_ mode, create the heightmap you want and let the system to re-generate the secondary data. It will remove all the changes made for burgs rivers and so on, but it will guarantee the smooth generation.

![Heightmap Editor](https://cdn.discordapp.com/attachments/587406457725779968/615924111889399816/v1_7.png)

If you want to perform just a minor change, select the _Keep_ mode. You won’t be able to change the coastline, but all the data, including manually placed relief icons and rivers, will be kept as it is. So it’s more like a visual change without changing the underlying data.

If you have done some changes and still need to amend the coastline, you may use the _Risk_ mode. As the title says, it’s not safe and can cause some issues. So please use this mode only if you really need to.

Heightmap editing process has multiple build-in tools. These tools won’t be covered in this tutorial, just note that they allow you to use brushes to "paint" the map, to edit and apply heightmap template and to convert any image into a heightmap.

![Paint Brushes](https://azgaar.files.wordpress.com/2019/06/9.-paint-brushes.png)

## Customization tools
The Heightmap Editor tools are not the only available ones. From the same _Tools_  tab you can also open Biomes, States, Provinces, Diplomacy, Cultures, Namesbase, Zones, Religions, Burgs, Units and Notes editors. All these Editors work in a different way and won’t be covered in this tutorial.

The same tab contains tools to re-generate map elements. If, for example, you have added and moved some burgs, the burgs won’t be connected with roads anymore. You can click on initiate routes regeneration to get them connected. You can also re-calculate State Labels positions, relief icons, population, rivers, burgs and states.

The next _Tools_ section allows adding elements like burgs, labels, rivers, routes and markers. Select the tool and then click on the map to add an object. Hold <kbd>Shift</kbd> and click multiple times to add several objects.

The last section, which is collapsed by default, provides some info about the map cell your cursor is over.

## Editing map elements (labels, rivers, roads etc.)
Individual map elements such as rivers, routes, relief icons, labels, markers, burgs and labels can be edited on mouse click. The editor screen that is opened is different for each element and it’s also out of this tutorial's coverage.
 
![Label Editor](https://cdn.discordapp.com/attachments/587406457725779968/615924116184104960/v1_8.png)

## Points of contact
That was a brief overview of the main Generator elements and approaches. It’s not full by any meaning and just serves as a starting point. You can always find more details and help on our supportive [Discord server]( https://discordapp.com/invite/X7E84HU) and [Reddit community]( https://www.reddit.com/r/FantasyMapGenerator/).