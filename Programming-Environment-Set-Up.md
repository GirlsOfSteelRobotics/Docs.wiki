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

1. [OPTIONAL] Install the Mac or Windows GitHub client application:
    * <https://desktop.github.com/>
    * On Windows, this includes the Git Shell, a very useful troubleshooting tool for Git experts
    * If setting up a team laptop, cancel out of the first-run setup for now

1. Install the latest Java SE Development Kit
    * NOTE: The Java Runtime Environment isn't enough! We need the full JDK to write Java programs.
    * <http://www.oracle.com/technetwork/java/javase/downloads/index.html>
    * Use the update feature of the Java control panel to keep up with security fixes

1. Install the Eclipse integrated development environment (IDE)
    * If using the USB drive, copy the Eclipse folder to "C:\Program Files\" or the Eclipse application to "Applications"
    * Otherwise, download from <http://www.eclipse.org/downloads/packages/>
        * NOTE: You must select "Eclipse IDE for Java Developers" to get the properly customized package
    * Run it the first time
    * When prompted to choose the workspace, leave the suggested location and select the checkbox to set it as default
    * Set some important preferences in "Windows > Preferences" or "Eclipse > Preferences"
        * In General > Workspace, turn on "Save automatically before build" (this might be the default as of Neon.2)
        * In Install/Update > Automatic Updates, turn on updates each time Eclipse is started
        * In Java > Editor > Folding, turn off the initially fold checkbox for Comments and Imports
        * In WPILib Preferences, set the team number
        * In WPILib Preferences, turn off "Auto Manage User Libraries"
    * Install the FRC plug-ins
        * Under the "Help" menu, choose "Install New Software..."
        * Click the "Add" button to the right of the "Work with" field
            * Enter the name "FRC Plug-ins"
            * Enter the location `http://first.wpi.edu/FRC/roborio/release/eclipse/` and press OK
        * The main area should update with the available plug-ins. Select all of them or just the Java plug-in.
        * Move through the rest of the installation wizard by pressing Next/Finish
        * You will get a warning about installing software that contains unsigned content. This is expected, so press OK.

1. Install support files from Cross The Road Electronics (for Talon SRX)
    * Locate on the USB drive or download the "CTRE Toolsuite Installer" for Windows or "CTRE Toolsuite Package (non-installer)" for Mac
        http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources
    * For the Mac, the USB drive has a really helpful "CTRE-Installer.command" file you can double-click to install the files
    * On Windows, start the installer, de-select the Hero C# option, leaving Lifeboat and the roboRIO-FRC options enabled

1. [OPTIONAL] Install the Driver Station and other tools
    * If you have a Windows computer, you can install the FRC Update to get:
        * FRC Driver Station
        * Smart Dashboard
        * RoboRIO Java Installer
    * If a previous year's FRC Update was installed, go to Control Panel/Programs and Features to remove it
    * Copy the installer from the USB drive or download it from <http://www.ni.com/download/first-robotics-software-2017/6492/en/>
    * A team-specific serial number is required
        * Ask a leader or mentor for the number
    * Please don't put our serial number in a public document such as this wiki
     * Provide your NI account name and password, creating one if needed

1. First-time import (clone) of projects from GitHub
    1. Start Eclipse if it's not already running
    1. From the `File` menu, choose `Import...`
    1. Open up the `Git` folder using the disclosure triangle
    1. Select `Projects from Git` and click `Next >` 
    1. Select `Clone URI` and click `Next >`
    1. In the `URI` field, enter `https://github.com/GirlsOfSteelRobotics/2017GirlsOfSteel.git`
    1. Many of the other fields are filled in based on the URI
    1. If empty, fill in the `User` and `Password` fields with your GitHub login info
    1. Enable the `Store in Secure Store` checkbox
    1. Click `Next >`
    1. Make sure the `Master` branch is checked and click `Next >`
    1. If you see an error "<directory> is not an empty directory", `Cancel` and use the import process listed next
    1. Leave the default settings and click `Next >`
    1. Make sure `Import existing Eclipse project` is selected and click `Next >`
    1. A list of projects appears. Select any you would like to have available in Eclipse.
    1. Click `Finish`

    The above process created a "git" folder in your home directory, with a "2017GirlsOfSteel" folder under it. Each of the projects in the repository are stored as a folder under the "2017GirlsOfSteel" folder.

1. Importing more team projects from GitHub

    Importing projects from the same repository that was cloned to your computer in the steps above is a little bit simpler because the files already exist on your hard drive. They've already been downloaded from GitHub with the rest of the repository and have been kept up to date with any Pull operations. Importing additional projects is just a matter of telling Eclipse to add them to your list.

    1. Start Eclipse if it's not already running
    1. From the `File` menu, choose `Import...`
    1. Open up the `Git` folder using the disclosure triangle
    1. Select `Projects from Git` and click `Next >` 
    1. Select `Existing local repository` and click `Next >`
    1. Choose `2017GirlsOfSteel` from the list and click `Next > `
    1. Make sure `Import existing Eclipse project` is selected and click `Next >`
    1. A list of projects appears. Select any you would like to have available in Eclipse.
    1. Click `Finish`

1. Add a bookmark for the Javadocs

    The WPI library (WPIlib) comes with documentation for every class and method. The details can be a little thin in some places, but it's generally a great thing to have available. The Eclipse environment is already set up to enable access to the Javadocs for the library.

    To access the documentation, hover over a class or method name and the details will appear in a yellow box. Move toward the bottom and click on the "@" icon to show the documentation in a Javadoc tab in the bottom pane of Eclipse. 

    The Javadocs are also published by WPI at the following URL for access via a web browser. I'd recommend adding it as a bookmark now so you have it handy:  
   <http://first.wpi.edu/FRC/roborio/release/docs/java/>

1. Fix build path errors

    The projects imported in the step above might all show build path errors. If you see this issue, it can be fixed by creating a temporary project based on the WPIlib templates. The process of creating a new project will define a set of build variables needed by all robot projects. Once created, the temporary project can be removed.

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
