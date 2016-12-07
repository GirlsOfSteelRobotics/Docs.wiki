## Introduction

There are really several tasks related to vision processing.  First, you need to hook up the camera and get information from it.  Then, you want to process the images in some useful way.

## Important Facts

Here I will put lessons we've learned so far about camera and image processing.  If this gets long, it can get its own wiki page:
* There needs to be a point light mounted RIGHT NEXT to the camera on the robot, or the reflectance on the tape is not visible.  

## 2016 Vision Updates

For the 2016 game, WPI has introduced a new tool for vision processing: the Graphically Represented Image Processing (GRIP) engine. Read over these documents to get started:

* The official FRC documentation is a good starting point to see what the tool can do and how to use it:
https://wpilib.screenstepslive.com/s/4485/m/50711
* Installers and documentation are available from the GRIP project site. See the links in:
https://github.com/WPIRoboticsProjects/GRIP/blob/master/README.md
* Sample images from the 2016 playing field have been released. Use them to experiment with GRIP:
https://usfirst.collab.net/sf/frs/do/viewRelease/projects.wpilib/frs.2016_field_images.vision_target_images_for_2016
* Sample images from 2016 are also available locally: https://github.com/GirlsOfSteelRobotics/Docs/blob/master/RealFullField.zip

**NOTE:** Development on GRIP is moving fast, so be sure to check back **very often** for new versions of the tool!

## Example Eclipse projects

The Example Java projects include several very helpful pieces of code.  Go to File->New->Other...->WPILib Robot Development->Example Robot Java Project.  The example projects are:

* SimpleVision
* Intermediate Vision
* 2015 Color Vision Sample
* 2015 Retro Vision Sample
* Axis Camera Sample

The first one just gets the camera feed and sends it to the Dash.  The others do a bit more processing.  Actually the 2015 Vision Samples don't get the image from the camera at all; they do a bunch of image processing instead. We will need to put the pieces together.

The 2015 Vision samples both have a compilation error in them which is kind of annoying; since I haven't tried to run them, I haven't tried to fix them, but don't be alarmed when that happens to you.

## Camera setup

This is pretty easy: 

(You can see it in the Simple Vision example, above; I also found a helpful post: http://www.chiefdelphi.com/forums/showthread.php?p=1427102&highlight=CameraServer#post1427102)

`CameraServer camera = new CameraServer();`
`camera.setQuality(50);`
`camera.startAutomaticCapture("cam0");`

I _think_ that's right for the USB camera (that "cam0").  We will have to test.  But, this will only work for initial setup---it sends the picture right to the dashboard, no processing allowed.  If we want to process, we need to get the image, do the processing, then set the image on the dashboard.  

## Image processing

I don't have all the answers on this, but I do have a couple of useful references.  We may want to make another wiki page or sections to explain the concepts to ourselves, but here are some places to start:

[This link](http://wpilib.screenstepslive.com/s/3120/m/8731/l/90361-identifying-and-processing-the-targets) from the FRC tutorials for 2014 has a nice overview of the steps involved in image processing to identify a target.  It's centered around the 2014 task, which had those strips of tape, but the basic idea (mask, identify particles, figure out shape, recognizing the shapes, computing distance, etc) applies to any kind of target identification.  What will change is the geometry of the thing we're looking for.  Reading this and THEN looking at the 2015 Vision Samples was really helpful for me to figure out what was going on. 

I think that the [Java code explanation from 2014](http://wpilib.screenstepslive.com/s/3120/m/8731/l/91395-c-java-code) should map onto the 2015 samples as well; it walks through the code and explains things like the filters and particle identification that's happening there.  I haven't looked closely at it.

Another example is [here](http://firstforge.wpi.edu/sf/docman/do/downloadDocument/projects.wpilib/docman.root/doc1304;jsessionid=7958D5C91682740F8C901580E895683C).  It talks more about LabView, but has some description of the API calls that we might use in processing.

I also downloaded the [IMAQ Vision Concepts Manual from NI](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwia_Jevic_JAhVHJx4KHRAdC-4QFggdMAA&url=http%3A%2F%2Fwww.ni.com%2Fpdf%2Fmanuals%2F322916b.pdf&usg=AFQjCNEkcpGS5qbsfm6tEU-4kvp3yMb2qg&sig2=BycX9ShJNckUR_cOtzBUKQ), but it's 300 pages long, so I wouldn't try to read it top to bottom if I were you.  It might be a useful reference, though, on certain ideas in image processing.

## Switching between two cameras

We implemented a mechanism for switching between a front-mounted camera and back-mounted camera for Byte/Bug. See the Camera subsystem in our [2016 robot code](https://github.com/GirlsOfSteelRobotics/2016GirlsOfSteel/tree/master/Neohuman_Assassination_Golem)

## Pixy Cam

Pixy Cam is an Arduino-like computer and camera all mounted on one small board. It does a reasonable job of object recognition based on its hue. To read more about it and set up a demo on our Pixy, see this [CMUcam website](http://cmucam.org/projects/cmucam5/wiki/Hooking_up_Pixy_to_a_Microcontroller_(like_an_Arduino)) or the manufacturer's web site http://charmedlabs.com/.

