This is the first example that I will use, mainly, to introduce some concepts. The code you see in this example is oversimplified and you won't really use it in a proper application.

Let's start first by introducing the concept of raster lines. As you might know TVs and all sort of monitors form images by drawing them line by line on the screen. The process is very fast so, to our relaively slow retinas, the image looks like being all present at the same time on the screen. The video chip (aka VIC) inside the C64 is no exception and it will draw the image on the screen by instructing your monitor or TV to draw one line at the time. It's these lines that are known as raster lines.

