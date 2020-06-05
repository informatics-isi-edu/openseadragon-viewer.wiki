## References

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
