# Table of Contents
- [What Next Frame does](#what-next-frame-does)
- [The Problems](#the-problems)
- [Understanding how currentTime works](#understanding-how-currenttime-works)
- [Behavior of HTML5 Video Player](#behavior-of-html5-video-player)
- [currentTimeClean](#currenttimeclean)
- [Additional problems of MetaData](#additional-problems-of-metadata)
- [Which fps should we pick?](#which-fps-should-we-pick)
- [Rules to follow to avoid problems](#rules-to-follow-to-avoid-problems)
- [Notes from Sascha](#notes-from-sascha)




# What Next Frame does
Imagine you have a Video Player that has two additional buttons: 1) Go to next Frame 2) go to previous Frame. This is desirable if you want to use the Video Player to play a Video that is a 360 spin, or if you want to give the user more control to go to specific frames. 

# The Problems
## Our first Implementation
We made a first implementation. It was mostly working. But it had problems as listed below. We tried to hack at the problem, but it persisted after every hack, resulting in this article where we look deeper to fully understand the problem so that we can fix it cleanly. We begin by listing the problems of the first implementation below:

## List of Problems of first Implementation

### Not finite floating point Error
The current code sometimes generated the JavaScript error message: *"Error: Value being assigned to HTMLMediaElement.currentTime is not a finite floating-point value."*

### very long currentTime number
Some times the currentTime value has a lot of digits. Real world example is: *"0.15000000000000002"*

### Skipped button clicks
When pressing the next frame button or previous frame button then sometimes you have to press twice to go to the next frame. When this problem happens, we have observed that the time code changes in infinitesimal amounts at the edge of the frame:

1. click → ```0.05000000000000002``` (change frame)
2. click → ```6.938893903907228e-17``` (change frame)
3. click → ```0```  (no change frame)

### JavaScript Math functions cause problems

Example when doing simple math we get:

| JavaScript Result | Correct Result |
|------------------:|-------------------:|
| 0.65 | 0.65 |
| 1.05 | 1.05 |
| 1.30 | 1.30 |
| 1.55 | 1.55 |
| 1.80 | 1.80 |   | 
| 2.10 | 2.10 |
| 2.3000000000000003 | 2.30 |
| 0.10 | 0.10 |
| 0.30000000000000004 | 0.30 |
| 1.1500000000000001 | 1.15 |
| 1.80 | 1.80 |
| 2.15 | 2.15 |
| 0.40 | 0.40 |
| 0.9500000000000001 | 0.95 |
| 1.25 | 1.25 |

As we have seen, these tiny offsets are part of what is causing the skipped click problem. Our approach to fix this problem will be that we will round every calculation to 6 digits behind the comma.

This reminds me of work in 1992 when you could not trust your math library nor your numerical co-processor ...


# Understanding how currentTime works
## video.currentTime is key to solve problem
After some more digging and more try and error we understood that video.currentTime is the key to solve the problem. This is why below this point you find most writing to center around it:

## Definition at w3schols
- [w3schools►currentTime](http://www.w3schools.com/tags/av_prop_currenttime.asp

## What current.Time does
Video comes with a time code. Time code is very simple. It tells you where you are in the video. It works like you start a stop watch when you start the video and you stop the watch when you stop the video. The time you see on the stop watch is the current time where the video is at this point. In programming of the HTML5 Video Player this time is called video.currentTime.


# Behavior of HTML5 Video Player
## currentTime is not very well documented
We do not want to cast blame. We love the HTML5 Video player and the whole thing has tons of documentation. video.currentTime is a tiny detail of the entire HTML5 Video player. However, it is the detail that we are concerned about. 

On video.currentTime not much was documented by the time of writing. Most of what you find below has been the result of testing in 2016.01. As such it is possible that the behavior will change. We used common sense to design our software to be rugged to such changes.

## What we know about video.currentTime
- **Read/Write:** You can read and set currentTime. (documented)
   - **Reading:** It shows the time of where the video is now. Playing the video will constantly update on where the video is at by updating the time position in video.currentTime (documented)
   - **Setting:** The video player moves to the frame corresponding to the set time (documented)
- **Not frame aware:** The Video Player Controls, its logic and its attributes are not aware of frame, only of currentTime. When the video player is given a currentTime, it will internally computer which frame to show. The exact algorithm and math are unknown. (empirical)
- **Time to Frame Mapping:** The video starts at 0.000000 seconds. The frameDuration is computed as 1 second / frame per seconds (fps). The Video Player will read the fps somewhere from the meta data, but it does not provide this value to JavaScript in any form. The Video Player maps the time to frame mostly 1:1. Lets do this by example. Say you have a 20 fps movie. So the frameDuration = 1 s / 20 fps = 0.05 spf (seconds per frame). This means that 0, 0.0001, 0.03354 and 0.049999 all belong to the first frame. Consequently 0.05, 0.050001, 0.06 and 0.099999 all belong to the second frame.   (empirical)
- **Player does not return incremental values:** When pausing the video, it does not give incremental values of the frame start position, but rather it gives reals with 6 digit behind comma precision. (empirical)
- **Mapping at frame edge is not accurate:** We set video.currentTime repeatedly to the same time. If that time was about 0.01 seconds distance from the frame border it was repeatable. If the time was closer to the frame border, it was not repeatable. This is why later we developed the algorithm for currentTimeClean.  (empirical)
- **Video Player computes 6 digits precision:** When reading video.currentTime after pausing a video it will always deliver time with 6 digits after comma precision. (empirical)
- **Video Player accepts 17 digits precision:** But if you write numbers of more digits into it, it will store time with 17 digits behind comma precision (empirical)

# currentTimeClean
## The problem it solves
We found by experimentation that the HTML5 Video Player is not repeatable in displaying the same frame when you give it a currentTime that is closer than 0.005 second to the frame border. 

## What currentTimeClean function does
### When to use currentTimeClean
1. **After Pause:** 
   1. User pauses Video
   2. We reade video.current.Time
   3. we clean up the read time
   4. we write back the cleaned up time to the Video Player
2. **Computing next / previous frame
   1. We computer time of next / previous frame
   2. we clean up the computed time 
   3. we write back the cleaned up time to the Video Player

### Important Note!
Please note that it is very important that after the user presses the Pause button that we write back video.currentTime = video.currentTimeClean. The reason is that especially if you pause the video at a time close to a frame border we have seen that the video player sometimes picks the early frame and sometimes the later frame. This is the root cause of the skipped click problem. By writing back video.currentTime = video.currentTimeClean we make sure we know which frame is shown and now we are in a position to avoid the skipped click problem!

### This is what currentTimeClean does:
It runs an algorithm that will computer a new currentTime value that:

- refers to the same frame
- adds 0.01 s from beginning of that frame to be in the safe zone

By safe zone within a frame we mean that the time is so distant from the beginning or end of the frame that the HTML5 Video Player always shows the same frame when given this currentTime.

### Algorithm of currentTimeClean
Note: frameNumber is an Integer, as in ( 1, 2, 3, 4, ...)

1. ```frameNumber = truncate ( video.currentTime / frameDuration );```
2. ```currentTimeClean = round((frameNumber * frameDuration)) + 0.01;```

Note: Rounding is to precision of 6 digits behind comma

### Example 20 fps
- Say we read the currentTime = 0.172452
- Say frameDuration = 0.05 s ( 20 fps)
- frameNumber of currentTime → 0.172452 / 0.05 = 3.44904
- truncate (3.44904) = 3
- currentTimeClean = ( 3 * 0.05 s ) + 0.01 s = 0.16 s

### Example 30 fps
- Say we read the currentTime = 3.570312 s
- Say frameDuration = 0.0333667 spf (30 fps) → read below why not 0.033333
- frameNumber of currentTime → 3.570312 / 0.0333667 = 107.0022507470023
- truncate (107.0022507470023) = 107
- (107 * 0.0333667 s ) + 0.01 s = 3.6702369
- round @ 6 digits ( 3.6702369 ) = 3.670237 
- currentTimeClean = 3.670237 s

**Discussion:** This example shows:

1. The currentTime delivered by the Video Player in this example was only: 3.570312 - 3.5702369 = 0.0000751 seconds away from the frame border. If this time would not be corrected, there would be a high chance for the skipped click problem to appear. Our algorithm gives a new time that always is + 0.01 s away from the frame border.
2. We needed to round to 6 digits behind the comma as in the 30 fps example we would have 7 digits. The Video Player will take 7 digits. However, if left on its own it will only deliver 6 digits, so we assume that is important to him. Furthermore we choose to always deliver 6 digits to simplify debugging. In case more than 6 digits behind the comma show, then we know something is wrong.

# Additional problems of MetaData
Somewhere the speed information need to be stored in the video so that the player knows which play back speed to use. We assume this is in the MetaData. But we already had occurrences that VLC showed the MetaData to be blank and yet the HTML5 Video Player played back the Video at the correct speed. So there seems to be more than one place to store the speed information. I have not researched this in detail. If our problem of skipped next frame click is solved, I will just give the problem of understanding Video Meta Data a rest. This all has taken already too much time ...



# Which fps should we pick?

## How 20 fps and 25 fps avoid math problems
### frame duration / frame interval at different fps
Fps is short for *Frames per Seconds*. when doing the math the result is that 20 and 25 fps need 2 digits behind comma precision, but 30 fps has no accurate representation with finite digits precision. 

- **Frame Duration @ 20 fps:** 0.05 s
- **Frame Duration @ 25 fps:** 0.04 s
- **Frame Duration @ 30 fps:** 0.033333333333333333333 s




## How 30 fps is smoother than 25 fps
The video will be shown on a computer display. Today's computer display have their own fps and it is always 60 fps (with very, very few exceptions). If you play a 25 fps video on a 60 fps display you will create the effect that some video frames are shown longer and other are shown shorter. If your video has a smooth motion as content, this will result in the perception that the motion is not smooth.


## Additional 30 fps dropped frame problem
### 30 fps is not 30 fps!
Back in the black and white television days, NTSC TV video was indeed 30fps. However, video hasn't "really" been 30 fps since color TV broadcasts started. Before them it was 30000 frames for every 1000 seconds. But to avoid interference of analog television with its new color information, they slightly dropped the frame rate by stretching the frames to cover an extra second for every 1000 seconds, making it 30000/1001.

30fps == 30000/1001 == 29.97002997002997 fps

24fps == 24000/1001 == 23.97602397602398 fps

When working with 30 fps video, set the frameDuration to 0.0333667 s

This is the math:

1 s / 29.97002997002997 fps = 0.0333666666666667 → 0.0333667 spf

spf = seconds per frame

### We do not know exact frameDuration used in player
The HTML5 Video player has to determine which frame to show when set to a certain video.currentTime. We assume this is done by dividing currentTime by frameDuration. And here lies the problem. On 30 fps the literature uses different fps values, e.g. 30 fps, 29.97, 29.97002997002997 are all mentioned. We do not know which value the video player will pick to computer frameDuration and we do not know up to what precision he is doing that.

## 20 fps would be ideal, but ...
### 20 fps is ideal because
- **Low Frame Rate:** It is a quite low frame rate. The lower the fps, the less frames we need to compute. 20 fps is just smooth enough to the human eye. So we could safe 50% of work by switching from 30 fps to 20 fps
- **No Interference:** 20 fps has no interference with 60 fps displays. The same frame of the animation is always shown 3 frames long on the Display. Thus no interference. 

### We can not generate 20 fps Video
I spent half a day to find an easy to use freely available software that takes single frames and converts it to quality h.264 movie in mp4 container. The only software I found was Lightworks. But Lightworks only support 24, 25, 30, 50 and 60 fps. (with 30 fps of course being 29.97 fps)

## So what fps do we pick?
### 25 fps if we can not handle the math problems
25 fps has no math problem. But it has the frame interference problem. 

### 30 fps if we can handle math problems
- No interference problems
- No math problems anymore


# Rules to follow to avoid problems
- **Clean up time before setting:** Always use *currentTimeClean* before setting *video.currentTime*. See the chapter with the same name as to why.
- **Reset currentTime with currentTimeClean after Pause:** This will avoid the skipped click problem to appear. See chapter: *currentTimeClean* as to why




# Notes from Sascha
## Things to do:
1. Do you check if all things that you need are: 1) loaded 2) rendered?
2. Draw a call sequence diagram. See below fore more info

## About Call Sequence Diagrams
### Examples
![](http://s3-us-west-2.amazonaws.com/hectorcorrea/images/mvc.jpg)
![](http://image.slidesharecdn.com/slide4interactiondiagrammusfique-140430230706-phpapp01/95/slide-4-interaction-diagram-9-638.jpg?cb=1398899330)

### Motivation
Drawing the Call Sequence Diagram will help you:

1. Clear you mind. It is likely that during drawing you will find any logic problems
2. Once you have the diagram you will be able to explain what you are doing to others. This will put you in a good position to get help.
