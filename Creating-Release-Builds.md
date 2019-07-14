# macOS
**For testing:**
1. Select either the Dynamic or Static app scheme from the scheme selector.
2. Select `Product -> Scheme -> Edit Scheme` menus.
3. Select `Release` from the Build Configuration dropdown, then press Close.
![release build configuration](https://i.imgur.com/DQ5IqSE.png)
4. By default wxWidgets' build architecture is set to a deprecated version (i386) and will not compile correctly on release mode. Follow the steps below to fix this:
   - Open `wxcocoa.xcodeproj` using the left sidebar
   - Select the Target your app scheme is using
   - Under Build Settings, change `Architectures` to anything except i386. 
   ![wxcocoa correct build configuration](https://i.imgur.com/XTeljAV.png)
5. Build and Run your app. 

**For Distribution:**
1. Follow Step 4 above (unless you have already done it)
2. Press `Product -> Archive` menus. This will create a special release build, open the Archives window, and select the archive automatically.
3. In the Archives window right sidebar, press `Distribute Content`. Select `Build Products` on the popup dialog, then press Next.
![Xcode archives dialog](https://i.imgur.com/eAJQM6D.png)
4. Choose a location to write the archive, and a name for the archive. 
5. Open the folder which Xcode wrote, in the location where you told it to, and expand the `Products/Applications` Folder. Your release built application is located inside there. If you have no external libraries, you do not need the other folders it creates.
6. (Optional) In the archives dialog, delete the archive (Right click -> `Delete Archive`)

# Windows
Information coming soon

# Linux
Information coming soon