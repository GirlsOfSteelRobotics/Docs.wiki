This is a quick reference guide to upgrading and setting up the FRC electronics.

### Version Numbers

The link below has an official list of version numbers for all FRC software and firmware components. It shows the minimum versions required for competition, the latest version available, and has links to the full installation directions. Use the links if the abbreviated notes below aren't enough explanation.

https://wpilib.screenstepslive.com/s/4485/m/13503/l/305566-current-software-revisions

### RoboRio
1. Upgrade firmware
 1. Connect with USB, in Firefox/IE visit http://172.22.11.2/
 1. Login with "admin" and blank password
 1. Click `Update Firmware` button
 1. Firmware is in
    "\Program Files (x86)\National Instruments\Shared\Firmware\cRIO\76F2\"
 1. Full docs: https://wpilib.screenstepslive.com/s/4485/m/13503/l/273817-updating-your-roborio-firmware
1. Install FRC image
 1. C:\Program Files (x86)\National Instruments\LabVIEW 2015\project\roboRIO Tool\roboRIO_ImagingTool.exe
 1. Assign team number if needed
 1. Check the `Format Target` box if the image listed below it is newer than what's currently installed
 1. Full docs: https://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio
1. Install Java 8
 1. Run \<home-directory\>/wpilib/tools/java-installer.jar (For example, C:\Users\jackson\wpilib\tools\)
 1. Use `Already Downloaded` button
 1. Our flash drive has ejdk-8u6-fcs-b23-linux-arm-vfp-sflt-12_jun_2014.gz (and *.gz.md5) in the Electronics folder
 1. Enter the team number and press `Connect`
 1. Full docs: https://wpilib.screenstepslive.com/s/4485/m/13503/l/288822-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only

### Wi-Fi Radio

After attending a competition, don't forget to reconfigure the radio for home use.

1. To configure a D-Link or OM5P_AN for home use
 1. Download and run the installer for the latest version of the FRC Radio Configuration Utility from
    https://usfirst.collab.net/sf/frs/do/listReleases/projects.wpilib/frs.frc_radio_configuration_utility
 1. Attach to the radio with an ethernet cable and optionally disable your computer's Wi-Fi
   * If using a USB/Thunderbolt Ethernet adapter, you may need to reboot Windows
 1. Run the Utility located in "C:\Program Files (x86)\FRC Radio Configuration Utility\"
 1. Fill in the team number
 1. Set the appropriate radio type
 1. Leave the mode at "2.4GHz Access Point"

1. [OPTIONAL] Rename Wi-Fi network
 1. Having multiple robots with the same Wi-Fi network name (SSID) is confusing, so rename as needed
 1. Access the administrative interface on the radio at http://10.35.04.1/
 1. Login with username "admin" and a blank password
 1. Click `Wireless Settings` on the left side
 1. Enter the new network name (e.g. "3504 PracticeBot")
 1. Click `Save Settings`

1. To upgrade the firmware on OM5P_AN radio
 1. Use steps above to connect and run the FRC Radio Configuration Utility
 1. Power off the radio by pulling out the power cord
 1. Press the "Load Firmware" button
 1. When prompted, power the radio back on
