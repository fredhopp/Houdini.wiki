# fredhopp
Houdini package folder containing otls, scripts, etc...  
>[Sidefx documentation about packages](https://www.sidefx.com/docs/houdini/ref/plugins.html)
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
8. Once 2 trackers are placed, a 3D position is guessed. Scrubbing the timeline will zoom and center the view around that point, allowing you to check for accuracy (placement of your 2 trackers or quality of camera track)
9. You can go back to the frames where the trackers were placed and 



---