# Local Setup Process for FRC Programmers

Joseph Jackson

1. Create a personal GitHub account
 * <http://github.com/>

1. [OPTIONAL] Install the Mac or Windows GitHub client application:
 * <http://mac.github.com/>
 * <http://windows.github.com/>

1. Install Eclipse according to FRC directions
 * Follow these directions for installing Java, Eclipse, and the FRC plug-ins:  
	https://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java

1. Install support files from Cross The Road Electronics (for Talon SRX)
 * Download the CTRE Toolsuite Installer for Windows or CTRE Toolsuite Package (non-installer, ZIP file) for Mac
        http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources
 * When installing, de-select the Hero C# option, leaving Lifeboat and the roboRIO-FRC options enabled

1. [OPTIONAL] Install the Driver Station and other tools
 * If you have a Windows computer, you can install the FRC Update to get:
    * FRC Driver Station
    * Smart Dashboard
    * Wi-Fi Radio Utility
    * RoboRIO Java Installer
 * If a previous year's FRC Update was installed, go to Control Panel/Programs and Features to remove it
 * Copy the installer from Joe's USB drive or download it from http://ni.com/download/cds/view/p/id/5773/lang/en
 * A team-specific serial number is required
    * Ask a leader or mentor for the number
    * Please don't put our serial number in a public document such as this wiki
 * In case you need them, full instructions are here:
	https://wpilib.screenstepslive.com/s/4485/m/13503/l/144150-installing-the-frc-2016-update-suite-all-languages

1. Set up Eclipse Perspectives
 1. Start Eclipse if it's not already running
 1. In the upper right corner of Eclipse, find the buttons for the configured perspectives
 1. If you see "C/C++", right-click and Close the perspective
 1. Under the `Window` menu, choose `Open Perspective`, then `Other...`
 1. Choose `Java`
 1. Repeat the steps to open the Git perspective
 1. You should see the Java and Git buttons in the upper right corner now

1. First-time import (clone) of projects from GitHub
 1. Start Eclipse if it's not already running
 1. From the `File` menu, choose `Import...`
 1. Open up the `Git` folder using the disclosure triangle
 1. Select `Projects from Git` and click `Next >` 
 1. Select `Clone URI` and click `Next >`
 1. In the `URI` field, enter `https://github.com/GirlsOfSteelRobotics/2016GirlsOfSteel.git`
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

 The above process created a "git" folder in your home directory, with a "2016GirlsOfSteel" folder under it. Each of the projects in the repository are stored as a folder under the "2016GirlsOfSteel" folder.

1. Importing more team projects from GitHub

  Importing projects from the same repository that was cloned to your computer in the steps above is a little bit simpler because the files already exist on your hard drive. They've already been downloaded from GitHub with the rest of the repository and have been kept up to date with any Pull operations. Importing additional projects is just a matter of telling Eclipse to add them to your list.

 1. Start Eclipse if it's not already running
 1. From the `File` menu, choose `Import...`
 1. Open up the `Git` folder using the disclosure triangle
 1. Select `Projects from Git` and click `Next >` 
 1. Select `Existing local repository` and click `Next >`
 1. Choose `2016GirlsOfSteel` from the list and click `Next > `
 1. Make sure `Import existing Eclipse project` is selected and click `Next >`
 1. A list of projects appears. Select any you would like to have available in Eclipse.
 1. Click `Finish`

1. Add a bookmark for the Javadocs

   The WPI library (WPIlib) comes with documentation for every class and method. The details can be a little thin in some places, but it's generally a great thing to have available. The Eclipse environment is already set up to enable access to the Javadocs for the library.

   To access the documentation, hover over a class or method name and the details will appear in a yellow box. Move toward the bottom and click on the "@" icon to show the documentation in a Javadoc tab in the bottom pane of Eclipse. 

   The Javadocs are also published by WPI at the following URL for access via a web browser. I'd recommend adding it as a bookmark now so you have it handy:  
   <http://first.wpi.edu/FRC/roborio/release/docs/java/>

1. Fix build path errors

  The projects imported in the step above might all show build path errors. To fix this issue, create a temporary project based on the WPIlib templates. The process of creating a new project will define a set of build variables needed by all robot projects. Once created, the temporary project can be removed.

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

1. [LATER] Install NavX navigation board support files
  1. http://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/
