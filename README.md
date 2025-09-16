# Knitting-Machine-Punch-Card-Generator

A small python utility for generating punch cards for flat-bed type knitting machines with mechanical patterning systems.
The purpose is to allow knitters to more easlit y go from their pattern ideas to fabric by removing some of the maths.
Please feel free to reach-out regarding any issues you encounter or features you'd find helpful.

(I can't promise that I'll fix them quickly, but chances are always better if they're on my radar!)

Version 0.1.0:
2025.09.16

Description:
Currenlty, this application only supports slip type stitching for multiple-color fair-isle fabrics.
(For any other type of pattern knittting the punch cards will be INCORRECT!)

How to use:
Currently there is NO .exe or GUI, so please follow these steps:
   1) Copy this script into your working Python directory.
   2) You MUST have Numpy, Pillow, and tkinter installed AND updated.
      (If Pillow is out of date, theoutput will fail to render).
   3) Using the interpreter of your choice, either run the file in your IDE, or by using the following commands in the Command Prompt:
      CD C:\Users\****\Documents\PrGmS\punch-card_maker  (<--This is an example directory, use YOUR file location)
      python punchcard-maker.py
   5) Immediately a file selection window should open, please select your file, file should follow the following rules:
          -  The image should be 24 pixels wide (1 for each needle).
          -  The image should be in an UNCOMPRESSED format (the program will seperate all colors, even ones caused by compression artifacts).
          -  The image can be any height.
   6) The program will then output a punch card picture, currently there is not a saving feature, but the preview can be opened in paint and saved there.
   7) Once the preview is closed the program will be finished and close.

Future features to add:
   -  Will add direct saving option for the punch-card output as opposed to the aformentioned method.
   -  Will correct the "unique" punch-card lengths currently being generated (I didn't bother to do all the math, so there is some buffer at the end).
   -  Will correct the looping portion of the punchcard to allow repeating patterns (similar to above).
   -  Will add BASIC GUI as a framework for future improvements.
   -  Will EVENTUALLY add other pattern making, such as 2 color fair isle and lace.
       (lace may take longer, as my machine currently doesn't do lace well, so it'll be harder for me to confirm if it's working correctly).
