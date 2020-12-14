![](images/CLFlogo.png)

![](images/stfcUKRIlogo.png)

LA3 amplifier camera systems
===========
**High Level Requirements Specification**
C D Gregory


| **Revision History** |            |             |              |
| -------------------- | ---------- | ----------- | ------------ |
| **Issue**            | **Date**   | **Author**  | **Comments** |
| A                    | 20/04/2020 | C D Gregory | First issue  |
|                      |            |             |              |
|                      |            |             |              |

Introduction
============

This document is a statement of requirements for the North and South amplifier cameras in Gemini LA3. 

Both the North and South amplifiers (amps) have software that displays multiple camera views in a single screen. These are used to align the main laser through the amp, measure the output energy of the amp, measure the output energy of the pump lasers, and monitor the Ti:Sapph crystal in the system. The software saves image and energy data for each real data shot, in a format compatible with the Gemini Squirrel archiving system, and associates the correct shot number with the data. 

The systems are currently fully functional and written in Labview, using AVT Marlins. These are firewire cameras and are difficult to restart following a power cycle of the computer. Given that power cycling is sometimes necessary, the camera-system reliability is a concern, and it is desired to switch the cameras for GigE AVT Mantas. This provides an opportunity to move the system to an EPICS compatible system.  



References
==========

All source code and documents are to be stored in the following location:
|**Source location**|
|--------------------------------------------------------|
|https://github.com/CentralLaserFacility/gemini-amplifier-cameras|


Technology
==========

-   The cameras will run the latest version of the standard AVT GigE IOC
-   The UI will be CSS in the first instance, to be upgraded when a .NET framework is decided

High level requirements
=======================

The following high-level requirements have been set as generic design goals. These can evolve.



**Shall**

-   Display multiple cameras on a single screen with user defined regions of interest (ROI) for each camera. 
-   Have the option to display any of the cameras in full screen mode.
-   Provide access to basic camera parameters:
    -   Gain
    -   Exposure time
    -   ROI
    -   Trigger delay
-   Allow camera configurations to be save and reloaded. 
-   Read a shot number available over Channel Access and save data associated to this shot number automatically on-shot.
-   Allow the user to take a snapshot of the camera images on demand.
-   Calculate the main laser energy at the amplifier output and display
-   Calculate the pump-laser energy for each of the two pump legs and display



**Should**

-   Display time-history of the x,y centroid position for each of the cameras
-   Display time-history of the output energy for the main laser and the pump laser
-   Control the picomotor-actuated mirror just before the compressor to automatically align the post-compressor far-field to the desired reference.

Functional requirements
=======================

- All the requirements in the previous section

Non-functional requirements
===========================

- UI must run on windows

  

  

Development plan
================

Changing the system is high-risk as it is system critical, and maintenance periods are rare in Gemini. With that in mind a stages approach as follows in proposed

-   New version of the UI, using the existing FW cameras. Two month.
-   This requires the camera IOCs to be run locally on a windows machine as FW is not a network protocol. This allows functionality testing of the UI without changing any camera hardware and can be reversed easily.
-   Switch to GigE cameras and run the IOCs for these cameras on the Gemini server
    -   The cameras and IOCs can be setup and running before this, then it is just case of switching the hardware in Gemini. This will be done by the Gemini laser team. 
    -   Timeline depends on Gemini laser team availability and camera procurement. Expect six months.
