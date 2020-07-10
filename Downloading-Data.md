After creating/modifying annotations or running pipelines the data may be exported through two methods:
* File Browser Data Download
* Annotation Viewer Download

## Annotation Folder Structure

An annotation folder in VIAME-Web will consist of three main components:
* **Source Data** - The image-sequence files or video used in the annotation.
* **Detections File** - The current detections/tracks for the annotation which are stored in either a CSV format or JSON
    * After the first edit to a project, the data will be stored in JSON, when downloading the current detection it will **always be downloaded in .csv format**
* **Auxiliary Folder** - Backups of the detection file each time a save is done.

## File Browser Data Download
Data can be downloaded directly from the FileBrowser by clicking the checkmark to the left of a folder.  This allows you to download the source images/video, the current detection file converted to .csv or everything including all backups of the detection files.  
[[/images/FileBrowser/DownloadFiles.png| Run Pipelines Menu]]


## Annotation Viewer Download
Within the annotation viewer itself there is the option to download the same data in the file browser.

These options are explained in **[[Navigation Bar | UI Navigation Bar]]**

<img src="https://raw.githubusercontent.com/wiki/VIAME/VIAME-Web/images/UIView/NavBarHighlight.png" width="400px">
[[/images/NavBar/Navbar.png| Navigation Bar]]
