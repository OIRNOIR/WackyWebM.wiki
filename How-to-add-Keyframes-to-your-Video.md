To create Keyframes, you first have to create a .txt file (preferably in the WebM-Maker-Thing folder), where you can write your keyframes in.

the structure of your keyframes should look like this: 
a-b, c, d, linear
a = seconds in the video,
b = frame of second a
c = amount of pixel on the x axis
d = amount of pixel on the y axis
linear = how the size changes (linear is the only option yet)

Example: if you want your 100 x 100 pixel large image, slowly shrink to 10 x 10 pixels in 5 seconds, your keyframe would have to look like this:
5, 10, 10, linear

<hr>
Now a Example with frames.

Example: if you want the video to grow to 50 x 50 pixel in 15 frames after it just shrank down to 10 x 10 in 5 seconds, your keyframe would have to look like this:
5-15, 50, 50, linear

<hr>
So, you have successfully created the txt file with your keyframes in it, what to do now to get the keyframes working. 


### How to add the keyframes to your video using the run.bat file:

In the .bat file, your command in the first line (the line where you usually put the mode) you would have to write: 
Keyframes -k "your filename of the .txt here"
so if you named your keyframes file "keyframes.txt" your command would look like this:
Keyframes -k keyframes.txt
after you've done that, press enter and then enter the video file name of the video you want the keyframes to do changes to.
and then you are finished.


### How to add the keyframes to your video using cmd:

In cmd, you would have to write something like:
node wackywebm.js Keyframes -k "your filename of the .txt here" "your filename of the video you want to add the keyframes to"
so if you'r keyframes file is called "keyframes.txt" and your video "video.mp4", you would have to enter:
node wackywebm.js Keyframes -k keyframes.txt video.mp4
press enter and let the Video finish converting and you are done!