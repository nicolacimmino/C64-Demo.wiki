This is the first example that I will use, mainly, to introduce some concepts. The code you see in this example is oversimplified and you won't really use it in a proper application.

Let's start first by introducing the concept of raster lines. As you might know TVs and all sort of monitors form images by drawing them line by line on the screen. The process is very fast so, to our relaively slow retinas, the image looks like being all present at the same time on the screen. The video chip (aka VIC) inside the C64 is no exception and it will draw the image on the screen by instructing your monitor or TV to draw one line at the time. It's these lines that are known as raster lines.

One neat feature of the VIC is that it has a counter, which is readable by the CPU, which keeps track of the current line being drawn on the screen. This can be used for serveral purposes and, in particular as we will see in this example, to draw a bar of a different color somewhere across the screen. 

There are two registers in the VIC that control the color of the screen border and background, these are normally found in memory at location 53280,53281. You can play with them directly from BASIC, try for instance:

    POKE 53280,2
 
you will see that the border color changes to brown. In a similar way poking 53281 will change the window background color. This of course affects the all screen. But what if we change the value of these memory locations while the screen is being drawn? Would they affect immediately the output? Let's test!

    10 POKE 53280,(PEEK(53280)+1) AND 15
    20 GOTO 10

This will loop the content of 53280 between 0 and 15 as fast as possible. If you run the above you will see the border color flickering, in a similar way to many turbo load and similar applications. This proves that changing the content of the border and background color registers while the screen is being drawn has an immediate effect on the output. You will also notice though that the color seem to randomly scatter and that not all color bars are the same,nor constant, height. This is because VIC is living its own life and drawing the screen with extremely precise timings that are required by your TV or monitor but the BASIC program has no syncronization with all this activity, so depending on many variables it will happen to change colors with slightly different timings.

You might have guessed by now that one way to syncronize our actions is to look at the raster counter register. If we can change the color registers the exact moment certain lines are drawn we should be able to draw a bar of a certain color on the screen.

If we observe the flickering generated with the previous BASIC program we will see that each color bar is quite tall on the screen. This means that in the time our basic program executes a PEEK,POKE and a GOTO several lines have been drawn on the screen. This also automatically means we have no chance to syncronize to the raster counter register in BASIC as we will be too slow and our actions might be randomly off by tens of raster lines randomly, depending on when our program manages to check the register.

Clearly the solution is to write this in assembly. We will also make use of a neat feature of the VIC chip that is the raster interrupt. In short, rather than writing a program that sits there and keeps checking the current raster line value till we reach the wanted one we can just instruct the VIC to generate an interrupt and cause a piece of code we define. This has the benefit of being more accurate, timing wise, and leaves our program free to do other stuff in the meanwhile for instance play a tune or write text on the screen.

As mentioned above this is oversimplfied but it serves as a clear and concise example to introduce some basic concepts we will use then in more advanced applications. Below is the complete source, have a look and try to wrap your head around first. I will below then introduce each of the relevant concepts.

        start   SEI             ; Prevent interrupts while we set things up
                JSR $FF81       ; Reset VIC, clear screen
                LDA #$01        ; Enable raster interrupt
                STA $D01A
                LDA #80         ; Set raster interrupt to line 80
                STA $D012
                LDA #%01111111  ; Clear RST8 bit, for now we don't work over
                AND $D011       ; raster line 255 
                STA $D011        
                LDA #<irq       ; Setup the interrupt vector to our function  
                STA $0314       ; note that this vector is for ALL interrupts,
                LDA #>irq       ; not only the VIC raster interrupt
                STA $0315
                CLI             ; Let interrupts come 
                RTS             ; We are done, back to BASIC prompt

        irq     LDA $D019       ; Is this a raster interrupt?
                AND #01
                CMP #01
                BNE endint      ; No, move on
                STA $D019       ; Clear the interrupt flag

                LDA #2          ; Set border and background color to the
                STA $D020       ; desired bar color
                STA $D021
                
        waitbar LDA $D012       ; Wait until the raster scan reaches line 185
                CMP #185
                BMI waitbar

                LDA #14         ; Reset the colors to C64 defaults
                STA $D020
                LDA #6
                STA $D021

        endint  JMP $EA31       ; We are done run the default interrupt handler cleanup



![Screenshot](https://raw.githubusercontent.com/nicolacimmino/C64-Demo/master/images/01%20-%20Screenshot.png)