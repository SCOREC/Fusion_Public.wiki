# Objective

* Data transfer between XGC1/a and M3D-C1 **for XGC1/a to accurately use any field calculated by M3D-C1**

    * Targeting two physics simulation runs: 1. **RMP** (XGC**a**), 2. **Kink mode** (electromagnetic kinetic-fluid hybrid version of XGC**1**)

        * For RMP, **3D magnetic field** (**B**) is the only field data XGC1/a codes need from M3D-C1.
        * For Kink mode, **3D magnetic field** (**B**) and **plasma current** (**j**) fields data need to be transferred. 

# Requirements 

* Accuracy in data transfer
    * Field data transfer from M3D-C1 to XGC1/a **without loss of accuracy** or **in high accuracy**
        * ?? Is there any criterion for the accuracy ??

* XGC1 mesh requirements
    * **Vertices** in the domain of interest should be **on flux surfaces**.

* There is no specific requirement on use of same/different meshes for the application codes, and *this is one of freedom*
    * **Note that all XGC versions require field-aligned mesh while M3D-C1 doesn't necessarily do.** 
    * Consequently, this implies that *use of same/different meshes for XGC and M3D-C1 can be decided in M3D-C1 side*.
        * Nate @PPL mentioned that there would be no problem in using field-aligned mesh in M3D-C1.

* There is no specific requirement on a specific mesh type (i.e. uniform rectangular grid or field-aligned unstructured triangles) to use 3D magnetic field and plasma currents in XGC **if accuracy is guaranteed**.

## RMP (Resonant Magnetic field Perturbation)

<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/data_rmp.png" width="400">

* **1-time 1-way data transfer** from M3D-C1 to XGC as one of XGC pre-processing procedures

## Kink mode

<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/data_kink.png" width="400">

* **Periodic 2-way data exchange** between XGC1 and M3D-C1
* Workflow (to be discussed in EPSI team later)
    1. [XGC1] Read 3D magnetic field data from M3D-C1 output
    2. [XGC1] Run XGC1 for the specified period to update the magnetic field : time evolution
    3. [XGC1 to M3D-C1] XGC1 transfer plasma profile information to M3D-C1 : profile snapshot
    4. [M3D-C1] Run M3D-C1 in order to calculate magnetic field from the profile given by XGC1
    5. [M3D-C1 to XGC1] M3D-C1 transfer magnetic field & plasma currents information to XGC1 : **B** and **j** snapshot
    6. [XGC1] Read 3D magnetic field data from M3D-C1 output : same as workflow 1
    7. [xgc1] Remesh in the field-aligned way based on the updated magnetic field
    8. Goto workflow 2 until a simulation ends

## Misc.

* In-memory can be considered when amount of data transfer is large, resulting in performance degradation.

* Note **XGC1 simulation domain** of real (configuration) space is **a subset of M3D-C1 domain**.
    * Plasma profile given by XGC1 simulation domain is sufficient information to calculate magnetic field in M3D-C1.

<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/iter_xgc.png" width="400">
<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/iter_m3dc1.png" width="388">
   * Figure: ITER meshes for (left) XGC1/a and (right) M3D-C1. In the (right) M3D-C1 figure, the domain of XGC1/a is inside region delimited by yellow wall region.

# Plan

## Short-term

* being able to generate a mesh from M3D-C1 data **without having to change the way XGC handles the mesh and the background magnetic field.**
    * In current XGC, 
        * Background magnetic field is evaluated by using bi-cubic spline based on uniform rectangular grid.
        * Mesh (i.e. getting vertices on flux surfaces) should be field-aligned.
    * **As XGC1/a**, XGC Meshing code also uses bi-cubic spline defined on the uniform rectangular grid.
    * Workflow
        * Evaluate poloidal magnetic flux values (scalar) at vertices of the uniform rectangular grid from M3D-C1 DOF data file.
        * XGC meshing code generates mesh based on the cubic spline 

## Long-term

* Details have not been discussed yet among EPSI team.

---

<p align="right">
This document is written based on inputs from Dr. Robert Hager @ PPPL
</p>