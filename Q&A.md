Here I want to answer the most common questions _Fantasy Map Generator_ (FMG) users may have. Please feel free to raise a new [issue](https://github.com/Azgaar/Fantasy-Map-Generator/issues) in order to request additional answers.

### I have issues with the Generator, what should I do?
Please try to reproduce the issue on your own. If it's reproducible, please log [an issue](https://github.com/Azgaar/Fantasy-Map-Generator/issues). A lot of issues are caused by browsers, please also try to use incognito mode and/or another browser. I recommend Chrome as the fastest browser in terms of svg rendering.

### The map performance is poor, how can I improve it?
The performance mainly depends on the number of visible elements and visible map area. The optimization strategies are: 
* Toggle off unnecessary layers. Be mindful of the _Relief Icons_ layer in particular – it’s the most resource-demanding one.
* Open the Generator in a separate browser window, make it _much_ smaller (about 900 x 560 pixels) and re-generate the map. Then, zoom in to see the map in detail. It will reduce the rending area and _drastically_ improve the performance.
* When generating maps, set _Points number_ to 10K. Points (cells) number highly affects performance. 
* Toggle off map and element filters.
* Close all irrelevant browser tabs and applications.
* Use a leading edge browser (fresh version on Chrome, Edge or Opera). Firefox is reported to be significantly slower.

### Who owns the maps created?
You. The Generator is licensed under [MIT license](https://github.com/Azgaar/Fantasy-Map-Generator/blob/master/LICENSE) and derivative works such as maps are free of charge. You can sell them or make them available for free.

### My saved map is not working properly. What should I do?
If there is no version conflict, please [raise a defect](https://github.com/Azgaar/Fantasy-Map-Generator/issues/new). If your map is _obsolete_, and it's clearly stated on load, you may either use an [appropriate version](https://github.com/Azgaar/Fantasy-Map-Generator/wiki/Changelog) of the Generator or re-create the map in a current version. There is no way to update it. The tool is under development and version conflicts are inevitable.

### Can I export a created map?
Sure, there are a number of available options: 
* Save as .map: file can be directly loaded to the Generator.
* Save as .svg: save a full map as a scalable vector image. You can open the file in a browser or edit it using a vector graphics editor.
* Save as .png: save the currently displayed map fragment as a raster image. You can edit the file in any raster graphics editor.
* Save map tiles as .zip: split map on .png chunks and save them all as a single .zip file. it allows to save giant raster images once chunks are combined.
* Save as .json: save the map data to be used in GIS software.
* Save to storage: save map data to the browser's default storage location. You should then be able to reload the map. This method is valid but, bear in mind, saving in the .map format is safer since browser storage can be accidentally cleared.

### How can I open a saved .map file?
Open the generator, click on _Load_ and select a .map file. Or just drag and drop the .map file on to the Generator window. The .map extension is an internal Fantasy Map Generator file format.

### Can I manually edit a .map file?
Yes, you can do it using any text editor. However, if you break the formatting the file won't be loading. The common error is that most text editors automatically split embedded svg into separate lines. 

### Can I use the Generator offline?
Yes, you can with some limitations. The easies way is to [install the PWA](Q&A#is-there-a-desktop-version). Make sure you open the App when you have connection so that all required files can be cashed on your machine. After that PWA should work offline.

Another option is to serve the tool locally. Download the [source code](https://github.com/Azgaar/Fantasy-Map-Generator/archive/refs/heads/master.zip) and unzip _all files_ from the downloaded archive. Then you need to run a local web-server, follow [the instructions](Run-FMG-locally). 

Please note that some functions like alternative Fonts or Styles are not available offline.

### Is there a desktop version?
Modern technologies allow any web-application to be turned into a desktop application that support all features of the web app. There are 2 options supported:
* PWA. Chromium-based browsers (Chrome, Edge, Opera, etc.) in Windows will prompt you with a big button 'Install'. Just click on it and confirm the installation. Installed tool will be added to your desktop and opened automatically.
* Electron. Download an archive for your architecture below, unzip and run the executable file or package.<br>
[Windows x64](https://github.com/Azgaar/Fantasy-Map-Generator/releases/download/current/fmg-win32-x64.zip) |
[MacOS arm64](https://github.com/Azgaar/Fantasy-Map-Generator/releases/download/current/fmg-darwin-arm64.zip) |
[Linux arm64](https://github.com/Azgaar/Fantasy-Map-Generator/releases/download/current/fmg-linux-arm64.zip)

Both versions require Internet connection for the first run. Once app data is loaded to the memory, it may work offline. To update the version just clean up the cache (<key>Alt</key> -> Window -> Clean stored data). For some users desktop application can be a bit faster than web application.

The MacOS file _is not signed_, so the system will consider it unsafe and won't allow you to open the unzipped application. If you are confident that the file is safe, you can try the following steps to bypass the Gatekeeper warning:

* Open "Terminal" from the Utilities folder (found within the Applications folder)
* Type the following command and press Enter:
`xattr -rd com.apple.quarantine /path/to/your/downloaded/file`

Replace `/path/to/your/downloaded/file` with the actual path to the downloaded file. You can drag and drop the file into the Terminal window to automatically fill in the path.

After running the command, the quarantine attribute should be removed from the file, and you should be able to open it without issues.

### Which browsers are supported?
The Generator should work in any modern browser except of Safari. The tool is developed using Chrome, so it has the best support. I also try to support the latest Firefox version, but it is reported to have worse performance. Edge 79 and later will also work. Latest Opera and Yandex Browser should work fine as well. Outdated browsers like Internet Explorer are not supported.

### Can I use the Generator on mobile?
You can, but I doubt you will enjoy the experience. The Generator GUI is not suitable for mobile devices and performance is subpar. In general, I would say mobile devices are not supported.

### What about non-English localization?
Localization is planned, but not ready from coding side. Once my part with code support is done, I will inform the community to help me with actual translations. Preparation can take a lot of time as it's not a current priority.

### What does _Azgaar_ mean?
It's my nickname, it has no meaning. The name of the tool is _Azgaar's Fantasy Map generator_, pointing to me as creator. The short form is _FMG_.

### You've mentioned a Medieval Dynasty simulator. What is it?
It's my meta-project. A CK2-style genealogical game focused on genetics. Generally a wedding/dynasty breeding simulator (see the [screenshot](https://i2.wp.com/azgaar.files.wordpress.com/2018/02/screenshot-2018-2-9-dynasty-v0-11.png)). It's in pre-alpha and currently on hold, so no demo is available. 

### How can I help to improve the Generator?
Just use it, log defects and suggest enhancements (please use the [issues](https://github.com/Azgaar/Fantasy-Map-Generator/issues) page for both cases). Share the Generator link within your community! Post on FB, Twitter etc. 

We need a good video-tutorial. Please contact me if you have a video-blog and want to help.

Professional help from coders / UI designers is highly appreciated.

We also accept donations on [Patreon](https://www.patreon.com/azgaar).

### What is the team behind the project?
There is no team, but there is a Community. The tool is created by me, Azgaar. The community is based on our Reddit and Discord servers. Community moderators and people who helped me a lot are EvolvedExperiment, Dopu and Goteguru. Thanks for [contributors](https://github.com/Azgaar/Fantasy-Map-Generator/graphs/contributors) and all our community members.

### Do you accept donations?
Yes, you can support the project on [Patreon](https://www.patreon.com/azgaar). If you don't want to pay monthly, you are able to decline the donation at any moment in time. Other donation platforms are not supported.

### Is there a place where I can discuss the Generator, share created maps and so on?
Yes, we have a dedicated [Discord server](https://discordapp.com/invite/X7E84HU) and [Reddit community](https://www.reddit.com/r/FantasyMapGenerator/). Both have very active and supporting community.

### How can I contact you directly?
Please PM me on Discord or [send me an email](mailto:azgaar.fmg@yandex.com).