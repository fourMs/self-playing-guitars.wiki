# Boot Image Installation

The image file can be downloaded from https://github.com/BelaPlatform/bela-image-builder/releases/. Instructions are provided to build the .img file and flash it into the sdcard from various host platforms such as linux, windows and macOS.

Detailed steps can be found [here!](https://learn.bela.io/using-bela/bela-techniques/managing-your-sd-card/#flash-an-sd-card-using-balena-etcher)

When the card is flashed, insert it into the Bela system, plug it in to your computer and [load up the IDE!](https://github.com/fourMs/self-playing-guitars/wiki/Software-Patch-Installation)




***




# Software Patch Installation

The application script has been generally written as pureData (pd) patch. The patches are created in a host computer and then uploaded to the Bela platform over a web-based interface. PureData can be downloaded from https://puredata.info/downloads. The patches created for the Interactive guitar can be found in the repository. However, the image flashed onto the SD card with the pre-installed patches can also be found in the repository.

1. Load the IDE by typing the bela IP, or http://bela.local/, at the address bar of your browser


![](https://raw.githubusercontent.com/emoninet2/InteractiveGuitar/master/documentation/IDE_01.PNG)


***

2. Click on the folder icon to create a new project. Click the button 'New Project'


![](https://raw.githubusercontent.com/emoninet2/InteractiveGuitar/master/documentation/IDE_02.PNG)


***


3. Name your project and click on the development language as PureData. Click on Create project


![](https://raw.githubusercontent.com/emoninet2/InteractiveGuitar/master/documentation/IDE_03.PNG)


***

4. Upload a file either by clicking on "Choose File", or drag and drop directly. The latter supports dragging multiple files at once, which is the easiest way to do it. There's a lot of patches to check out in the [patches-folder](https://github.com/fourMs/self-playing-guitars/tree/master/patches), or you can upload something new.

![](https://raw.githubusercontent.com/emoninet2/InteractiveGuitar/master/documentation/IDE_04.PNG)


***

5. Click the setting icon and select the project as the default project to run during boot


![](https://raw.githubusercontent.com/emoninet2/InteractiveGuitar/master/documentation/IDE_05.PNG)


***


6. Click on the 'power'-button in the bottom right corner of the IDE, unplug the USB between the Bela and computer and turn the Bela on. Then it should load up with the patch you just uploaded.