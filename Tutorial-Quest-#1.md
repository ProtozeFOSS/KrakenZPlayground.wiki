# Getting started
I already know what we are building, I know what it looks like because I planned for what it **will be** and now need to make it.

### In a single sentence our tutorial is:
```An animated clock that changes what background is displayed based on the time of day.```

Another clock? Yeah, but this clock will teach you the basic building blocks that lead to much cooler projects!

## Big concepts covered in tutorial #1
* Basic Items (Item, AnimatedImage)
* Basic properties (reading and setting)
* Basic integration of Javascript (using Javascript [Date](https://www.w3schools.com/js/js_dates.asp) object)
* Basic integration of AppController and a slot (signal handler)
* Basic State management and transition
* Integration of custom Qml objects

## The short take away
The [**Clock example**](https://github.com/ProtozeFOSS/KrakenZPlayground/tree/main/examples/Clock) that you previously [downloaded and installed](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Installing-Examples) will be placed over an animated background. The clock is an embedded/child Qml object to the **scene**. This [Qml Scene](https://doc.qt.io/qt-5/qtquick-visualcanvas-scenegraph.html) is your applications _world_. The _Animated Image_ is a child of the scene as well. Using the [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) item we will show one of 2 animated backgrounds. The backgrounds could be whatever your imagination leads to but will simply be GIF animations playing on repeat for this tutorial.




