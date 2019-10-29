# macOS
**For testing:**
1. Select either the Dynamic or Static app scheme from the scheme selector.
2. Select `Product -> Scheme -> Edit Scheme` menus.
3. Select `Release` from the Build Configuration dropdown, then press Close.
![release build configuration](https://i.imgur.com/jpt2RTU.png)
4. By default wxWidgets' build architecture is set to a deprecated version (i386) and will not compile correctly on release mode. Follow the steps below to fix this:
   - Open `wxcocoa.xcodeproj` using the left sidebar
   - Select the Target your app scheme is using
   - Under Build Settings, change `Architectures` to anything except i386. 
   ![wxcocoa correct build configuration](https://i.imgur.com/XTeljAV.png)
5. Build and Run your app. 

**For Distribution:**
1. Select either the Dynamic or Static app scheme from the scheme selector.
2. Follow Step 4 above (unless you have already done it)
3. Press `Product -> Archive` menus. This will create a special release build, open the Archives window, and select the archive automatically.
4. In the Archives window right sidebar, press `Distribute Content`. Select `Build Products` on the popup dialog, then press Next.
![Xcode archives dialog](https://i.imgur.com/eAJQM6D.png)
5. Choose a location to write the archive, and a name for the archive. 
6. Open the folder which Xcode wrote, in the location where you told it to, and expand the `Products/Applications` Folder. Your release built application is located inside there. If you have no external libraries, you do not need the other folders it creates.
7. (**Dynamic only**) If you built with the dynamic target, you need to place the dynamic library in the correct location. 
   - Expand the frameworks folder and locate the dynamic library. Copy it.
   - Right click your app and press `Show Package Contents`
   - Open the `Contents` folder and create a new folder inside named `Frameworks` 
   - Paste the copied dynamic library into the `Frameworks` folder
8. (Optional) In the archives dialog, delete the archive (Right click -> `Delete Archive`)

# Windows
**For Testing**
1. Select `Release` for your current Platform from the dropdown in the main menu.

![Release mode dropdown](https://i.imgur.com/B3XigXH.png)

2. Run the release build in the debugger using the green triangle button. Note that debugging release-mode builds is more difficult than debug-mode builds.

**For Distribution**
1. Go to `Build -> Batch Build`
2. Check the boxes next to Release Win32 and Release x64 and press `Rebuild`
![Batch Build dialog](https://i.imgur.com/M2mGH9K.png)
3. The x86 build is located inside `Release/`, and the x64 build is located inside `x64/Release`. You should only need to distribute the .exe files.

# Linux
**For testing and Distribution**
1. Run `make clean && make release`. The resulting executable is located in `linux-build/`.