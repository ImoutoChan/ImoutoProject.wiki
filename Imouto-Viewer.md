# Installation
No action required. Just unzip the application to any directory and use.

## File association
If you want to open all file with specific extension with ImoutoViewer, you can click with right mouse by any supported file -> Open With -> Choose another app. Select ImoutoViewer and check the checkbox "Always use this app for * files".

# Functionality

## Hotkeys

**F11**, **ALT+ENTER** — toggle fullscreen mode  
**T** — show/hide tags  
**N** — show/hide notes  
**F** — fix current zoom  
**R**, **L** — rotate image right and left  
**S** — open settings  
**UP**, **DOWN** — next/previous folder  

**WHEEL** — if image has vertical scrollbar — vertical scrolling  
          — if hasn't — next/previous images  
**ALT+WHEEL** — horizontal scrolling  
**CTRL+WHEEL** — zoom in/out  
**SHIFT+WHEEL** — next/previous images  
**LEFTCLICK** — next image  
**RIGHTCLICK** — previous image  
**MIDDLECLICK** — open "open with" panel

Also, you can you drag&drop from and to main window.

## Main window

![Main window](https://dl.dropbox.com/s/nbnqdrte0nn2hel/2015-10-09_10-37-29.png)

Parts:

1. Filename
2. Current zoom
3. Current number/total images in current folder
4. Current number/total folders
5. Actions

## Tags
Works only if Imouto Service is currently running.

![Tags](https://dl.dropbox.com/s/lt5w3uo6fzc97z0/2015-10-09_10-48-16.png)

Parts:

1. Source of tags (if all sources have some tags, they showing only once in "Common" source.
2. Tags. Color indicate tag type.
3. You can add existed tags to image:
![Adding tags](https://dl.dropbox.com/s/q17xdrslnhuupq7/2015-10-09_10-52-10.png)

Or create one:
![Adding tags](https://dl.dropbox.com/s/k6558bhapx1zpoe/2015-10-09_10-53-42.png)

## Edit with
Call this panel by either clicking on top menu button or on middle mouse while cursor in image frame.
Application will search for editing programs and add them to menu.

![Edit with](https://dl.dropbox.com/s/1t0jm8tdevtdw40/2015-10-09_10-55-03.png)

## Settings

![Settings](https://dl.dropbox.com/s/k741o96xuu2e741/2015-10-09_10-56-51.png)

1. Resize modes
2. Folder loading rules, if checked:
  
  Cur - loading parent folder of opened image  
  AllSub - loading subfolders with any depth  
  Sub - Loading only one level subfolders  
  Pre - loading one parent level folders of current, subfolders of them follow flags above  
  AllPre - loading all levels parent, subfolders of them follow flags above  

3. Sorting settings
4. Color scheme settings
5. Slideshow settings
6. Tags/notes settings

## Other functions

### Drag&Drop
Image in main windows can be dragged from window (file mode). 
You also can drop folders, files to application. 
If you drop:
* 1 file — application will load all files in parent folder of it for navigation
* several files/one or many folders — application will load only this files for navigation

### Slideshow
Automatically changes current image to next in time interval from settings. 

### Fixed zoom
With fixed zoom application save zoom while image navigation. 