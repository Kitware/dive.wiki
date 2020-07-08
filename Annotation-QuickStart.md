[Single Frame Detections](#single-frame-detections) - creating multiple detections on a single image frame quickly
Next to the +Track button click the Settings Icon to open the Creation Settings

[Track Annotations](#track-annotations) - How to quickly create track annotations for a video or image sequence
* [Interpolation Mode](#interpolation-mode) - fastest and easiest way to generate track annotations
* [Advance Frame](#advance-frame) - This mode keeps you editing the same track while automatically advancing the frame each time a detection is drawn.  In most cases the interpolation mode will be preferred.

[Head/Tail Annotations](#head-tail-annotations)

[Important Keyboard Shortcuts](#important-keyboard-and-mouse-shortcuts)

## Single Frame Detections
1. Click the Settings wheel next to the '+Track' Icon
   1. [[/images/CreationMode/AddTrackButton.png| Settings Icon]]
1. From the dropdown choose “Detection” mode.
   1. [[/images/CreationMode/CreationModeDetectionSettings.png| Detection Settings]]
1. Choose a type from the dropdown or type a name that you want all detections to inherit.  If the type doesn't exist just type the name to create a new one.  You should see the "+Detection" button change color to match the type.  Now if you hover over the button it will display the default type.
   1. [[/images/CreationMode/CreationModeTrackType.png| Detection Settings]]
1. Turn on continuous mode if you would like to keep dragging the mouse to create detections.
1. Create your first detection by clicking and dragging to generate a rectangle.
1. If you are in continuous mode just click and drag again to create the next detection
1. Otherwise edit the detection and then hit the “N” key on the keyboard or click on detection to create another detection.
### Single Detection Mode Demo
The Demo below shows how to use Detection mode to quickly create numerous detections of the same type.

 [[/videos/CreationModes/CreationModeDetection.gif| Detection Mode Demo]]
## Track Annotations
### Interpolation-Mode
1. Next to the "+Track" button click the Settings Icon to open the Creation Settings
1. From the dropdown make sure that “Track” mode is selected.
1. Also ensure that interpolation is turned on.
   1. [[/images/CreationMode/CreationModeInterpolate.png| Interpolate Settings]]
1. Either click “+Track” or hit “N” on the keyboard to create the initial track.
1. You can now advance through frames and an outline of the previous annotation will remain.  You can advance either by using Left Arrow/Right Arrow or clicking on the timeline to a specific position.
1. To set another frame you only need to move or resize the transparent annotation.
1. There are controls on for the currently selected track to add/remove keyframes.  The “Star” icon will allow you to add and remove keyframes.  The "interpolate icon" (two overlapped dashed rectangles) will turn on/off interpolation for the current region you are in.
   1. [[/images/CreationMode/InterpolateTrackSettings.png| Interpolate Track Settings]]
1. During editing there is a view within the event viewer which allows you to see where interpolation occurs and where the keyframes are located.
   1. [[/images/Timeline/EventViewerInterpolatedTrack.png| Interpolate Event Viewer]]
### Interpolation Mode Demo
The Demo below shows how to use Interpolation mode to quickly crate tracks for objects through a video/image-sequence.

 [[/videos/CreationModes/CreationModeInterpolation.gif| Detection Mode Demo]]


### Advance Frame 
1. Next to the "+Track" button click the Settings Icon to open the Creation Settings
1. From the dropdown make sure that “Track” mode is selected.
   1. [[/images/CreationMode/CreationModeAdvanceFrame.png| Interpolate Settings]]
1. Turn off interpolation and turn on "AdvanceFrame"
1. Now each time an individual detection is drawn the frame will automatically advance to the next frame.
### Advance Frame Mode Demo
The Demo below shows how to use AdvanceFrame mode to travel through the video while creating annotations.

 [[/videos/CreationModes/CreationModeAdvanceFrame.gif| Detection Mode Demo]]

## Head Tail Annotations
1. Either create a new detection/track or select an existing one with “Left Click”
1. When a track is selected Head/Tail annotations can be added by either going to the “...” menu in the upper right of the Annotation View or by using keyboard Shortcuts
 * H or G Key - Create Head annotation
 * T or Y Key - Create Tail annotation
 * Q-Key - Delete current annotations

   1. [[/images/head_tail_menu.png| Head/Tail Menu]]
1.  After entering head/tail annotation mode the cursor becomes a crosshair and the the head or tail can be placed.
1.  Once the first marker is placed it automatically transitions to the second marker.  (If you start with head, the second one will be the tail and vice versa if you start with tail)
Notes:

* You can also start with the tail: tap `t` (or `y`)
* You don't have to place both markers.  Press any of `g`, `h`, `t`, or `y` to exit head/tail annotation mode.  Your cursor will change back to a pointer.
* You can modify an existing head/tail marker by tapping the corresponding key.  If you place one marker and the other already exists, you will not be automatically prompted to place the second.
* **To Delete a head/tail pair**, select a detection with existing markers and tap `q`.
* When a track is selected, a meatball menu will appear in the top-right corner of the annotation window.  All hotkey controls are also available on that menu.

## Fish Head Tail Demo
 [[/videos/HeadTailAnnotation.gif| Head Tail Annotation Demo]]


## Important Keyboard and Mouse Shortcuts
[[In-Depth Mouse/Keyboard Shortcuts | Mouse Keyboard Shortcuts]]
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
