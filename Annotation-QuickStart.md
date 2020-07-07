[Single Frame Detections](#single-frame-detections) - creating multiple detections on a single image frame quickly
Next to the +Track button click the Settings Icon to open the Creation Settings

[Track Annotations](#track-annotations) - How to quickly create track annotations for a video or image sequence
* [Interpolation Mode](#interpolation-mode) - fastest and easiest way to generate track annotations
* [Advance Frame](#advance-frame) - This mode keeps you editing the same track while automatically advancing the frame each time a detection is drawn.  In most cases the interpolation mode will be preferred.

[Important Keyboard Shortcuts](#importance-keyboard-shortcuts)

[Head/Tail Annotations](#head-tail-annotations)

## Single Frame Detections
1. From the dropdown choose “Detection” mode.
1. Choose a type from the dropdown or type a name for all of your detections.
1. Turn on continuous mode if you would like to keep dragging the mouse to create detections.
1. Create your first detection by clicking and dragging to generate a rectangle.
1. If you are in continuous mode just click and drag again to create the next detection
1. Otherwise edit the detection and then hit the “N” key on the keyboard or click on detection to create another detection.
## Track Annotations
### Interpolation-Mode
1. Next to the Track+ button click the Settings Icon to open the Creation Settings
1. From the dropdown make sure that “Track” mode is selected.
1. Also ensure that interpolation is turned on.
1. Either click “Track+” or hit “N” on the keyboard to create the initial track.
1. You can now advance through frames and an outline of the previous annotation will remain.  You can advance either by using Left Arrow/Right Arrow or clicking on the timeline to a specific position.
1. To set another frame you only need to move or resize the transparent annotation.
1. There are controls on for the currently selected track to add/remove keyframes.  The “Star” icon will allow you to add and remove keyframes.  The interpolate icon   will turn on/off interpolation for the current region you are in.
1. During editing there is a view within the event viewer which allows you to see where interpolation occurs and where the keyframes are located.
### Advance Frame 
1. Next to the Track+ button click the Settings Icon to open the Creation Settings
1. From the dropdown make sure that “Track” mode is selected.
1. Turn off interpolation and turn on "AdvanceFrame"
1. Now each time an individual detection is drawn the frame will automatically advance to the next frame.

## Head Tail Annotations
1. Either create a new detection/track or select an existing one with “Left Click”
1. When a track is selected Head/Tail annotations can be added by either going to the “...” menu in the upper right of the Annotation View or by using keyboard Shortcuts
 * H or G Key - Create Head annotation
 * T or Y Key - Create Tail annotation
 * Q-Key - Delete current annotations



## Important Keyboard/Mouse Shortcuts
| control | description |
|--|--|
| Left Click | select track/detection |
| Right Click | toggle edit mode |
| Scroll Wheel | zoom |
| Mouse Drag | pan |
| `shift` + drag | select area to zoom |
| `Left Arrow` or `d` | previous frame |
| `Right Arrow` or `f` | next frame |
| `Up Arrow` | select previous track in list |
| `Down Arrow` | select next track in list |
| `Delete` | delete currently selected track/detection |
| `N` | create new track or detection |
| `space` | play/pause |
| `enter` | go to first frame of selected
| `H` or `G` | Create Head annotation |
| `T` or `Y` | Create Tail annotation |
| `Q` | Delete current annotations |
