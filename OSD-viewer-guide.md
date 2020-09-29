This document is a work in progress. It's actively changed by developers of openseadragon-viewer. The purpose of this document is to summarize the concepts that might not be straight forward in the code or the whole process of processing images. You can find more information in the following links:

- [RBK image processing wiki](https://github.com/informatics-isi-edu/rbk-project/wiki/Image-Processing)

## Terminology

- CZI: a single file from the Zeiss microscope vendor (Carl Zeiss Image format). openseadragon doesn't directly work with this type of file.
- DZI: Deep Zoom Image format is the format that openseadragon understands using the `imageProperties.xml` file. The CZI files are converted to DZI so openseadragon can process them.
- TIFF dialect: just a specific "profile" of TIFF that the IIIF server understands. At runtime, IIIF reads TIFFs and recomputes outputs based on its own rest API.

## Pipeline
In the legacy code,
- We get the CZI or other vendor files.
- We convert the files to DZI files and store them in the apache server.
- opeseadragon uses the DZI file to display the image.

In the new pipeline,
- We get the CZI or other vendor files.
- We convert the files to TIFF dialect and store it in apache or hatrac server.
- openseadragon uses IIIF image server to display the image.

## How DZI images work

source: [Microsoft DZI format overview](https://docs.microsoft.com/en-us/previous-versions/windows/silverlight/dotnet-windows-silverlight/cc645077(v=vs.95)?redirectedfrom=MSDN), [OSD DZI wiki page](https://github.com/openseadragon/openseadragon/wiki/The-DZI-File-Format)

Single large images in Deep Zoom are represented by a tiled image pyramid. This allows the Deep Zoom rendering engine to grab only that bit of data that is necessary for a particular view of an image. If an image is being viewed zoomed out very far, then a small thumbnail is all that’s needed to show the image on the screen.

However, if the user is zoomed in to a specific area of a large image, then only those tiles needed to show the specific areas are downloaded. This can lead to very large bandwidth savings because often only some aspects of a large image are interesting to the user. The illustration below shows what the image pyramid looks like conceptually. An image is stored as a tiled image pyramid. At each level of the pyramid, the image is scaled down by 4 (a factor of 2 in each dimension). Also, the image is tiled up into 256x256 tiles.

If, for example, you were zoomed in to see only the highlighted middle part of the image, Deep Zoom only loads the highlighted tiles, instead of the entire 1024x1024 image.

### Tile Pyramid
When creating a DZI image, you specify a size, format, and overlap. The conversion tool then goes through the image, breaking it into tiles. It starts with the full resolution image and starts creating tiles from the upper left corner, with the first tile being 0_0, the next in the top row being 1_0, etc. The first tile on the next row is 0_1, etc. This becomes the highest-numbered layer.

The tool then scales the image down to half width, rounding odd-sized image sizes up, and runs through and tiles it again, using the same numbering system. This becomes the next level.

The tool continues scaling down by half and outputting new levels until the image is down to approximately 1px wide. This is the lowest level, and it's designated level 0. The next level above it is level 1, etc.

### How deriva platform support DZI

The DZI images generated from the original CZI are organized in a folder structure that reflects the tile level, x, and y. The following is how each tile image is organized:

```
<server>/<path-to-dzi-xml-file>/<level>/<x>_<y>.jpg
```

So, the OSD viewer code is using the `getTileUrl` API of OSD to construct the URL.

## How IIIF images work

source: [IIIF API](https://iiif.io/api/image/3.0/)

The International Image Interoperability Framework (IIIF, pronounced “Triple-Eye-Eff”) Image API specifies a web service that returns an image in response to a standard HTTP or HTTPS request. The URI can specify the region, size, rotation, quality characteristics, and format of the requested image. A URI can also be constructed to request basic technical information about the image to support client applications.

### Image request

This request will return the image using the following format:

```
{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}
```

Please refer to [this doc](https://iiif.io/api/image/3.0/#4-image-requests) for more information about the parameters.


### Image information request

This request will return some metadata about the image. The URI for requesting image information is using the following URI template:

```
{scheme}://{server}{/prefix}/{identifier}/info.json
```

For example:
```
https://dev.rebuildingakidney.org/iiif/2/https%3A%2F%2Fimaging-dev.gudmap.org%2Fcompression%2F16-2GHG%2F70%2F1024%2Fome_tiff%2F20160608-hKD15wWT_-CDL-0-01-000-s0-z0-c0.ome.tif/info.json
```

### How OSD viewer supports IIIF

OSD viewer passes the "Image information request URL" (the one with `info.json`) to OSD. Then OSD creates a URL to get the actual tiles based on the displayed region and zoom level. The following is an example of URL that OSD generated:

```
https://deriva-imaging.isi.edu:8183/iiif/2/https%3A%2F%2Fimaging-dev.gudmap.org%2Fcompression%2F16-2GHG%2F50%2F1024%2Fome_tiff%2F20160608-hKD15wWT_-CDL-0-01-000-s0-z0-c1.ome.tif/0,0,32768,32768/1024,/0/default.jpg
```

- `scheme`, `server`, `prefix`, and `identifier` are all based on the given `info.json`
- `0,0,32768,32768` specifies the visible region (_x, y, w, h_).
- `1024,` is the requested size. It's determined by OSD based on the zoom level. _w,_ format is used to only specify the width of the extracted region. The extracted region should be scaled so that the width of the returned image is exactly equal to w. The value of w must not be greater than the width of the extracted region.

## Channel filter and color

In this section, we're going to explain some of the terms that should be known by developers. 

- HSL: HSL stands for hue, saturation, and lightness. It's an alternative way of storing colors to "RGB" (red, green, blue), where
  - Hue: is a degree on the color wheel from 0 to 360. 0 is red, 120 is green, 240 is blue.
  - Saturation: a percentage value; 0% means a shade of gray and 100% is the full color.
  - Lightness: a percentage; 0% is black, 100% is white. You shouldn't confuse this with the brightness. Brightness is used in HSB format, where the saturation definition is a bit different from the definition in HSL. Please refer to [this Wikipedia page](https://en.wikipedia.org/wiki/HSL_and_HSV) for more information.

As you can see, the Hue is what can be generally conceived as the "color", where the other attributes will just change the density or colorfulness of the color. So in the channel code, we convert the given "RGB" color into "HSL" and only use the H part of it. The SL part should already be reflected in the given grayscale image and doesn't require an extra filter.

## vector-effect
It is a SVG style property which defines how object are drawn. `vector-effect:non-scaling-stroke` is used when we want the objects to be drawn according to the host coordinate system, i.e. stroke-width of the object is not affected by transformations like zoom in and zoom out.

Annotation Thickness Implementation

While reading a file for each object check if it has a vector-effect property of not. If it does then no changes are made. If it does not then then add `vector-effect: non-scaling-stroke`, which allows the components of the SVG to be displayed according to the screen (i.e. monitor) display. This is to make sure that small line eg 1px, are visible even if the image is large.

While writing an output SVG this property is not added. We are not even adding `vector-effect: none`, because that would lead to our own software displaying it with that property. This allows 3rd party softwares to handle the above mentioned scenario on their own.
