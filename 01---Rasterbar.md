This is the first example that I will use, mainly, to introduce some concepts. The code you see in this example is oversimplified and you won't really use it in a proper application.

Let's start first by introducing the concept of raster lines. As you might know TVs and all sort of monitors form images by drawing them line by line on the screen. The process is very fast so, to our relaively slow retinas, the image looks like being all present at the same time on the screen. The video chip (aka VIC) inside the C64 is no exception and it will draw the image on the screen by instructing your monitor or TV to draw one line at the time. It's these lines that are known as raster lines.

One neat feature of the VIC is that it has a counter, which is readable by the CPU, which keeps track of the current line being drawn on the screen. This can be used for serveral purposes and, in particular as we will see in this example, to draw a bar of a different color somewhere across the screen. 

There are two registers in the VIC that control the color of the screen border and background, these are normally found in memory at location 53280,53281. You can play with them directly from BASIC, try for instance:

    POKE 53280,2
 
you will see that the border color changes to brown. In a similar way poking 53281 will change the window background color. This of course affects the all screen. But what if we change the value of these memory locations while the screen is being drawn? Would they affect immediately the output? Let's test!

    10 POKE 53280,(PEEK(53280)+1) AND 15
    20 GOTO 10

This will loop the content of 53280 between 0 and 15 as fast as possible. If you run the above you will see the border color flickering, in a similar way to many turbo load and similar applications. This proves that changing the content of the border and background color registers while the screen is being drawn has an immediate effect on the output. You will also notice though that the color seem to randomly scatter and that not all color bars are the same,nor constant, height. This is because VIC is living its own life and drawing the screen with extremely precise timings that are required by your TV or monitor but the BASIC program has no syncronization with all this activity, so depending on many variables it will happen to change colors with slightly different timings.

