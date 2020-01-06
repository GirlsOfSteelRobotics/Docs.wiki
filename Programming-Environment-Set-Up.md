# Setup Process for FRC Programmers

Joseph Jackson

The official FIRST documentation for installing the FRC programming tools is a bit convoluted and time consuming. I've created a streamlined process for Girls of Steel by:
  * downloading and unpacking all the files ahead of time,
  * focusing only on Java and the third-party libraries we rely on,
  * writing scripts to automate many of the steps on the Mac, and
  * adding steps for using GitHub to share code.

***

1. Obtain a USB drive with all the installers
    * See Joe or the Programming Lead to borrow one. The contents of the drive are documented on the [[Software installers kept on USB Drive]] page.

1. Follow the steps specific to your platform of choice
    1. macOS (the red pill)
        1. Open the `Mac` folder on the USB drive
            * There's no need to make a copy of the folder unless others are waiting for a flash drive
        1. Drag `Visual Studio Code` to your Applications folder
            * As a shortcut, you can drop it on the `Applications alias` found in the Mac folder
            * If prompted, choose to `Replace` any older version
        1. Drag `GRIP` to your Applications folder, same as above
        1. Launch (double-click) the `WPILib-Installer.command` script
            * A Terminal window will open to show the progress as the script runs
            * Confirm there aren't any error messages; If so, show them to Joe
            * Close the Terminal window after you see the `[Process completed]` message
            * If you see an error "cannot be opened because the developer cannot be verified", take these steps:
                * Open `System Preferences` from the Apple menu
                * Go to the `Security & Privacy` preference pane
                * Switch to the `General` tab
                * Click the `Open Anyway` button, if present
                * Back in the error dialog, click `Cancel`
                * Let the install script finish, but be sure to run it again to complete any canceled steps
        1. Launch (double-click) the `CTRE-Installer.command` script
            * A Terminal window will open to show the progress as the script runs
            * Confirm there aren't any error messages; If so, show them to Joe
            * Close the Terminal window after you see the `[Process completed]` message

    1. Windows (the blue pill)
        1. On Windows, ... _need to fill in details on a good Git package for Windows. Maybe https://git-scm.com/download/win?_

1. Install the latest Java SE Development Kit
    * NOTE: The Java Runtime Environment isn't enough! We need the full JDK to write Java programs.
    * Run the installer on the USB drive or download from <http://www.oracle.com/technetwork/java/javase/downloads/index.html>
    * Periodically use the update feature of the Java control panel to keep up with security fixes

1. Install the Eclipse integrated development environment (IDE)
    * If using the USB drive, copy the Eclipse folder to "C:\Program Files\" or the Eclipse application to "Applications"
    * Otherwise, download from <http://www.eclipse.org/downloads/packages/>
        * NOTE: You must select "Eclipse IDE for Java Developers" to get the properly customized package
    * Run it the first time
    * When prompted to choose the workspace, leave the suggested location and select the checkbox to set it as default
    * Install the FRC plug-ins
        * Under the "Help" menu, choose "Install New Software..."
        * Click the "Add" button to the right of the "Work with" field
            * Enter the name "FRC Plug-ins"
            * Enter the location `http://first.wpi.edu/FRC/roborio/release/eclipse/` and press OK
        * The main area should update with the available plug-ins. Expand the list and select the plug-in for Java.
        * Move through the rest of the installation wizard by pressing Next/Finish
        * You will get a warning about installing software that contains unsigned content. This is expected, so press OK.
    * Set some important preferences in "Windows > Preferences" or "Eclipse > Preferences"
        * In General > Workspace > Build, turn on "Save automatically before build"
        * In Install/Update > Automatic Updates, turn on updates each time Eclipse is started
        * In Java > Editor > Folding, turn off the initially fold checkbox for Comments and Imports
        * In WPILib Preferences, set the team number
        * In WPILib Preferences, turn off "Auto Manage User Libraries"

1. Install support files from Cross The Road Electronics (for Talon SRX)
    * On the Mac:
        * If you have the USB drive, launch the `CTRE-Installer.command` file, an installer written by Girls of Steel
        * Otherwise, download the `CTRE Phoenix Framework (no installer) package.zip` from <http://www.ctr-electronics.com/hro.html#product_tabs_technical_resources>
        * Open (expand) the zip file and follow the instructions in the README file
    * On Windows: 
        * Locate on the USB drive or download the `CTRE Phoenix Framework Installer` from <http://www.ctr-electronics.com/hro.html#product_tabs_technical_resources>
        * Run the installer, de-selecting the Hero C# option, leaving Lifeboat and the roboRIO-FRC options enabled

1. [WINDOWS ONLY] Install the Driver Station and other tools
    * If you have a Windows computer, the FRC Update will provide:
        * FRC Driver Station
        * Smart Dashboard
    * If a previous year's FRC Update was installed, go to Settings > Apps and uninstall it
    * Run the installer from the USB drive or download it from <http://www.ni.com/download/first-robotics-software-2017/6492/en/>
    * A team-specific serial number is required
        * Ask a leader or mentor for the number
        * Please don't put our serial number in a public document such as this wiki
    * Provide your NI account name and password, creating one if needed

1. [WINDOWS ONLY] Install the FRC Radio Configuration Utility
    * Run the installer from the USB drive or download the latest version from <https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144986-programming-your-radio#download_the_software>

1. First-time import (clone) of projects from GitHub
    1. Start Eclipse if it's not already running
    1. From the `File` menu, choose `Import...`
    1. Open up the `Git` folder using the disclosure triangle
    1. Select `Projects from Git` and click `Next >` 
    1. Select `Clone URI` and click `Next >`
    1. In the `URI` field, enter `https://github.com/GirlsOfSteelRobotics/2018GirlsOfSteel.git`
    1. Many of the other fields are filled in based on the URI
    1. If empty, fill in the `User` and `Password` fields with your GitHub login info
    1. Enable the `Store in Secure Store` checkbox (if on your personal laptop as opposed to a team laptop)
    1. Click `Next >`
    1. Make sure the `Master` branch is checked and click `Next >`
    1. If you see an error "<directory> is not an empty directory", `Cancel` and use the import process listed next
    1. Leave the default settings and click `Next >`
    1. Make sure `Import existing Eclipse project` is selected and click `Next >`
    1. A list of projects appears. Select any you would like to have available in Eclipse.
    1. Click `Finish`

    The above process created a "git" folder in your home directory, with a "2018GirlsOfSteel" folder under it. Each of the projects in the repository are stored as a folder under the "2018GirlsOfSteel" folder.

1. Importing more team projects from GitHub

    Importing projects from the same repository that was cloned to your computer in the steps above is a little bit simpler because the files already exist on your hard drive. They've already been downloaded from GitHub with the rest of the repository and have been kept up to date with any Pull operation. Importing additional projects is just a matter of telling Eclipse to add them to your list.

    1. Start Eclipse if it's not already running
    1. From the `File` menu, choose `Import...`
    1. Open up the `Git` folder using the disclosure triangle
    1. Select `Projects from Git` and click `Next >` 
    1. Select `Existing local repository` and click `Next >`
    1. Choose `2018GirlsOfSteel` from the list and click `Next > `
    1. Make sure `Import existing Eclipse project` is selected and click `Next >`
    1. A list of projects appears. Select any you would like to have available in Eclipse.
    1. Click `Finish`

1. Add a bookmark for the Javadocs

    The WPI library (WPIlib) comes with documentation for every class and method. The details can be a little thin in some places, but it's generally a great thing to have available. The Eclipse environment is already set up to enable access to the Javadocs for the library.

    To access the documentation, hover over a class or method name and the details will appear in a yellow box. Move toward the bottom and click on the "@" icon to show the documentation in a Javadoc tab in the bottom pane of Eclipse. 

    The Javadocs are also published by WPI at the following URL for access via a web browser. I'd recommend adding it as a bookmark now so you have it handy:  
   <http://first.wpi.edu/FRC/roborio/release/docs/java/>

1. Create a personal GitHub account
    * <http://github.com/>
    * If you already have one for school, there's no need to create another
    * Ask Joe or the Programming Lead to invite your GitHub account to the Contributors team for Girls of Steel
    * See your e-mail to accept the invitation
    * You can now push changes to GitHub to share them with the rest of the team