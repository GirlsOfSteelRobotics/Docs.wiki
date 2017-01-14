This is a quick reference guide to upgrading and setting up the FRC electronics.

### Version Numbers

In 2016, FIRST published an official list of version numbers for all FRC software and firmware components. It had the minimum versions required for competition, the latest version available, and links to the full installation directions. Unfortunately, the page isn't available in the 2017 documentation set. I'm leaving the link here in case they recreate it closer to competition season.

https://wpilib.screenstepslive.com/s/4485/m/13503/l/305566-current-software-revisions

### RoboRio
1. Upgrade firmware
 1. Connect to RoboRIO with USB
 1. In Firefox/IE visit http://172.22.11.2/
 1. Login with "admin" and blank password
 1. Click `Update Firmware` button
 1. Firmware is in
    "C:\Program Files (x86)\National Instruments\Shared\Firmware\cRIO\76F2\"
1. Install FRC image
 1. C:\Program Files (x86)\National Instruments\LabVIEW 2016\project\roboRIO Tool\roboRIO_ImagingTool.exe
 1. Assign team number if needed
 1. Check the `Format Target` box if the image listed below it is newer than what's currently installed
1. Install Java 8
 1. Run \<home-directory\>/wpilib/tools/java-installer.jar (For example, C:\Users\jackson\wpilib\tools\)
 1. Use `Already Downloaded` button
 1. Our flash drive has ejdk-8u6-fcs-b23-linux-arm-vfp-sflt-12_jun_2014.gz (and *.gz.md5) in the Electronics folder
 1. Enter the team number and press `Connect`
1. Add the CTRE extensions to the RoboRIO web interface using the LifeBoat utility
 1. Note: You must have a 2017 or later FRC image installed for this to work
 1. Connect to RoboRIO with USB
 1. Launch using the taskbar icon or from
    C:\Users\Public\Public Documents\Cross The Road Electronics\LifeBoat\HEREO LifeBoat.exe
 1. Switch to the "roboRIO Upgrade" tab
 1. Press the "Update RIO Web-based Config" button
 1. Quit out of LifeBoat and restart RoboRIO to confirm it works

### PCM, PDP, and CAN Talons

1. Upgrade firmware
 1. Connect to RoboRIO with USB
 1. In Firefox/IE visit http://172.22.11.2/
 1. Login with "admin" and blank password
 1. Select device to be checked or upgraded on left side
 1. If upgrade is needed, firmware files are in
    "C:\Users\Public\Documents\FRC"
1. Set CAN ID numbers
 1. Each CAN ID is preset to 0 at the factory
 1. If there are multiple devices of the same type (PCM, PDP, or Talon), each needs a unique ID
 1. Choose one, check the `Light Device LED` box, and press `Save`
 1. Locate the unit with the rapidly flashing light
 1. Enter the appropriate CAN ID (usually based on what's in the code) and press `Save`

### Wi-Fi Radio

After attending a competition, don't forget to reconfigure the radio for home use.

1. Check for Utility updates
 1. Download and run the installer for the latest version of the FRC Radio Configuration Utility from
    https://usfirst.collab.net/sf/frs/do/listReleases/projects.wpilib/frs.frc_radio_configuration_utility
 1. **NOTE: version 17.2 of the tool fails to apply settings to D-Link radios, so use 16.4 from last year instead for those radios**

1. Configure a radio for home use
 1. Attach to the radio with an ethernet cable and disable your computer's Wi-Fi
   * If using a USB/Thunderbolt Ethernet adapter, you may need to reboot Windows
 1. Run the Utility located in "C:\Program Files (x86)\FRC Radio Configuration Utility\"
 1. Fill in the team number
 1. Set the appropriate radio type
 1. Leave the mode at "2.4GHz Access Point"

 1. For OpenMesh OM5P-AN or OM5P-AC radios:
    1. If not already done, update to the 2017 firmware (otherwise, configuration will fail)
       1. Power off the radio by pulling out the power cord
       1. Press the "Load Firmware" button
       1. When prompted, put the power cord back in
    1. Fill in the robot name to avoid having multiple robots with the same Wi-Fi name
    1. Press the `Configure` button and exit the utility when finished

 1. For D-Link radios:
    1. **NOTE: D-Link radios are probably not supported for the 2017 season** (need to confirm)
    1. Press the `Configure` button and exit the utility when finished
    1. Access the administrative interface on the radio at http://10.35.04.1/
    1. Login with username "admin" and a blank password
    1. Click `Wireless Settings` on the left side
    1. Add a robot name to the end of the network name to make it unique (e.g. "3504 PracticeBot")
    1. Click `Save Settings`
