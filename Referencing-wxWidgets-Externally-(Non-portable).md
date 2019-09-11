If you do not want to store wxWidgets within your repository, simply delete the `wxWidgets` folder in the repository root. Then follow the instructions below to link your external wxWidgets install to the template.

# macOS
1. Open `mac.xcodeproj` in the template repository root.
2. Select `wxocoa.xcodeproj`, `wxcocoa.xcconfig`, `wxdebug.xcconfig`, and `wxrelease.xcconfig` in the left sidebar
3. In the inspector in the right sidebar, select `Absolute Path` (or a different option that is more suitable).
![Location dropdown screenshot](https://i.imgur.com/QQzVls2.png)
4. Click the miniature folder button, then select `your wxWidgets folder/build/osx/`
![Mini folder button](https://i.imgur.com/CbrPitI.png)
5. Select `mac` (top level item) in the left sidebar. Press the Build Settings tab, then scroll to the bottom of the page. 
6. Select the `WXROOT` row, then change the path to where wxWidgets is located on your Mac.
![Xcode Build Settings screenshot](https://i.imgur.com/GksOh9d.png)
7. Select your Dynamic target. Open the General tab, then press the `+` under `Embedded Binaries`. Select `libwx_osx_cocoa.dylib` from the dropdown menu. Repeat this for `Linked Frameworks and Libraries`.
![Embedded binaries and Linked Libraries selection](https://i.imgur.com/7xFeOm8.png)
8. Select your Static target. Under Linked Frameworks and Libraries, press the `+` button, then select `libwx_osx_cocoa_static.a` from the dropdown.
![Linked libraries](https://i.imgur.com/3CzO9Os.png)
9. Compile and run both the Static and Dynamic configurations for your app. They should compile successfully now.

# Windows
Information coming soon.

# Linux
Information coning soon.