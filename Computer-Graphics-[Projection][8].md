# Computer Graphics - Projections
> **Abstract** -->
>   - When a virtual camera navigates a 3D scene **`taking shots`** at ***different positions*** along ***different orientations***, ***different outcomes*** may be produced onto its `view plane` or `projection plane` depending on:
>      - The viewpoint/ The center of projection (COP).
>       - The view volume that defines the projectors.

## 8.1 Projection Types
- Projection types can be split into two main categories:
   - **Planar projections.**
   - **Non-planar projections**.

> The main difference between the two categories reside in the (1) `viewing surfaces` and the (2) `projectors`.
- ***In planar projection*** --> 
   - (1) The viewing surface is <u>planar (i.e., view plane)</u>.
   - (2) The projectors are `straight lines`.
- ***In non planar projection*** -->
   - (1) The viewing surface may be <u>curved</u>.
   - (2) The projectors may be `curves`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dXjca4v8V5G195Dl4hQEn4r61vZmz8VSP8h4dTYLVrgUnoj7zw7Sy4Q_a6vQs0ymeFkGu0e8WFhqwdccrz04q-Sxvl7fdtuKmq37eyL4Stq0rDI9SJRzy4ryZv7B0AhCp8HMnh2YOV5xH13FD_WMrF=w604-h98-no?authuser=0)

## 8.2 Planar Projections
- Planar geometric projections embrace **`sub-types`** that **share** the `planarity` of the <u>viewing surface</u> and the `straightness` of the <u>projectors</u>.\
&nbsp;
- The differences include:

1. Whether the straight projectors are ***parallel*** to each other or ***converging to a point***.
   - This signifies the difference between ***parallel*** and ***perspective projections***\
&nbsp;
2. Whether the straight projectors are ***perpendicular to*** or ***oblique *** with respect to the viewing surface.
   - This signifies the different between ***orthographic*** and ***oblique projections***\
&nbsp;
- Whether two or three axes are visible in the projection.  
   - This signifies the difference between ***multi-view*** and ***axonometric*** projections.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3efTKuhe4_N3xt4YZ_Wo0jJvZleb45HyQp56W77tw5I_rQc_3koKSPVmgNsXUj3Zta7g8ABuR2Kmk0QlT8c2s9Vz7Vpa10J2fDC8sBcX-L7PlsSOzuU-WsSpET9M5RtDb5IHPzYaNCmb6XA952MmoHs=w908-h487-no?authuser=0)

> **Figure 8.1** shows the relationships among different planar projection sub-types.