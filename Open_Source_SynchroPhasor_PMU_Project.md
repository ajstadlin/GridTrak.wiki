# Open Source SynchroPhasor PMU Project
#### Project Description
The Open Source SynchroPhasor PMU Project provides resources that enable you to construct your own SynchroPhasor measuring sensor called a *PMU*.  The resources in this project are intended to be open source, reproducible, repeatable, and reusable in your own projects.
* The Open Source PMU can be used with the openPDC - Open Source Phasor Data Concentrator project software.

## GridTrak Open Source PMU (GTosPMU)
### How the GridTrak Open Source PMU (GTosPMU) Works
The GridTrak PMU is a hardware sensor designed to measure and transmit AC SynchroPhasor Frequency, Phase Angle, and Magnitude digitally by:

* Converts the AC signal to complimentary square waves using a operatonal amplifier and precision voltage reference
* Uses a precision timer to measure square wave cycle (Frequency) and offset from a PPS time reference (Phase angle)
* Calculates Magnitude for the ideal sine wave of the signal
* Optionally uses GPS for precision PPS triggering and SynchroPhasor measurement values
* Transmits Data per IEEE C37.118-2005 specifications or in plain text
* Compatible with openPDC for extended application and systems development

The GridTrak concept filters out the original wave form, harmonics, and distortion by the square wave conversion of the analog input signal to a digital signal. If you need to measure or observe wave form distortion or harmonics, this is not the PMU for the job.

Description | Photo |
----- | ----- |
**Photo - GridTrak Model A, Rev 9.5 kit**<br /> **Operational Open Source SynchroPhasor PMU with GPS Integration.** | <img src="https://github.com/ajstadlin/GridTrak/blob/master/Documentation/Wiki.github/Open_Source_SynchroPhasor_PUM_Project/GridTrak_PMU_Mod_A_9-7_web.jpg" alt="" width="449" /> |
  |   |