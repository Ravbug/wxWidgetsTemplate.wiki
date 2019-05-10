# Renaming the output Executables

### macOS
1. Open `mac.xcodeproj` 
2. Select the top level item `mac` in the left sidebar, then press General, and expand the side pane
3. Select `macDynamic` or `macStatic` and press Enter.
4. Type the new name. You can exclude the words 'dynamic' or 'static' from the new name.
5. Repeat for the other target.
6. Build the app to ensure that it works.
![Highligting a renamed macDynamic in the Xcode interface](https://i.imgur.com/5Fs8qWy.png)

### Windows
Information coming soon

### Linux
1. Open `compile-linux.sh` in a plain-text editor
2. On line 3, set `name=` to a new name of your choosing
3. If you have already compiled the app with the old name, navigate to `wxWidgets/build/linux` and delete the `app` folder.