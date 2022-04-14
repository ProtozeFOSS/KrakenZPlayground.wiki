# Setting KZP to open on computer start
Usually a toggle is found in the application and the user can even choose to start the application in background mode (our default) or open the main window. **This will come down the road** but in the meantime it is easy to add it to startup yourself. On windows this even allows setting KZP to open before NZXT CAM software.

### Setup KZP open on windows startup - based on this [guide](https://www.lifewire.com/add-startup-programs-on-windows-10-4801897)
- Open run dialog using **'Windows Key' + 'r'**
- type '**shell:startup**'
- A file explorer will open, in the AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup folder
- Right click in the folder and choose [**New->Shortcut**] from the context menu.
- Follow the shortcut dialog instructions, selecting the KZP binary from where you placed it on your machine.
- (optionally) disable open on startup in CAM application, and then add a shortcut for CAM to this location.
   - KZP will now open before CAM and they will run side by side without trouble

<img src="https://user-images.githubusercontent.com/2994631/163491778-f01fca78-d2ee-4dcc-8d17-60f7ed48306e.png" height=400>




## Instructions for Ubuntu