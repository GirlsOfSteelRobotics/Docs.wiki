## Required Installers

| Name | Version | Mac? | Win? | URL |
| :--- | :------ | :--- | ---- | :-- |
| CTRE Phoenix Framework | 5.12.1.0 | Y | Y | [CTRE Hero Tech Resources](http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources) |
| CTRE Talon SRX Firmware | 4.11 | n/a | n/a | _Installed by the Phoenix package above to_<br>C:\Users\Public\Public Documents\FRC\ |
| CTRE-Installer | 1.0 | Y | no | [CTRE Installer from this repository](https://github.com/GirlsOfSteelRobotics/Docs/blob/master/CTRE-Installer.command) |
| FRC Radio Config Util | 19.1.1 | no | Y | [Radio config docs](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144986-programming-your-radio) |
| GIT-SCM | 2.20.1 | no | Y | [GIT-SCM Downloads](https://git-scm.com/download/) |
| GRIP | 1.5.2 | Y | Y | [GRIP releases](https://github.com/WPIRoboticsProjects/GRIP/releases) |
| NI FRC Update Suite | 2019.1.0 | no | Y | [NI Download Site](http://www.ni.com/download/first-robotics-software-2017/7904/en/) |
| Visual Studio Code | 1.30.2 | Y | no | Mac only! [VS Code Downloads](https://code.visualstudio.com/download) |
| WPILib | 2019.2.1 | Y | Y | [WPILib Releases](https://github.com/wpilibsuite/allwpilib/releases) |
| WPILib-Installer | 1.0 | Y | no | [WPILib Installer from this repository](https://github.com/GirlsOfSteelRobotics/Docs/blob/master/WPILib-Installer.command) |

## Extra Installers

| Name | Version | Mac? | Windows? | URL |
| :--- | :------ | :--- | ---- | :-- |
| Mindsensors FRC Library | ***Not compatible with 2019 FRC*** | Y | Y | [See FRC Library link](http://www.mindsensors.com/blog/how-to/how-to-use-sd540c-and-canlight-with-roborio) |
| Mindsensors Configuration Tool | ***Not compatible with 2019 FRC*** | Y | Y | [Config Tool Blog](http://www.mindsensors.com/blog/how-to/using-the-mindsensors-configuration-tool) |

## Helpful Commands

The rsync command is a fast way copy files, skipping any files that are already up to date at the destination. This command will update a USB drive mounted on /Volumes/FRC from an updated folder at ~/Desktop/FRC:

`rsync --itemize-changes --recursive --delete --times --omit-dir-times --modify-window=1 --specials --links --exclude=.DS_Store --exclude=._.DS_Store --exclude=/.Spotlight-V100 --filter='protect /.fseventsd' --filter='protect /System Volume Information' ~/Desktop/FRC/ /Volumes/FRC`
