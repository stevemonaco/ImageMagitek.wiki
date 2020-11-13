# Flow Codecs
Flow codecs are defined in XML and allow graphical elements that "flow" as the pixel dimensions are resized. The underlying implementation splits the source's image data into separate planes before merging into pixels. These operations are fully reversible, so a single XML description is sufficient to describe both the encoding and decoding process.

## &lt;flowcodec&gt;
The root element of a flow codec which contains a few simple attributes.

Attribute         | Description | Valid Values
----------------- | ------------ |----------
name              | Name of the codec | Must be unique 
version           | ImageMagitek codec version. Currently unenforced. | "0.9" is the current version

## &lt;flowcodec&gt; children
These describe the overall characteristics of a graphical element

Element               | Description | Valid Values
--------------------- | ----------  |----------
&lt;colortype&gt;     | Type of color translation from image data to real color | indexed or direct
&lt;colordepth&gt;    | Bits per pixel | [1, 32] and must be sum of all &lt;image&gt; colordepths
&lt;layout&gt;        | Specifies if the format can have many elements per arranger | tiled or single
&lt;defaultheight&gt; | The default height for each element | 1 or larger
&lt;defaultwidth&gt;  | The default width for each element | 1 or larger
&lt;fixedsize&gt;     | Specifies if the codec can be resized from the default width and height | true or false
&lt;mergepriority&gt; | Priority of each image plane's data when merging to form a pixel color  | A string containing all numbers from [0, colordepth - 1].

## &lt;images&gt;
This section defines the ordering of image data and contains one or more &lt;image&gt; items.

## &lt;image&gt;

Element                 | Description | Valid Values
----------------------- | ----------- | ------------
&lt;colordepth&gt;      | Bits per pixel of the image | [1, 32]
&lt;rowinterlace&gt;    | Alternates decoding row destination after each row (eg. SNES 2bpp) | true or false
&lt;rowpixelpattern&gt; | Reorders the pixels within a row | Optional. A string containing numbers from [0, colordepth - 1]. (eg. `7, 6, 5, 4, 3, 2, 1, 0` for horizontal flipping of an element with a width of 8)

## Notes

&lt;rowpixelpattern&gt; can be partially defined and is extended to fill the entire width of the graphical element. `1, 0` for a width of 8 is equivalent to `1, 0, 3, 2, 5, 4, 7, 6`. However, defining `1, 0` allows the image to be resized in multiples of 2 rather than 8 so shorter patterns should be preferred when possible.