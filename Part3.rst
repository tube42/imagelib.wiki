
===========
Performance 
===========

I have been using imagelib in my own projects and so far, everything has worked very nicely. In fact, more that one person has pointed out that the automatic image scaling achieved by imagelib has made my apps much more good-looking.

Also, to my complete surprise, quite a few other developers have started using imagelib in their projects. If you are (are going to become) one of them, here are a few hints for you:


Performance and memory improvements
-----------------------------------

Yes,  imagelib may sometimes be slow and consumes a lot of memory. I cannot really do much about these issues since

1. Java tends to be slow for signal processing work
2. you are processing quite a lot of data on a very slow device, it is bound to be slow!
3. the OS (especially the J2ME part of it) have problem processing large images directly in memory.

It is important to understand that imagelib was created to be **small and simple to use**. It was never intended for real-time image manipulation. That being said, there are some things we can do to improve the library:


Faster color operations
~~~~~~~~~~~~~~~~~~~~~~~

Assuming that multiplication is more expensive than subtraction, this
::

 int x = a + (b - a) * v1 ; 

is faster than this:
::

 int x = a * v1 + b * v2 ; 

Basically, you trade one multiplication for one or two additions/subtractions. Of course, this is only useful on some CPUs (such as ARM7) while some others (e.g. Inte x86 and ARM Cortex An) do not benefit from this. Anyway, here is the revised code for my blend function
::

   // NEW and improved (?) tube42 blend
   int ColorUtils.blend(final int c1, final int c2, final int value256) {   
        final int v1 = value256 & 0xFF;
        final int c1_RB = c1 & 0x00FF00FF;
        final int c2_RB = c2 & 0x00FF00FF;        
        final int c1_AG = (c1 >>> 8 ) & 0x00FF00FF;
        final int c2_AG_org = c2 & 0xFF00FF00;
        final int c2_AG = (c2_AG_org) >>> 8;

        final int rb = (c2_RB + (((c1_RB - c2_RB) * v1) >> 8)) & 0x00FF00FF;
        final int ag = (c2_AG_org + ((c1_AG - c2_AG) * v1)) & 0xFF00FF00;        

        return ag | rb;             
    }

If you can benchmark the new implementation against the old on different devices, please send your results to me!!


Have your images in the correct memory
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you are going to manipulate some image later on, you better keep it in the CPU memory. If you are going to use it for drawing, you should instead move it to the GPU. For making this easier, I have added two new functions:
::

    // ImageUtils.java
    public static Image moveToGPU(Image img);
    public static Image moveToCPU(Image img);

 

Note that from the upcoming v0.2 release, all images created by the library will be kept in CPU memory. If you want to have them in GPU, you will need to explicitly move them there!

Please also note that GPU memory movements is managed by the OS and it is possible that the OS ignores your requests and keeps the images in CPU memory.

Blackberry-specific code
~~~~~~~~~~~~~~~~~~~~~~~~

Blackberry uses it own Bitmap class (net.rim.device.api.system.Bitmap) . If you are on BlackBerry, do not convert back and forth between Image and Bitmap. Re-write imagelib algorithms to use Bitmap as input and output.

You can also implement the memory optimization trick explained below (with the small modification that you won’t need a Graphics object since you have Bitmap.setARGB() )

 
Avoid “out of memory” errors
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some people have complained that imagelib allocates too much memory when resizing images. This can be easily fixed at the cost of being slightly slower by changing the code according to the following:

1. Do not allocate a large buffer for the results, allocate only one line
2. At start of your algorithm, create an empty image: Image ret = Image.createImage(w, h);
3. Graphics object from you image: Graphics g = ret.getGraphics();
4. Calculate one line, then write it directly to your image using g.drawRGB(…)
5. When all lines have been processed, ret will hold your result.
6. If you are really low on memory, you can also try to skip step 2 and operate directly on the original image.

This will lower your memory usage by at least 50%! Here is an example:
::

    // ImageFxUtils.java
    Image ImageFxUtils.applyModifier(Image image, PixelModifier modifier, 
                  boolean modify_original) {
        final int w = image.getWidth();
        final int h = image.getHeight();
        int [] buffer = new int[w];
             
        Image ret = modify_original ? image : Image.createImage(w, h);
        Graphics g = ret.getGraphics();
                
        for(int y = 0; y < h; y++) {
            image.getRGB(buffer, 0, w, 0, y, w, 1);            
            for(int x = 0; x < w; x++)
                buffer[x] = modifier.apply( buffer[x], x, y);
            g.drawRGB(buffer, 0, w, 0, y, w, 1, true);            
        }        
        return ret;
    }

 

This function is by the way part of a (small) number of stuff that will be included in the next version (v0.2) of imagelib. The focus of these new functions is image effects.