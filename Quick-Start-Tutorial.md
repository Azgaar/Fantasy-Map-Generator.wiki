# Quick Start Tutorial

_First published in [Bastion Rolero](http://bastionrolero.blogspot.com.by/2018/05/resena-sobre-el-generador-de-mapas-de.html) in Spanish by Roger Trobanoms_

When we enter the Fantasy Map Generator, it proposes us a map by default. We can alter the configuration accessing to the menu, in the left top, and afterwards generate a map according to this configuration.

The menu is divided in different submenus: _Layout_, _Style_, _Options_ and _Customize_. We will explain them, although we will not go in in all the details in this tutorial.

## Layout
In this menu you can choose the type of layout for the map: Politics, Cultural, Height map or simply the Outline of the continents. Each type has a series of labels or layers that you can turn on or off:
* _Ocean_
* _Landmass_
* _Height_
* _Grid_ (consists of _Cells_, that can be considered as counties or lordships)
* _Overlay_ (hexagonal or square grid, type can be selected in the _Style_ tab)
* _Cultures_ (different from countries)
* _Routes_ (by earth and sea)
* _Rivers_
* _Countries_
* _Borders_ (between countries)
* _Relief_ (icons for mountains, hills, forests and marshes)
* _Labels_ (all types of map text)
* _Burgs_ (towns and cities).

![Screenshot_1](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_1.png)

Each type of presentation has some labels activated and other deactivated by default. We can do the modifications that we want, although I think that the option by default is the optimal one.

## Style
Those with some sensitivity for the fine arts will see that it is easy to configure. You only have to choose the element that you want to modify in Select element (select element). For each element you can define a colour of the palette, a level of opacity, and a filter, that can be _Blur_ or _Shadow_. Besides, you can apply one of the following filters to the map in general: _Grayscale_, _Sepia_, _Dingy_ and _Tint_.

![Screenshot_2](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_2.png)

## Options
You can define a lot of options that will allow you to adapt the map to what you want. If you want a parameter to be random, click to make the lock closed.

The main difference with the others menus is that, in order to see the changes, you have to generate a new map (option 'New Map', at the bottom of the menu), whereas in Layout and Style can do the changes and see them in the same map immediately.

The options that you have in this menu are the following:

* _Map size_: it allows you to indicate the pixels of height and width of the map. By default map tends to fit the screen size

* Map cell density_: defines underlying graph size. Big sizes allow map to be more detailed, but only default size works well with random maps and has good performance

* _Heightmap template_: it allows you to choose the type of heightmap that you want for your map. It can be Volcano, Mountainous Island, Low Island, Continents, Archipelago or Atoll

* _Burgs count_ and _States count_: it allows you to define the number of countries and settlements that you want in the map

* _States disbalance_: it allows you to establish which is the maximum difference of size between countries (with a low value, all the countries will tend to have the same size)

* _Neutral distance_: it is the distance between places considered neutral. With a low value there is a lot of neutral space between countries

* _Precipitation_: the higher the value, greater the number and size of rivers

* _Swampiness_: the higher the value, greater the number of marshes

* _Ocean layers_: choosing more layers makes the ocean to have more visual levels of depth. See the [.gif](https://i0.wp.com/azgaar.files.wordpress.com/2018/07/coast_outline_types.gif)

The options below works immediately after change and controls general parameters:

* _PNG resolution_: set relative size of the downloaded .png image (screenshot). Big size is very detailed but can be slow on loading and opening

* _Zoom extent_: map zooming limits, the default minimum zoom is 1, maximum is 20.

![Screenshot_3](https://i0.wp.com/azgaar.files.wordpress.com/2018/06/quick_start_3_v2.png)

## Customize
This is, of far, the part where can have more work. It is not that difficult, but requires dedication. In the first part of the menu, under the title _Customize_, there are three submenus: _Heightmap_, _Countries_ and _Scale_.

![Screenshot_4](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_4.png)

### Heightmap
If we open the submenu of _Heightmap_ have the following options:

* _Edit_: change the current Heightmap, it has two sub-options: _Clean up_ and _Keep_. Edit mode shows the colour for each cell that marks its altitude above sea level

> General map customization rule is a “Heightmap should come first”. If you started to work with secondary elements like burgs and countries, you can still edit the heightmap selecting Keep option, but with some risk of issues. So the better variant is to select the Clean up option, that will erase all the secondary data and regenerate it on heightmap completion

* _Clear all_: this erases all the heightmap and you will have to draw it from zero. Sincerely, I do not recommend it unless you want to start a map creation from the scratch

* _Complete_: when you finish your height configuration, you have to click here.

Afterwards you have of a series of tools, that add some levels of complexity. We will not describe them one by a because this entrance would turn into a tutorial of 25 pages. As a summary, we will say that when you select the _Edit_, you will see the map in the _Heightmap mode_. Then it will appear a box of tools that allows us to alter the altitude of each one of the cells: give them more or less height respect to the sea level. You can do it one by one, those that cross a line, or by zones, depending on the tool.

![Screenshot_5](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_5.png)

Finally, there are three special tools: an _If_ that allows you to change the height establishing conditions; another that softens all height changes, and another that changes randomly all the altitudes.

For additional info see a [dedicated wiki-page](https://github.com/Azgaar/Fantasy-Map-Generator/wiki/Heightmap-customization).

### Template Editor
Definitively this is a very advanced edition. It allows you to modify the height templates above-mentioned (Volcano, Island, etc.), so that the new map is generated following these instructions. We will not explain that here in this lite tutorial.

![Screenshot_6](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_6.png)

The interesting is that, if you configure a template, you can save it and use it in the future. This way you will not lose the work done.

### Image Converter
Another option of advanced edition. It allows to load an image and turn it into a map. Neither we will go in in this but is well know that it is available, in case you have some map drawn and want to digitize it, or want to re-create a well-known fantasy world.

### Perspective View
It does not seem me especially interesting this option since it does not allow, apparently, export the image with some quality. We can see the map in perspective, but as I already have said does not seem very interesting. Consider it as a concept of the planned 3d preview feature. 

### Countries
When we go in in this submenu a list with all the countries is getting displayed. For each country we have information on its name, capital, number of burgs, number of cells, area and population.

Almost every parameter is editable. In the inferior part of the menu we have the controls that allow us do all a series of changes in which we will not go in in detail.

![Screenshot_7](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_7.png)

Something to take into account is that we can download a list of all countries and related data as a _.csv_ file. The file can be opened in _MS Excel_ or even _Notepad_, you can edit it and then load to a generator to fetch a data.

One more hidden jewel is a Burgs Editor, that is getting opened on clicking on "circled bullet" icon (⦿) for any country. From this screen you can easily edit burg names, re-assign capital, change population and so on.

![Screenshot_10](https://i0.wp.com/azgaar.files.wordpress.com/2018/06/quick_start_10.png)

### Scale
Finally, we can change the unit of measure, the distance by each pixel of the map (2 miles by pixel, for example), the population density and the degree of urbanization of the countries.

![Screenshot_8](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_8.png)

## Export the map
At the bottom of the menu there are the options _New Map_, _Save Map_ and _Load Map_.

You can save the map in the formats _png_ and __svg__. I recommend the last because it weighs less and has a much better quality. It’s a vector format, so it can be losslessly rescaled to any size. To manipulate _svg_ you can use the program _[Inkscape](https://inkscape.org)_, that is completely free.

![Screenshot_9](https://i0.wp.com/azgaar.files.wordpress.com/2018/05/quick_start_9.png)

If you want to go back to edit the map in the future, you can save it in the _map_ format. This way, you can go back to the page, load your _map_ file and continue editing.

You can do the same with the modifications that you have done. As we already commented, you can download the data of the countries in format csv and the heightmap template.