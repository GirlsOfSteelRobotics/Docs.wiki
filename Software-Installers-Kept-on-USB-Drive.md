## Required Installers

| Name | Version | Mac? | Win? | URL |
| :--- | :------ | :--- | ---- | :-- |
| Java JDK | 1.8u151 | Y | Y | [Java JDK Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
| Eclipse IDE for Java Devs | Oxygen.2 (4.7.2) | Y | Y | http://www.eclipse.org/downloads/ |
| CTRE Phoenix Framework | 5.1.2.1 | Y | Y | [CTRE Hero Tech Resources](http://www.ctr-electronics.com/hro.html#product_tabs_technical_resources) |
| CTRE Firmware | 2.129 | n/a | n/a | _Installed by the Phoenix package above to_<br>C:\Users\Public\Public Documents\FRC\ |
| FRC Radio Config Util | 18.1.0 | Y | Y | [Radio config docs](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144986-programming-your-radio#download_the_software) |
| GRIP | 1.5.2 | Y | Y | [GRIP releases](https://github.com/WPIRoboticsProjects/GRIP/releases) |
| NI FRC Update Suite | 2018.0.0 (Encrypted) | No | Y | [NI Download Site](http://www.ni.com/download/first-robotics-software-2015/5112/en/) |
| Silverlight | 5 | No | Y | https://www.microsoft.com/silverlight/ |

## Extra Installers

| Name | Version | Mac? | Windows? | URL |
| :--- | :------ | :--- | ---- | :-- |
| Firefox | 57.0.3 | Y | Y | [Firefox Download](https://www.mozilla.org/en-US/firefox/all/) |

## 2018 Beta

[File releases](https://usfirst.collab.net/sf/frs/do/viewSummary/projects.frc2018beta/frs)

| Name | Version | Mac? | Windows? | URL |
| :--- | :------ | :--- | ---- | :-- |
| Eclipse Plug-ins | Beta 5 | Y | Y | [first.wpi.edu](http://first.wpi.edu/FRC/roborio/beta/eclipse/) |
| FRC NI Updates | Beta Update 5 | Y | N | [usfirst.collab.net](https://usfirst.collab.net/sf/frs/do/listReleases/projects.frc2018beta/frs.ni_updates) |
| FRC Radio Config | 2018 Beta 1 | Y | N | [usfirst.collab.net](https://usfirst.collab.net/sf/frs/do/listReleases/projects.frc2018beta/frs.frc_radio_configuration) |
| CTRE Framework | 5.0.8.2 | Y | Y | [usfirst.collab.net](https://usfirst.collab.net/sf/frs/do/listReleases/projects.frc2018beta/frs.ctre_phoenix_framework) |
| CTRE Firmware | 2.128 | n/a | n/a | C:\Users\Public\Public Documents\FRC\ |
| NavX MXP | 3.0.341 | Y | Y | [kauailabs.com](https://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/) |

## Helpful Commands

The rsync command is a fast way copy files, skipping any files that are already up to date at the destination. This command will update a USB drive mounted on /Volumes/FRC from an updated folder at ~/Desktop/FRC:

`rsync --itemize-changes --recursive --times --omit-dir-times --modify-window=1 --specials --exclude=.DS_Store --filter='protect /.Spotlight-V100' --filter='protect /.fseventsd' --filter='protect /System Volume Information' --delete-excluded ~/Desktop/FRC/ /Volumes/FRC`
