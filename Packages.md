# fredhopp
Houdini package folder containing otls, scripts, etc...  
>[Houdini Packages documentation](https://www.sidefx.com/docs/houdini/ref/plugins.html)
## otls
### Add Tracker
Given an animated camera with an image sequence as background image, this tool allows to add 3D points to a scene by placing two 2d trackers at different frames.

1. At object level, create a 'Add Tracker' node.
2. Select a camera that has a background image sequence.
3. Make sure the node is selected, hover over the viewport and hit 'Enter' to activate the viewer state (you don't need change have the viewport set to the camera).
4. Read the "Hints" of the tool in the viewport Top Left corner to get an idea of the shortcuts and actions.
5. Left Click and Drag to place a 2D tracker for the current frame.
6. For finer placement, press 'Shift' while Click and Dragging to get a more precise control over the placement.
7. You can use the playbar to go to another frame, or press and hold 'K'. You will see a frame appear around the viewport, indicating you are in "Scrub mode". While in "Scrub mode", Left Click and Drag will scrub the timeline (maya style). The cursor will change to:
   - brown: if the current frame hits the first or last frame of the playback range
   - green: if the current frame already contains a 2D tracker
 The idea is to help keep your focus on the image and not lose sight of a particular feature.
8. Once 2 trackers are placed, a 3D position is guessed. Scrubbing the timeline will zoom and center the view around that point, allowing you to check for accuracy (placement of your 2 trackers or quality of camera track)
9. You can go back to the frames where the trackers are placed and edit them, or press 'Ctrl+Backspace' to delete the trackers altogether and start over.
10. If you're happy with the 3D prediction, press 'Ctrl+Enter' to create a 3D point. The point 3D coordinates are added to the multiparm, along with a label. 
11. Keep creating trackers and points.
12. It is a good idea to fill in the labels right away. To help you with that, check the point's 'View Lock' parameter and scrub the timeline to identify what is what.  A "Hint" will indicate of you have a 3D point selectex for 'View Lock' or if it is using the current tracker prediction (as seen in screen shots below).  

>Options:  
>
>- Depending how your viewport's colorspace is set up, you can adjust the gamma parameter of the trackers. 
>- You can adjust tracker and point colors.
>- Depending on your plates's resolution, it can be useful to adjust the 'Zoom' level for the 2D trackers.  

>Notes:  
>
>- If the tool or tracker preview gets stuck, simply hit 'ESC' to exit and hit 'Enter' again.
>- Tested on Houdini v19.5.773 and v20.0.547 (H20 version prior to v20.0.547 make the tool unusable due to a bug in the drawing of background images)  

View locked on 2D trackers prediction:  
![Screenshot1](wikiSupportFiles/2023-12-24_23h38_18.png)  

View locked on 3D Point:  
![Screenshot1](wikiSupportFiles/2023-12-24_23h39_04.png)  

Tool Demo:
*(Not working: what's the correct way to link google drive videos on github?)*
<video src='https://drive.google.com/uc?id=1EHc0ymPuTFM5rXej4Cci6V9xpY91CxBM' width=960 controls></video>