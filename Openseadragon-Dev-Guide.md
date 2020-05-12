# Developer Guide

This is a guide for people who develop Openseadragon-viewer app. It follows the [Chaise style guide](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/style-guide.md).

## Table of Contents
- [Overview](#overview)
- [Old Version](#old-version)
- [New Version](#new-version)
  * [General](#general)
  * [Test Cases](#test-cases)

## Overview
OSD viewer app has two main components:
1. [Viewer app](https://github.com/informatics-isi-edu/chaise/tree/master/viewer) - the container app
2. [Openseadragon viewer](https://github.com/informatics-isi-edu/openseadragon-viewer) - the view which shows the image/scene.
The Viewer app has the toolbar/actions and the left panel for the annotations to be displayed.(given there are annotations)
The openseadragon viewer controls the actual values of the actions and showcase them.

## Old Version
The old version of openseadragon-viewer used the file [mview.html](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/mview.html) as the html file and [osd.viewer_multi.js](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/js/osd.viewer_multi.js) for initial load of openseadragon.

##Test cases
For openseadragon viewer, here is the link for the [regression tests]( https://github.com/informatics-isi-edu/chaise/wiki/Viewer-regression-tests).

