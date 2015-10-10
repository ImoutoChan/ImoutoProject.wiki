# Installation

No action required. Just unzip the application to any directory and use.  
Program works correctly only while **Imouto Service** is running.

# Functionality

## Hotkeys

**T** — tags edit window  
**WHEEL** — scroll  
**CTRL+WHEEL** — zoom

## Main window

![Main window](https://dl.dropbox.com/s/992xbjneybgbklj/2015-10-10_16-42-23.png)

Parts:  
1. Filter part  
2. Tags of selected image  
3. Information of selected image  
4. Menu buttons  
5. Information of current filtered set  

### Filter part

Combobox allows you to select specific collection to search. It's look in all collection by default.

Tag search:  
![Main window](https://dl.dropbox.com/s/rawpg2e8krsfncl/2015-10-10_16-48-28.png)

Adding tag to search with value:  
![Main window](https://dl.dropbox.com/s/byz7v6clq1rvk2v/2015-10-10_16-49-09.png)

Currently selected tags:  
![Main window](https://dl.dropbox.com/s/80k65rfgcg8c66d/2015-10-10_16-48-47.png)  

Click on tag to delete it, click on minus right to tag, to toggle "excluded" search for this tag

### Tags of selected image

Tags are shown like in **Imouto Viewer**. You can click on tag to add it to search.

### Information of current filtered set
Total is the number of found tags with current filter. Loaded shows the number of currently loaded images

## Tags edit

Select images and press T to call this menu.

![Tags edit](https://dl.dropbox.com/s/sltd6ure0qrua03/2015-10-10_17-00-21.png)

Here you can select many tags and save it to all selected images. Also you can create new tag by clicking "CREATE" button.

## Collection management

Press Collection button to call this panel.
Here you can configure your collections. Information is stored in **Imouto Service** db. 

![Collections management](https://dl.dropbox.com/s/2sxssqr62v1ml17/2015-10-10_17-04-35.png)  
![Collections management](https://dl.dropbox.com/s/1d8ehhiiqoqlobv/2015-10-10_17-13-27.png)

1. Here you can select, create, rename, or delete your collection.
2. Here you can create sources for your collection. After save and restart of **Imouto Service**, service is going to start monitoring this folder. When it see files with supported extensions, it process it and move to Destination folder.
3. Here you can configure the source. 
  "Check hash in name" tell to program, that program must check hash in filename before moving. If hash not recognized or incorrect, than file will be moved to special folder (can be configured in destination folder config).
  Check format trying to open image file by internal tool. If it is failed, then file moving to special folder.
  If supported formats is empty, then all files will be processed.
4. Configuration of destination folder. In this folders all images from current collection will be stored. Subfolders can be created to prevent storing images in one folder. 

## Settings

![Settings](https://dl.dropbox.com/s/xner6pmykprfg1l/2015-10-10_17-17-12.png)

In settings you can choose color theme. If "Show preview on select" is on, then gif and webm files can be played while selected.