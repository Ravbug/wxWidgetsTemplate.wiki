Follow these instructions to remove compiled and other generated data these projects create as you use them. 

## macOS
1. Open `mac.xcodeproj` in the template root.
2. Press `Product -> Clean Build Folder` (or press Command+Shift+K)

## Windows
Removing compiled app data:
1. In Visual Studio, Press the `Build -> Clean Solution` menus, or right click your solution in the solution explorer and press `Clean Solution`.

Removing compiled library data:
1. Open `wxWidgets\build\msw\` and open the SLN that you used to build the library, when following the steps [here](https://github.com/Ravbug/wxWidgetsTemplate/wiki/Building-the-Projects).
2. In Visual Studio, Press the `Build -> Clean Solution` menus.
![Location of the Clean Solution menu](https://i.imgur.com/wmKX25z.png)

## Linux
Removing compiled app data:
1. Run `make clean`

Removing compiled library data:
1. Run `make clean-library`

Once you follow these steps, you can delete the template project folder.