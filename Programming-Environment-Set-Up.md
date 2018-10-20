# Local Setup Process for FRC Programmers

Joseph Jackson

The official FIRST documentation for installing Java, Eclipse, and the FRC plug-ins is a bit convoluted so the steps relevant to Java programmers are summarized below. If these instructions aren't clear enough, feel free to use the official docs instead:  
  * You shouldn't need these links; let Joe know if the summary below is missing something
  * <https://wpilib.screenstepslive.com/s/4485/m/13503/l/599679-installing-eclipse-c-java>
  * <https://wpilib.screenstepslive.com/s/4485/m/13503/l/599670-installing-the-frc-2017-update-suite-all-languages>

1. Obtain a USB drive with all the installers
    * **The instructions below point to download sites for each step, but it will save a lot of time to use the USB drive that has everything downloaded for you.** See Joe to borrow one. The contents are documented on the [[Software installers kept on USB Drive]] page.

1. Create a personal GitHub account
    * <http://github.com/>
    * If you already have one for school, there's no need to create another

1. [OPTIONAL] Install the command line tool for Git:
    * Note: I'm no longer recommending the [GitHub Desktop Client](https://desktop.github.com/) since the latest version doesn't include Git Shell or other command line tools
    * On the Mac, open a Terminal window and run `xcode-select --install` and install the developer command line tools
    * On Windows, ... _need to fill in details on a good Git package for Windows. Maybe https://git-scm.com/download/win?_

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

1. Fix build path errors

    The projects imported in the step above might all show build path errors. If you see this issue, it can be fixed by creating a temporary project based on a WPIlib template. The process of creating a new project will define a set of build variables needed by all robot projects. Once created, the temporary project can be removed.

    1. Create a temporary FRC Java project
        1. From the File menu, choose New...
        1. In the submenu, choose Project (NOT Java Project!)
        1. Open WPILib Robot Java Development
        1. Select Example Robot Java Project
        1. Click Next >
        1. The Select Example Project to Create wizard opens
        1. Choose GearsBot, click Next >
        1. Enter the Project Name "temp"
        1. Click Finish
        1. All (or at least most) of the errors should disappear after a minute
    1. Now delete the "temp" project:
        1. Right-click on "temp" 
        1. Select Delete from the pop-up menu
        1. IMPORTANT: enable the "Delete project contents on disk" option to clean up the unneeded files
        1. Click OK
