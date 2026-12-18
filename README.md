# Face to Face (F2F): From Human Facial Representation to Expressive Robotic Faces

This repository contains the SOLIDWORKS design files for **F2F**, a robotic face with mechanisms for moving the eyebrows, eyes, eyelids, lips, and jaw.

**Code: Coming soon.**

## Assembly animation

<p align="center">
  <a href="assets/F2F-Assembly.mp4"><img src="assets/F2F-Assembly.gif" alt="F2F assembly animation, from the base and mouth linkages to the eyes, eyebrows, and rear shell" width="640"></a>
  <br>
  <a href="assets/F2F-Assembly.mp4">Full video with sound (MP4 · 1080p · 10 seconds)</a>
</p>

The animation shows how the mechanisms fit together. The paths illustrate the assembly and are not a verified installation sequence.

## Mechanical layout

![F2F head assembly without its facial skin and front shell, with separate views of the eyebrows, eyes, mouth linkages, and lower-lip lead screw.](assets/f2f-mechanisms.png)

## Explore the CAD model

The [CAD folder](cad/) contains **78 parts** (`.SLDPRT`) and **6 assemblies** (`.SLDASM`). Download the entire repository using **Code → Download ZIP** and extract it before opening the main assembly.

| Mechanism | SOLIDWORKS assembly |
| --- | --- |
| (a) Complete head | [Robot_Head_Assembly](cad/Robot_Head_Assembly.SLDASM) |
| (b) Eyebrows | [Eyebrow_Assembly](cad/Eyebrow_Assembly.SLDASM) |
| (c) Eyes | [Eye_Rotation_Assembly](cad/Eye_Rotation_Assembly.SLDASM) · [Mirrored_Eye_Rotation_Assembly](cad/Mirrored_Eye_Rotation_Assembly.SLDASM) |
| (d) Upper lip | [Upper_Lip_Actuation_Assembly](cad/Upper_Lip_Actuation_Assembly.SLDASM) |
| (e) Lower lip | [Lower_Lip_Actuation_Assembly](cad/Lower_Lip_Actuation_Assembly.SLDASM) |

> **Assembly references:** The files were renamed in English. Internal references have not yet been verified in SOLIDWORKS and may still point to the original filenames. Check for missing components before using the assemblies.
