# Silent Install

## Purpose
SilentI-nstall is intended to be a PowerShell based framework for the packaging of applications.

Often, a companies IT department will intake software applications from a variety of vendors and prepare them for distribution within their company.  This may involve a process whereby the application is installed and customized for the use as intended by that company.

This installation/customization may end up being performed on end-user systems directly, likely induced by an electronic software delivery (ESD) system such as SCCM, or a repackaging process using install-capture tools like Admin Studio or the App-V Sequencer.

Silent-Install provides a PowerShell based utility framework that includes two sample invoking scripts.  One script would be used to install dependencies (especially needed in situations involving the install-capture process when you do not want to capture these dependencies), and one to silently install and configure the application.

## Requirements
The list of requirements that the framework must support for application installation/customizations include:
* Ability to perform a silent installation by listing a file of type MSI, EXE, CMD, or PS1 along with command line arguments.
* Ability to auto-detect and import .REG files as part of the configuration.
* Ability to remove shortcuts by name. 
* Ability to add additional shortcuts.
* Ability to move a registry key between hives (for example: HKLM to HKCU)
* Ability to add or remove additional files.
* Ability to auto-detect and run additional ps1 files for Registered Application Capabilities (user defined FTAs).
* Ability to auto-detect and run additional ps1 files for .Net Optimization.
* Capability to filter auto-detected files by OS Bitness (32/64 bit) automatically.
* Automatic elevation if the user did not start PowerShell script using run as administrator (UAC prompt will show).
