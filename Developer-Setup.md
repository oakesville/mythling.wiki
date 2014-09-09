Build Mythling from GitHub-hosted source, and run this local build on your device.

####Contents
[IDE Setup](#user-content-ide_setup)<br/>
[Build and Run](#user-content-build_and_run)<br/>  

<a name="ide_setup"/>
###IDE Setup
1. Install [Eclipse](http://www.eclipse.org) with the 
   Android [ADT Plugin](http://developer.android.com/sdk/installing/installing-adt.html).
   - The Mythling project.properties file specifies `target=android-19`, so to compile
     you'll need to install Android 4.4.2 (which can be done through the 
     [Android SDK Manager](http://developer.android.com/tools/help/sdk-manager.html) in Eclipse).

2. Get the source code.
   - Copy the Git repository URL for the Mythling master branch into the clipboard:<br/>
     `https://github.com/oakesville/mythling.git`
   - Open the Git Repositories view in Eclipse (Window > Show View > Other > Git > Git Repositories).
   - Right-click in Git Repositories view and select "Paste Repository Path or URI".
   - Click through the Git Clone wizard, accepting the defaults unless you're a contributor and
     you want non-anonymous access, or the local repository path is not correct.

<a name="build_and_run"/>
###Build and Run
1. Build the project.
   - To make getting started easy, we've committed the Eclipse .project and .classpath files.
     The settings in these files allow the mythling directory on the file system to be imported as
     as an Eclipse project.
     There's nothing environment-specific in these files so you shouldn't need to change them.
     By default Eclipse hides these files in Package Explorer view.  You can display them
     by disabling the ".* resources" filter which is accessed via the Package Explorer dropmenu 
     (the down-facing triangle icon in Package Explorer's toolbar).
   - If you've got Eclipse autobuild enabled, the project will have already been built;
     otherwise select Project > Build All from the menu or type ctrl-b.  In case Eclipse
     complains about the res directory being missing, you may need to select Project > Clean
     before building.
     
2. Run in debug mode on your device.
   - Uninstall Mythling if you've installed it through the Play Store.  Note: you'll lose
     your preference settings and they'll need to be re-entered.
   - Enable USB Debugging through the Android Settings app.  This option is located under
     Developer Options.
   - Connect your device to a USB port on the PC where you're running Eclipse.  (Some
     Samsung devices require their Kies PC software for USB connectivity.
     Other manufacturers may require their own specialized installations.)
   - In Eclipse, right click on the mythling project in Package Explorer view and select
     Debug As > Android Application.  Find and select your device under
     "Choose a running device".  (If you don't have a device or want to test a different profile
     you can create an [Android Virtual Device](https://developer.android.com/tools/devices)
     to run through the emulator).  Click OK.
   - ADT will install the Mythling APK on your device and you'll be able to step through the
     code and evaluate variables.  A good place to start with a breakpoint is in
     MainActivity.refresh().  
     


