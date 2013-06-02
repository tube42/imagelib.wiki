
====================================
Image manipulation with J2ME, part 2
====================================



Continuing my last post about image manipulation, this article will introduce image resizing routines which are very handy in J2ME application and games where the artwork must look good on many device with different screen sizes.

 
Direct image mapping
--------------------

Assume you have an image with the dimensions W1xH1, which you want to resize to W2xH2. The easiest way to do this is to that for each pixel (X2, Y2) in the resized image compute the corresponding pixel in the original image:

::

  X1 = (W1 * X2) / W2

  Y1 = (H1 * Y2) / H2

Then simply fill pixel (X2, Y2) with the value found at position (X1, Y1) in the original image.

This approach is very simple but the result suffers from jagged pixels that reminds me of the early 3D games



+-------------------------------------+--------------------------------------+
| |resize_direct|                     |  |resize_aliased|                    |
+-------------------------------------+--------------------------------------+
| Original image                      | Resized image using direct mapping   |
+-------------------------------------+--------------------------------------+
 

The reason for the artifacts that some reverse-mapped pints (X1, Y1) contain non-integer values and do not directly corresponds to unique pixels.

Filtered mapping
----------------

A variation of the direct mapping which produces much better results is the “filtered mapping” algorithm. It uses the interpolation of four points closest to the mapped pixel to achieve better results.

As an example, assume that the direct mapping of the pixel (X2, Y2) gives us the coordinates
::

    P = (X1, Y1) = (10.30, 15.85)

With the direct mapping approach we would simply lookup the pixel (10, 15), but in filtered mapping we will lookup the four pixels
::

    P1 = (10, 15), P2 = (11, 15), P3 = (10, 16), P4 = (11, 16)

Then we will blend all four pixels into a single color using the interpolation factors 30% and 85%.
::

    C = blend( blend(C1, C2, 0.30), blend(C3, ebC4, 0.30), 0.85)

*(assuming the C1 is the color of pixel P1 and so on)*

Compared to the direct approach, this will produce much better results:

+-------------------------------------+--------------------------------------+
| |resize_direct|                     |  |resize_aliased|                    |
+-------------------------------------+--------------------------------------+
| Resized image using direct mapping  |	Resized image using filtered mapping |
+-------------------------------------+--------------------------------------+



Using mipmaps to reduce artifacts
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


The filtering algorithm works well when the images are stretched, but when they are shrunken another problem is observed: artifacts in small images. This problem is seen in the image to the left below, where the original phone picture is shrunken from 240x320 to 13x18:

 

+-------------------------+-----------------------+----------------+
| |resize|                |  |mipmap|             |   |org|        |
+-------------------------+-----------------------+----------------+
| Directly shrunken image | Mipmap-shrunken image | original image |
+-------------------------+-----------------------+----------------+
| (enlarged x10 to right) |                       |                |
+-------------------------+-----------------------+----------------+
 

Without going into any technical details, we will solve this problem using a variation of tri-linear filtering implemented with the same “halve” operation that we used to generate mipmaps. This approach will result in much more accurate images as seen in the middle image above.

 
The tube42 basic image manipulation library
--------------------------------------------

The image resizing algorithms are stuff I will use very frequently in my upcoming J2ME projects. I also know that some developers are struggling with similar problems in absence of a good standard image library, so I have decided to put together a very basic library and publish it as open source. The library is very simple and contains two short files which are used for color and image manipulation:


All color manipulation is done in the ColorUtils class:
::

    // tube42.lib.ui.ColorUtils:
    public static final int blend(int c1, int c2, int value256 )
    public static int mix(int c1, int c2 )
    public static int mix(int c1, int c2, int c3, int c4 )

 

The image manipulation stuff is in the ImageUtils class:
::

   // tube42.lib.ui.ImageUtils:
    public static Image blend(Image img1, Image img2, int value256 )
    public static Image halve(Image org )
    public static Image resize(Image src_i,
              int size_w, int size_h, boolean filter, boolean mipmap )

 

I have also included a very simple demo application to help you get started.

 


.. |org| image:: img/2_org.png
.. |resize_direct| image:: img/2_resize_direct.png
.. |resize_aliased| image:: img/2_resize_aliased.png
.. |resize| image:: img/2_resize.png
.. |mipmap| image:: img/2_mipmap.png