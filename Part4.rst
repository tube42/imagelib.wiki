
=============
Image effects
=============

 
New functions in version 0.2
----------------------------

I am particularly proud that imagelib is so small and simple, so I will not destroy that by adding tons of useless stuff. The new functions are therefore very few and very simple. However, they are also very powerful.

I will be using them in a new app I am currently playing with, hope you find them useful too.

Colorspace conversion
~~~~~~~~~~~~~~~~~~~~~

First of all, I have added two functions for converting to and from YCbCr.
::

   // ColorUtils.java
   public void ARGB2AYCbCr(int argb, int [] result)
   public int AYCbCr2ARGB(int [] components)

Data is represented as the 8-bit quartet (Alpha, Y, Cb, Cr) with JPEG parameters, but is stored in integers to ease computation. Note that these two functions are slow and more importantly, maybe a little bit incorrect in this release ;)

Cropping images
~~~~~~~~~~~~~~~


Sometimes you need to extract a subset of an image, this can be done with the new crop function.
::

   // ImageUtils.java
   public Image crop(Image src_i, int x0, int y0, int x1, int y1);

Despite its extremely simple implementation, it also handles the cases when your cropping region is outside the original image :)

|crop|

The image to the right was created with this call:
::

    image_right = ImageUtils.crop(image_left, -5, -5, 100, 50);

Notice the white border where we go outside the original image.

Color curves
~~~~~~~~~~~~
Simple ARGB color modifications by means of lookup-tables are now supported via this function:
::
    
    // ImageFxUtils.java
    Image transformARGB(Image image, byte [] ta, byte [] tr, byte [] tg, byte [] tb);
    
Color tables must be 256 bytes long. If a color table is null, that component will not be modified.

Histograms
~~~~~~~~~~

Two new functions for getting component histograms:
::
    
    // ImageAnalysisUtils.java
    int [][] getARGBHistogram(Image image);
    int [][] getARGBHistogram(Image image, int x, int y, int w, int h);
    
Since we don't have floating points [in some older J2ME architectures at least], the returned 4x256 integer table contains occurrences. To get a value between 0 and 1, you need to divide each number with w * h…


Histogram Equalization
~~~~~~~~~~~~~~~~~~~~~~

Here is a very quick implementation of Histogram Equalization. Not the most useful thing in the world, I mostly implemented it as an example for using the new histogram and color curve functions  ;)

|hieq|

The code to generate the lower image from the upper one looks like this:
::
    
    // 1. get original histogram
    histogram = ImageAnalysisUtils.getARGBHistogram(image_up);
    
    // 2. build the new component transformation tables
    final int total = image_up.getWidth() * image_up.getHeight();
    byte [][] transform = new byte[4][]; 
    for(int c = 1; c < 4; c++) {
        int sum = 0;
        transform[c] = new byte[256];
        for(int j = 0; j < 255; j++) {
            sum += histogram[c][j];
            int l3 = (sum / 2 + sum * 256 ) / total;
            transform[c][j] = (byte) l3;
        }
    }
    
    // 3. apply the transformation to the original image
    image_down = ImageFxUtils.transformARGB(image_up, null, 
            transform[1], transform[2], transform[3]);
    
 
Image filters
~~~~~~~~~~~~~

I have also added a generic image processing function. Since it is used mostly for 2D filtering operations I have given it the name "ImageFilter", but the implementation is very generic and you can do lots of other things with it besides filtering.
::
    
    // ImageFxUtils.java
    public interface ImageFilter {
            int apply(int [][]pixels, int offset, int x, int y);
    }    
    Image applyFilter(Image image, int filter_w, 
       int filter_h, ImageFxUtils.ImageFilter filter)
    
Note that your filter dimensions must be odd, otherwise this function will return null.

Filtering example
~~~~~~~~~~~~~~~~~

Here is a quick example to explain how applyFilter() works: assume we want to filter an image according to this matrix:
::
    
    [ 0 1 0 ]
    [ 1 1 1 ] / 5
    [ 0 1 0 ]
    
     

I can't remember its name right now, but this is a pretty common filter in image processing. Anyway, here is the code to do this:
::
    
    // note: this implementation is fairly inefficient...
    image_right = ImageFxUtils.applyFilter(image_left, 3, 3, new ImageFxUtils.ImageFilter() {  
      public int apply(int [][]pixel, int offset,  int xp, int yp) {
        int sum_a = 0, sum_r = 0, sum_g = 0, sum_b = 0;
        for(int y = 0; y < 3; y++) {
          for(int x = 0; x < 3; x++) {
            if(x != 1 && y != 1) continue;
            sum_a +=  (pixels[y][offset + x] >> 24 ) & 0xFF;
            sum_r +=  (pixels[y][offset + x] >> 16 ) & 0xFF;
            sum_g +=  (pixels[y][offset + x] >>  8 ) & 0xFF;
            sum_b +=  (pixels[y][offset + x] >>  0 ) & 0xFF;
          }
        }
        sum_a /= 5;
        sum_r /= 5;
        sum_g /= 5;
        sum_b /= 5;
        return (sum_a << 24) | (sum_r << 16) | (sum_g << 8 ) | sum_b;  
      }
      });
    
 

The above code produces the right image below: 

|filter|

 
Pixel Modifiers
~~~~~~~~~~~~~~~

Pixel modifiers are for cases when you need to modify all pixels, but a full matrix operations is overkill.
::
    
    // ImageFxUtils.java
    public interface PixelModifier {
        int apply(int pixel, int x, int y);
    }
    public static Image applyModifier(Image image, PixelModifier modifier);
    public static Image applyModifier(Image image, PixelModifier modifier, 
                  boolean modify_original);

Pixel modification examples
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pixel modifiers are very powerful and can be used to create a wide range of photo effects. Here is a very simple example that generates the sepia effect:
::
    
    // example of pixel modifiers: the sepia effect
    image_right = ImageFxUtils.applyModifier(image_left, new ImageFxUtils.PixelModifier() {              
      public int apply(int pixel, int xp, int yp) {                
        int r = (pixel >> 16 ) & 0xFF;
        int g = (pixel >>  8 ) & 0xFF;
        int b = (pixel >>  0 ) & 0xFF;
      
        int r2 = Math.min(0xFFFF, r * 101 + g * 197 + b * 48 ) & 0xFF00;
        int g2 = Math.min(0xFFFF, r *  89 + g * 176 + b * 43 ) & 0xFF00;
        int b2 = Math.min(0xFFFF, r *  67 + g * 137 + b * 43 ) >> 8;
      
        return (pixel & 0xFF000000 ) | (r2 << 8 ) | g2 | b2;
      }});
    
|sepia|



The good thing with pixel effects is that they can be performed in-place, that is, you can work directly on the source image hence don't need to create a new image to store the result in. Here is an example of a in-place pixel modifiers which generates a grayscale image from a colored input:
::
    
    // example of in-place pixel modification: convert to grayscale
    image_right = make_copy_of(image_left);
    ImageFxUtils.applyModifier(image_right, new ImageFxUtils.PixelModifier() {  
      public int apply(int pixel, int xp, int yp) {
        int r = (pixel >> 16 ) & 0xFF;
        int g = (pixel >>  8 ) & 0xFF;
        int b = (pixel >>  0 ) & 0xFF;
      
        int tmp = (r * 78 + g * 151 + b * 27 ) >> 8;
        tmp |= (tmp << 8 ) | (tmp << 16 );
        return (pixel & 0xFF000000) | tmp;
      }
     }, true);
     

|greyscale|

Create your own retro looking images!
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


So what can we do with all these new functions? Well, many types of image effects!. For example, here are bunch of iPhone and Android apps that create“retro style” photos:


+---------------+-----------------+
| |hipstamatic| |  |retrocamera|  |
+---------------+-----------------+
| Hipstamatic   | RetroCamera     |
+---------------+-----------------+
|  |fxcamera2|  |  |polaroid|     |
+---------------+-----------------+
| FXCamera      | Polaroid PoGo   |
+---------------+-----------------+
 

Now take a look at these two images from the imagelib demo app:

+----------------+---------------+
| |colorcurves|  | |retro|       |
+----------------+---------------+
| color curves   | retro effect  |
+----------------+---------------+


I suspect that Getjar and Ovi Store will soon be flooded with “retro effect” apps Blinkar Blinkar

 
Release v0.2 of imagelib
------------------------

To summarize, the version 0.2 of imagelib have grown to contain the following functions:
::

    // ColorUtils.java
    int blend(final int c1, final int c2, final int value256)
    int mix(int c1, int c2)
    int mix(int c1, int c2, int c3, int c4)
    void ARGB2AYCbCr(int argb, int [] result)
    int AYCbCr2ARGB(int [] components)
    
    // ImageUtils.java
    Image moveToGPU(Image img)
    Image moveToCPU(Image img)
    Image blend(Image img1, Image img2, int value256)
    Image crop(Image src_i, int x0, int y0, int x1, int y1)
    Image halve(Image org)
    Image resize(Image src_i, int size_w, int size_h, boolean filter, boolean mipmap)
    
    // ImageAnalysisUtils.java
    int [][] getARGBHistogram(Image image)
    int [][] getARGBHistogram(Image image, int x, int y, int w, int h)
    
    // ImageFxUtils.java
    interface ImageFilter {
       int apply(int [][]pixels, int offset, int x, int y);
    }
    interface PixelModifier {
       int apply(int pixel, int x, int y);
    }
    Image applyFilter(Image image, int filter_w, int filter_h, ImageFilter filter)
    Image applyModifier(Image image, PixelModifier modifier)
    Image applyModifier(Image image, PixelModifier modifier, boolean modify_original)
    Image transformARGB(Image image, byte [] ta, byte [] tr, byte [] tg, byte [] tb)

I will in a moment upload the new library to the development page. Hope you all enjoy playing with the new functions!


.. |hieq| image:: img/hieq.png
.. |sepia| image:: img/sepia.png
.. |crop| image:: img/4_crop.png
.. |colorcurves| image:: img/4_colorcurves.png
.. |filter| image:: img/4_filter.png
.. |fxcamera2| image:: img/4_fxcamera2.jpg
.. |hipstamatic| image:: img/4_hipstamatic.jpg
.. |polaroid| image:: img/4_polaroid.jpg
.. |retrocamera| image:: img/4_retrocamera.jpg
.. |retro| image:: img/4_retro.png
.. |greyscale| image:: img/4_greyscale.png



