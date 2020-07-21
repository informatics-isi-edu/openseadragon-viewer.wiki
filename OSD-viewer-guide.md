This document is a work in progress. It's actively changed by developers of openseadragon-viewer. The purpose of this document is to summarize the concepts that might not be straight forward in the code or the whole process of processing images. You can find more information in the following links:

- [RBK image processing wiki](https://github.com/informatics-isi-edu/rbk-project/wiki/Image-Processing)

## Terminology

- CZI: a single file from the Zeiss microscope vendor (Carl Zeiss Image format). openseadragon doesn't directly work with this type of file.
- DZI: Deep Zoom Image format is the format that openseadragon understands using the `imageProperties.xml` file. The CZI files are converted to DZI so openseadragon can process them.
- TIFF dialect: just a specific "profile" of TIFF that the `iiif` server understands. At runtime, `iiif` reads TIFFs and recomputes outputs based on its own rest API.

## Pipeline
In the legacy code,
- We get the CZI or other vendor files.
- We convert the files to DZI files and store them in the apache server.
- opeseadragon uses the DZI file to display the image.

In the new pipeline,
- We get the CZI or other vendor files.
- We convert the files to TIFF dialect and store it in apache or hatrac server.
- openseadragon uses `iiif` image server to display the image.

## vector-effect
It is a SVG style property which defines how object are drawn. `vector-effect:non-scaling-stroke` is used when we want the objects to be drawn according to the host coordinate system, i.e. stroke-width of the object is not affected by transformations like zoom in and zoom out.

Annotation Thickness Implementation

While reading a file for each object check if it has a vector-effect property of not. If it does then no changes are made. If it does not then then add `vector-effect: non-scaling-stroke`, which allows the components of the SVG to be displayed according to the screen (i.e. monitor) display. This is to make sure that small line eg 1px, are visible even if the image is large.

While writing an output SVG this property is not added. We are not even adding `vector-effect: none`, because that would lead to our own software displaying it with that property. This allows 3rd party softwares to handle the above mentioned scenario on their own.
