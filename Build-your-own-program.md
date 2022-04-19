## Stay a while and listen...... How to build your own **KZP** program
![Deckard Cain](https://static.wikia.nocookie.net/diablo/images/4/4f/Deckard_Cain_D3.jpg/revision/latest/top-crop/width/360/height/360?cb=20131015114726)


### [Qml](https://doc.qt.io/qt-5/qtqml-index.html) is the language used to build programs ran inside of KZP. 
There are very technical and specific things to learn and about Qml to become a master. You won't find that here. Instead this guide will help you get started building and help you learn along the way.


## Its dangerous to go alone, get yourself some tools:
**Tools are very important**. However you have a choice in what tools you use.

![image](https://user-images.githubusercontent.com/2994631/163325461-41ec2219-d8a8-435a-a00d-6cd0cd29d76f.png)

At the minimum you need access to a web browser and a Windows or Linux PC with a few pieces of software.

Get yourself something to write code with. Sure you can use notepad or vim, or whatever you want. But you have to use something!
### Code Editor
There are many choices but a couple graphical ones are suggested below.
**The following example images will be using Qt Creator** 
- [Qt Creator](https://download.qt.io/official_releases/qtcreator/7.0/7.0.0/) download the appropriate file for your OS, run and install. (.exe or .run)
- [Visual Studio Code](https://code.visualstudio.com/) - Step to install can be found on the page
- [Notepad++](https://notepad-plus-plus.org/downloads/) - Step to install can be found on the page
- [Kate](https://kate-editor.org/) - Step to install can be found on the page

### Git The base project!
I have created a **base project** to fork from if you would like to contribute a face to the KZP home page [read here](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Contribute-your-project!).
The base project can be found at https://github.com/ProtozeFOSS/KZPBase

**Use git to either fork/clone the project or select download zip**

![image](https://user-images.githubusercontent.com/2994631/163317879-3f0572a2-690e-463b-b2e0-5273f8a7ad41.png)
You can **install** the base project (directory) or your own program by placing it in the [**AppData** location](https://doc.qt.io/qt-5/qstandardpaths.html). This is the same directory that "Set Qml" opens to in KZP.

## Load the base project in Qt Creator and in Kraken Z Playground
### In Qt Creator use the [File->Open File or Project] menu item to open the "project.pro" in the KZPBase project directory
### Use the "Set Qml" button in KZP to load the "main.qml"

Now we are loaded and running the base project. **If you have had trouble**, reread the earlier steps and make sure you understand. If you have questions please **ask for help** in discord as you might help improve this guide! 😊

![image](https://user-images.githubusercontent.com/2994631/163320771-db004740-37ee-4382-935b-28f5af47fbfb.png)

# Final message before you begin
During the reading of this tutorial you may want to reference the [documentation](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/KZP-Reference-Items) on the objects exposed from C++. 
Time to build our masterpiece! Lets pick something with some meat but small enough to attempt in a tutorial.

## This tutorial will be using the clock example (embedded clock example) to showcase the power of Qml.
If you have not, head over to the [installing examples guide](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Installing-Examples) and follow it to at least install the **Clock** example used in this tutorial.


**This road is long but you are getting to the best part...**

[![button_begin-your-quest](https://user-images.githubusercontent.com/2994631/164062354-7e3ba575-7b85-4516-bdfd-3f05262138f1.png)](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Tutorial-Quest-%231)

