# Welcome to the Operetta Importer Wiki

This tool aims to simplify the export images from Operetta systems into something useable downstream. 

## Notable features

- Raw tiff files are loaded in parallel for each Field
- Specific Wells and Fields can be selected
- Specific channels, slices and frames can be selected
- XY data can be downsampled
- Z projection of data (Mean, Max, Sum, ...)
- Can use acquisition stage coordinates to fuse fields
- Can use Grid/Collection Stitching in order to align tiles and fuse fields

# Getting started

# Installation 

This plugin is part of the PTBIOP update site. To make it available, please activate the PTBIOP update site in your Fiji installation.

# Use (Interactive Tutorial)
![Operetta importer GUI](https://github.com/user-attachments/assets/60340b16-4569-4ab5-b1db-7486df80a481)

Here are the parameters of the user interface and their uses
|Parameter| Effect |
|---------|--------|
|**Downsample factor**| By how much to reduce the XY size of the original data. Useful when testing export settings|
|**Use averaging when downsampling**| If checked, the data will be smoothed before dowsampling, leading to a lower noise image|
|**Save directory**| Location where the exported images should be saved|
|**Selected Wells**| _Optional_<br/>using the "Choose Wells" button, you can specify a subset of wells to export. Useful while testing export parameters|
|**Selected Fields**| _Optional_<br/>using the "Choose Fields" button, you can specify a subset of Fields to export for each Well. Useful while testing export parameters|
|**Fuse Fields**| Options<br/> <ul><li>_Do not fuse fields_ Each field will be exported individually</li><li>_Fuse using stage coordinates_: Will place the fields of a given well into a single image, based on each field's position extracted from the metadata. No stitching is performed (fast)</li><li>_Fuse using 'Grid/Collection Stitching' plugin_: Will stitch and fuse the fields using blending in the same way that the Grid/Collection Stitching plugin would</li></ul>|
|**Flip images**|This can be necessry depending on how your stage is set. If you notice that the fused fields do not match at the edges, test different settings. <ul><li>_Do not flip_: Exports the data as is</li><li>_Flip horizontal_: Mirror the image data plane by plane horizontally.</li><li>_Flip vertical_: Mirror the image data plane by plane verticalle.</li><li>_Flip both_: Horizontal and vertical flipping</li></ul>|
|**Select ranges**| Allows to select sub-ranges for Channels, Slices and Frames. Use commas to separate single points or colons to define ranges (inclusive)|
|**Perform projection**| Can call the 'Z Projector' from ImageJ to project Z slices according to the available methods |
|**Min Value**| The minimum intensity value of the DPC image that will be set to 0 in the resulting stack|
|**Max Value**| The maximum intensity value of the DPC image that will be set to 65535|
|**Processs**| Clicking this button will save export the data to the designated folder with all the settings that were made in the user interface|


# Use (Scripting Tutorial)


# How to's
## [Export contiguous Fields per Well](https://github.com/BIOP/ijp-operetta-importer/wiki/HowTo:-Export-Contiguous-Fields)


# API reference (JavaDoc)

