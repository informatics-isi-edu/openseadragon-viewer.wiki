# Developer Guide

This is a guide for people who develop Openseadragon-viewer app.

## Table of Contents
- [Overview](#overview)
- [Old Version](#old-version)
- [New Version](#new-version)
  * [General](#general)
  * [Communication](#communication)
  * [Viewer Folder](#viewer-folder)
  * [Toolbar](#toolbar)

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
 
### [Viewer folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer)
`viewer.js` contains most of the functionalities of OSD viewer. It will,
  - load the images based on the file type of image i.e. `czi`, `tiff`, `jpg` etc.
  - set up the initial values of each channel for the scene ([channel folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer/channel) is used)
  - fix position of the annotation in the scene ([annotations folder](https://github.com/informatics-isi-edu/openseadragon-viewer/tree/master/js/viewer/annotation) is used to create the svg overlay)
  - osd specific actions like zoom in, zoom out, screenshot etc.

#### Annotation
 TODO

#### Channel
 TODO


### Toolbar
The toolbar folder handles:
1. Channel list - ChanneList and channelItem are used to render and handle functions of different sets of channels for the scene.
2. (_deprecated_) Annotationlist and annotationItem are used to render the annotation overlay on the scene


## Test cases
For openseadragon viewer, here is the link for the [regression tests]( https://github.com/informatics-isi-edu/chaise/wiki/Viewer-regression-tests).