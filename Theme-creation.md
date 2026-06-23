When starting SMP on Linux system, the framebuffer resolution is used to display the content in fullscreen.

In case of Windows platform, you have to define the resolution in config.ini :
```
screenWidth=854
screenHeight=480
screenDepth=16
```

# # Simplermenu_plus screens
SMP has the following screens:
- System view: Top menu for system selection. 
  - Normal mode: Fullscreen image of the current system
  - Grid mode: Mini picture of systems 
- Settings view: Used for Application settings, System configuration and ROM Configuration
- Rom list view: Used to display rom in the selected system.

# # Theme
Themes are stored in themes folder.

Each theme is stored on his own folder with a theme.ini file.
Theme.ini contains the following categories:
[GENERAL] : Baseline for all resolution
[GENERAL_****W****_****H****] where W: screen width resolution, H: screen height resolution. This category contains overriding of GENERAL for specific resolution
[__SYSTEM_NAME__] : Each system found by systems.json during Rom List generation is searched on this category during in System View

## ## Content of [__SYSTEM_NAME__]
