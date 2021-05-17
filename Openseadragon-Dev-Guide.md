# Developer Guide

This is a guide for people who develop Openseadragon-viewer app.

## Overview
OSD viewer app has two main components:
1. [Viewer app](https://github.com/informatics-isi-edu/chaise/tree/master/viewer) - the container app
2. [Openseadragon viewer](https://github.com/informatics-isi-edu/openseadragon-viewer) - the view which shows the image/scene.
The Viewer app has the toolbar/actions and the left panel for the annotations to be displayed (given there are annotations.)
The openseadragon viewer controls the actual values of the actions and showcases them.

## Old Version
The old version of openseadragon-viewer has been moved into it's own `old_viewer` folder, which uses the file [mview.html](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/old_viewer/mview.html) as the html file and [osd.viewer_multi.js](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/old_viewer/osd.viewer_multi.js) for initial load of openseadragon.

## New Version
### General
The openseadragon viewer entry point is `mview.html`. The data is rendered via javascript.
- The [`app.js`](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/js/app.js) initializes the `toolbar` and `viewer`. 
- The [`config.js`](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/js/config.js) provides all the config to be used by the utils folder.
### Communication
The viewer app in chaise and the osd viewer app communicate by posting messages with a `type`. 

From one app, we send the data :
```javascript
 window.parent.postMessage({messageType: type, content: data}, window.location.origin);
```
and add a listener in the other one : 
```javascript
 window.addEventListener('message', function_to_handle_message);
```

### Communication b/w different components

`dispatchEvent` function is used throughout the viewer app to pass message between different components. This function normally has 2 parameters:
1. type: this determines which function to call
2. data: the data which is passed along with the function being called

Eg.
```
dispatchEvent("toggleDrawingTool", data)
```

[This](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/e346e10d4d6d992c86fa146bf1c1b63263f8b48e/js/viewer/viewer.js#L478) function call is used to toggle the drawing toolbar in OSD viewer. The data here has a value stroke which determines the color of the new annotation that will be drawn.
 
### [Viewer folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer)
`viewer.js` contains most of the functionalities of OSD viewer. It will,
  - load the images based on the file type of image i.e. `czi`, `tiff`, `jpg` etc.
  - set up the initial values of each channel for the scene ([channel folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer/channel) is used)
  - fix position of the annotation in the scene ([annotations folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer/annotation) is used to create the svg overlay)
  - osd specific actions like zoom in, zoom out, screenshot etc.

### How Channels work

While initializing the viewer app, the `loadImages` function is called which loads the image as well as the channel information. 
  - For `dzi` images: creates a `tileSource` object based on properties of `ImageProperties.xml`. Some properties are also used for modifying the channel and scale.
  - For `iiif` images:  creates a `tileSource` by using the URL.
  - For other images: crease a `tileSource` by specifying the type and using the URL.

When creating a new channel `tileSource` is passed as one of the parameters to the function. It is used to define the channel properties like  `name`, `rgb` and `opacity`. Based on the value of `rgb` the `hue` is set. If `rgb` is not defined then `name` is used to define it. Therefore it is necessary to have the proper `name` (channel name) passed through `ImageProperties.xml` or it could cause issues with the `hue`, issue like `hue` being un-defined and therefore not being displayed. The default value of `gamma` is set to 0.875, but it is changed if `name` is present in the list of channels that we are currently handling:
1. `Red`: Rhodamine, RFP, Alexa Fluor 555, Alexa Fluor 594, tdTomato, Alexa Fluor 633, Alexa Fluor 647
2. `green`: FITC, Alexa 488, EGFP, Alexa Fluor 488
3. `blue`: DAPI

After all the channels are populated, the `updateChannelList` event is called which updates the channel values in `toolbar.controler.js`. The toolbar creates the UI for showing the channels in the OSD, which includes the UI (sliders) for controlling the different parameters of the Channel like hue, contrast etc. When the slider is used to change one of these values, `changeOsdItemChannelSetting` event is fired which causes the values stored in the viewer to change and resetting the filter values.

Once the channel objects are created, these are passed to `setItemChannel` which converts the channel data into filter data that is needed by `OpenSeadragonFiltering` (It the library responsible for handling these channels).

When the `hue` (or any of the properties) is changed, a message is passed from the `channel-item` to the viewer app with the updated values of the channel's property. The `setItemChannel` is called to update these values in the viewer and the properties are set again with the new values.


#### Property Description for ImageProperties.xml

This is what an `ImageProperties.xml` for a channel looks like.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<IMAGE_PROPERTIES
    width="70004"
    height="22244"
    meterScaleInPixels="3083629.230769"
    numTiles="8076"
    numImages="1"
    version="2.0"
    tileWidth="512"
    tileHeight="512"
    levelScale="2"
    minLevel="0"
    maxLevel="5"
    channelName="Alexa Fluor 647"
    channelDefaultAlpha="1.000000"
    channelDefaultRGB="0.000000 0.000000 1.000000" 
    minValue="0.0"
    maxValue="1.0"
    data="/var/www/html/data/Immunofluorescence/2018/474b444175caa8f2f6ae7d81fc80f35d/AF647"
/>
```

1. `width`: it is passed to the channel, & it defines the width for the image in viewport coordinates for OSD
2. `height`: it is passed to the channel, & it defines the height for the image in viewport coordinates for OSD
3. `meterScaleInPixels`: used to define the viewer meterScaleInPixels value
4. `channelDefaultAlpha` -> `channelAlpha` = the opacity of the channel
5. `channelDefaultRGB` -> `channelRGB` = the rgb value of the channel
6. `getTileUrl`: this function makes sure that the OSD views the tilesource object passed to the function as a custom tileSourse.
7. `maxLevel`: this value is used by buildTileSource to override the getLevelScale of OSD.
8. `format`: used in getTileUrl

##### NOTE:
- `tileWidth` & `tileHeight` when commented out cause an error, so this means that they are used, whereas commenting `dir`/`data`, `minValue`, `maxValue` out, did not cause any error. More research needs to be done to find out how tileWidth & tileHeight are being used by the `OSD`.

- `data` is the location based on the file system on the server and it's not used by OSD viewer. OSD viewer assumes that the images are stored in the same folder as the `ImageProperties.xml` file. So if the given path for `ImageProperties.xml` is `/some/path/to/ImageProperties.xml`, we're going to look fro the images under `/some/path/to/` folder.

#### How channel filters are applied

OSD viewer uses [OpenSeadragonFiltering](https://github.com/usnistgov/OpenSeadragonFiltering) third-party library for applying filters. These are the available filters in this library:
- Brightness (used): Shifts the intensity of the pixels by the specified adjustment (between -255 and 255). Adds the given number to the RGB color value of each pixel.
- Contrast (used): Multiply the RGB color value of each pixel with the given number.
- Convolution: Apply a [convolution kernel](https://en.wikipedia.org/wiki/Kernel_%28image_processing%29#Convolution).
- Gamma (used): Please refer to [this wiki page for more info](https://en.wikipedia.org/wiki/Gamma_correction#Explanation).
- Greyscale: Turns the image into a greyscale by using the average value of Red, Green, and Blue for all of them.
- Hue (used): Changes the Hue angle of each pixel.
- Invert: Inverse the R, G, and B values (255 - value).
- Morphological operations: Erosion and dilation over a square kernel are supported by the generic [morphological operation](https://en.wikipedia.org/wiki/Mathematical_morphology) filter.
  - [Erosion](https://en.wikipedia.org/wiki/Erosion_%28morphology%29): The erosion operation usually uses a structuring element for probing and reducing the shapes contained in the input image.
  - [Dilation](https://en.wikipedia.org/wiki/Dilation_%28morphology%29): The dilation operation usually uses a structuring element for probing and expanding the shapes contained in the input image.
- Thresholding: Set all pixels equal or above the specified threshold to white and the others to black. For colored images, the average of the 3 channels is compared to the threshold. The specified threshold must be between 0 and 255.

### Toolbar
The toolbar folder handles:
1. Channel list - ChanneList and channelItem are used to render and handle functions of different sets of channels for the scene.
2. (_deprecated_) Annotationlist and annotationItem are used to render the annotation overlay on the scene


## Test cases
For openseadragon viewer, here is the link for the [regression tests]( https://github.com/informatics-isi-edu/chaise/wiki/Viewer-regression-tests).