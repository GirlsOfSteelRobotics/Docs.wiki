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

1. Set up Eclipse Perspectives
 1. In the upper right corner of Eclipse, find the buttons for the configured perspectives
 1. If you see "C/C++", right-click and Close the perspective
 1. Under the Window menu, choose Open Perspective, then Other...
 1. Choose Java
 1. Repeat the steps to open the Git perspective
 1. You should see the Java and Git buttons in the upper right corner now

1. Import the existing team projects from GitHub
 1. Start Eclipse if it's not already running
 1. From the File menu, choose Import...
 1. Open up the Git item using the disclosure triangle
 1. Select Projects from Git 
 1. Select GitHub as the source
 1. Click Next >
 1. Enter "2016GirlsOfSteel" into the search field and click Search
 1. Select this item from the list:
   GirlsOfSteelRobotics/2016GirlsOfSteel
 1. Click Next >
 1. Make sure the Master branch is checked
 1. Click Next >
 1. Leave the default settings
 1. Click Next >
 1. The "Working Directory" should be selected, showing "git/2016GirlsOfSteel" under your home directory
 1. Click Next >
 1. A list of projects appears. Make sure they're all selected.
 1. Click Finish

 The above process created a "git" folder in your home directory, with a "2016GirlsOfSteel" folder under it. Each of the projects that were imported exist as a folder under the "2016GirlsOfSteel" folder.

1. Add a bookmark for the Javadocs

   The WPI library (WPIlib) comes with documentation for every class and method. The details can be a little thin in some places, but it's generally a great thing to have available. The Eclipse environment is already set up to enable access to the Javadocs for the library. (The older Netbeans environment required manual steps.)

   To access the documentation, hover over a class or method name and the details will appear in a yellow box. Move toward the bottom and click on the "@" icon to show the documentation in a Javadoc tab in the bottom pane of Eclipse. 

   The Javadocs are also published by WPI at the following URL for access via a web browser. I'd recommend adding it as a bookmark now so you have it handy:  
   <http://first.wpi.edu/FRC/roborio/release/docs/java/>

1. [NO LONGER DOING THIS] ~~Install extra GitHub support in Eclipse~~
 1. ~~Help > Install New Software…~~
 1. ~~In the "Work with:" pop-up, select "Mars - http://download.eclipse.org/releases/mars"~~
 1. ~~In the filter text box, enter "github" and press return~~
 1. ~~That should reveal a single package. Check the box in front of:~~  
   ~~Eclipse GitHub integration with task focused interface~~
 1. ~~Press Next a few times and then Finish to complete the installation~~
 1. ~~When prompted, restart Eclipse to enable the new software~~

1. [THIS BUG WAS FIXED] ~~Fix build path errors~~

  ~~The project imported in the step above all show build errors. To fix this issue, create a temporary project based on the WPIlib templates. The process of creating a new project will define a set of build variables needed by all robot projects. Once created, the temporary project can be removed.~~

 1. ~~Create a temporary FRC Java project~~
    1. ~~From the File menu, choose New...~~
    1. ~~In the submenu, choose Project (NOT Java Project!)~~
    1. ~~Open WPILib Robot Java Development~~
    1. ~~Select Example Robot Java Project~~
    1. ~~Click Next >~~
    1. ~~The Select Example Project to Create wizard opens~~
    1. ~~Choose GearsBot, click Next >~~
    1. ~~Enter the Project Name "temp"~~
    1. ~~Click Finish~~
    1. ~~All (or at least most) of the errors should disappear after a minute~~
 1. ~~Now delete the "temp" project:~~
    1. ~~Right-click on "temp" ~~
    1. ~~Select Delete from the pop-up menu~~
    1. ~~IMPORTANT: enable the "Delete project contents on disk" option to clean up the unneeded files~~
    1. ~~Click OK~~
