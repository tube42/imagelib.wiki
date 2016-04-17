
================
Blit performance
================


Ok, this will be a very short post about addition of a single function to imagelib. But first, please note that Imagelib has moved to a new home: You can find the latest version of imagelib at Nokia Developer Forums (NDF) github. You are welcome to examine the source code, discuss it with others and even make changes.


Performance issues
------------------

Due to lack of GPU and/or slow virtual machines, J2ME phones are generally slow at drawing images on the screen. This usually leads to bad performance in, for example, games.

Images with transparent backgrounds are especially slow on J2ME phones that lack real GPUs. I have therefore added a simple function that removes the transparent pixels from images. This should hopefully lead to better performance:
::

  Image ImageUtils.setBackground(Image src, int color)

I have also extended the imagelib demo with a performance test for transparent / opaque images. I used the following test image (which is actually the spritesheet from SameSame):

|icons1|


.. |icons1| image:: img/5_icons1.png


On a Sony Ericsson W890 (unfortunately, the only working J2ME I have right now) I get the following numbers:
 
+--------------------+----------------------------+--------------+---------------------+
|                    | Original transparent image | Opaque Image | Opaque Image on GPU |
+--------------------+----------------------------+--------------+---------------------+
| drawing time       | 260                        | 85           | 85                  |
| for N images [ms]  |                            |              |                     |
+--------------------+----------------------------+--------------+---------------------+

 

While we are at it, lets also benchmark the difference between ImageUtils.moveToCPU() and ImageUtils.moveToGPU(). This is what I got on a 200x247 image on the same phone:


+---------------+---------------------------------------+--------------+--------------+
|               | Original image                        | Moved to CPU | Moved to GPU |
|               | [as returned by Image.createImage() ] |              |              |
+---------------+---------------------------------------+--------------+--------------+
| drawing time  | 1500                                  | 1500         | 1300         |
| N images [ms] |                                       |              |              |
+---------------+---------------------------------------+--------------+--------------+



tl;dr summary
-------------

1. If you don’t need transparent images, don’t use them as they are much slower than opaque images. To create an opaque image from a transparent one, use ImageUtils.setBackground()
2. If you explicitly move your images to GPU, you will achieve slightly better drawing performance.

The new code has been committed to NDF repository. Have fun!
