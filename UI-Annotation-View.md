## Annotation View
<img src="https://raw.githubusercontent.com/wiki/VIAME/VIAME-Web/images/UIView/AnnotationViewHighlight.png" width="400px">

The Annotation View is where images an the annotations reside.  Annotations have different states and properties based on the current mode.
**Left Click** - this will select an annotation and highlight cyan
**Right Click** - select an annotation and place it in editing mode allowing to edit existing geometry or create new ones

* **Default Mode** - In the default mode the annotation will have bounds associated with it as well as a text name for the type and an associated confidence level.  The color and styling will match what is specified in the TypeList Settings.  There are additional modes which can be toggled on and off in the [[Edit Bar | UI Edit Bar]].
* **Selected Annotation** - selected annotations are cyan in color
    * [[/images/TrackSelectedMode.png| Track Selected Mode]]
* **Editing Annotation** - Editing annotations are cyan in color and provide handles to resize the annotation as well as a central handle to move the annotation to different spot.
    * [[/images/TrackEditMode.png| Track Edit Mode]]
* **Creating Annotation** - Creating an annotation requires clicking and dragging the mouse.  When the AnnotionView is ready to create the annotation the mouse will turn into a crosshair.
    * [[/images/TrackCreationCrosshair.png| Track Creation Crosshiar]]
* **Interpolated Annotation** - If an annotation has interpolation and the current frame isn't a keyframe it will appear slightly faded and will become a keyframe if the user edits the size or position
    * [[/images/InterpolatedEditing.png| Interpolated Editing]]



