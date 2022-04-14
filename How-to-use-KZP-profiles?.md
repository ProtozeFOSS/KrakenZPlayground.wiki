# Profiles

Profiles are loaded automatically at the start of KZP and are changes are saved automatically on the close of KZP.
Future releases will add more flexibility to profiles, for now they are basic.

## Specifying the profile to load from CLI
**Useful for scripts and power users** -
You can pass the name of a profile to load when starting the KZP application.
  - insert image of this on linux 

You might ask Profile(s)? I only have default. Yes profiles must be added manually.
## Manually adding a profile to settings.json
* Locate your settings.json file - this is in the [AppDataLocation](https://doc.qt.io/qt-5/qstandardpaths.html) directory of your platform.
* open the settings files and add a new profile object matching Default. Be very careful to not remove or **break** default.
   *  **KZP will wipe data aggressively so make a copy of your settings.json before changes!**
* load or switch to the profile using the system tray menu 
   * ![image](https://user-images.githubusercontent.com/2994631/163458425-cf669f36-05e5-4c03-84ad-6ed03e4abe1a.png)
* make the changes to your new profile and close the KZP to save the settings.

## Set the startup profile
* (optionally) set the new profile as the startup profile
   * Picture of startup profile being set to something other than default


## how to have KZP set only partial values (aka app only) when switching between profile
   - insert image of KZP profile with no "krakenzdriver" object variables defined.
