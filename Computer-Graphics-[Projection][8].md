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
2. Whether the straight projectors are ***perpendicular to*** or ***oblique*** with respect to the viewing surface.
   - This signifies the different between ***orthographic*** and ***oblique projections***\
&nbsp;
- Whether two or three axes are visible in the projection.  
   - This signifies the difference between ***multi-view*** and ***axonometric*** projections.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3efTKuhe4_N3xt4YZ_Wo0jJvZleb45HyQp56W77tw5I_rQc_3koKSPVmgNsXUj3Zta7g8ABuR2Kmk0QlT8c2s9Vz7Vpa10J2fDC8sBcX-L7PlsSOzuU-WsSpET9M5RtDb5IHPzYaNCmb6XA952MmoHs=w908-h487-no?authuser=0)

> **Figure 8.1** shows the relationships among different planar projection sub-types.

## 8.3 Parallel Projections
> The main property characterizing all parallel projections is that the **`viewpoint`** or the **`center of projection`** is placed at ***infinity***.
> > Consequently, straight projectors are parallel to each other.
> - Hence comes the term ***parallel projection***. 
> > This property forces the **`view volume`** to be **`parallelepiped`**.\
> &nbsp;
> Also, in parallel projections, we find that the ***proportions*** of an object are ***maintained***.\
> &nbsp;
> In other words, the ***actual measurements*** are ***not necessarily maintained***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c41uJDZWuqmD3ckZ9w1-QHmbkoaSkTgYtExsaLw3InnJ4HT5cFY1S_0JdzilawJYmmRFFiwFNS3jJIQhg9Xp_p4yW48d6zPbd4D7F0jMIZQS9AA0iTUBAaewAH7Afj4hVDKCEOuWQNO51_NDBuYnbt=w1006-h321-no?authuser=0)

### 8.3.1 Orthographic Projections
- As depicted in **Figure 8.2 (a)**, in **orthographic projection**, the straight projectors are:
   1. Parallel to each other.
   2. Perpendicular to the view plane.

> Depending on the ***normal*** to the ***view plane***, orthographic projections can be classified as either:
>    - Multi-view.
>    - Axonometric Projections.

#### 8.3.1.1 Multi-view Projections
- In multi-view projections, `one dimension` is `suppressed` leaving `only two axes` shown on the projection.\
&nbsp;
- Consequently, an object is not shown as a **3D model**.
   - Rather, only a **single face** may be displayed.\
&nbsp;
- The projection depends on where the view plane is or in other words where the normal vector to the view plane is.

> As shown in **Figure 8.3**, a <u>view plane normal</u> must be <u>parallel</u> to <u>one of the principal axes</u>.
> > This results in three main multi-view projections --> `front, side and top views`.\
> &nbsp;
> > Some systems handle --> `front, back, left side, right side, top, and bottom views`.
> -  In these projections, dimensions and angles are preserved; hence they are used regularly in **engineering** and **architectural drawings**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cfL1zUWrMjrDAZQA_lowUdMNrlnTZKcWgsROHCvrCqxK5Pk84Fc5vOSAa7Q_Q2QI0CR1ialZaNB2dpXaopmcrj2Vt0Uy7X0wb5PN0shyscvjv47rtSl_36hisw_pc3ezv0DtF7XT-NNiWFqmE6YerF=w893-h297-no?authuser=0)

### Front View Projection
- **Figure 8.3 (a)** shows a `right-handed coordinate system` where:
   - The *y*-axis points upwards.
   - The `view plane normal` is ***parallel*** to the positive *z*-axis.
   - Equivalently, it can be said that the `view plane` is ***parallel*** to the ***xy***-plane.

> In this projection type, all *z*-coordinates are neglected.
> > Only the *x*- and *y*- coordinates are mapped to the view plane.

> If the view plane normal is parallel to the negative *z*-axis, the back view is created.
***
	Calculations
- We can estimate the location of a **3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> after `front projection` on the ***xy***-plane as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fEgOAdeL-EDzfKPQgM89m6SXCXrdVwtA6zjpdAerdRiuHfCsiz3Ua2mujZkc0Tn7PNmowVarR3IKFzRp5JQewgW8-guxahjcMeb5h8jqZh0ZlTbvabiIF8wvTuJp1p7db0UmGJFDIfy8VX1212I46B=w942-h131-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x^', y^', 0]^T}"> is the point after front projection.
- In the matrix form, this can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3emiAXsef-nJYRER9vSzvCu7kftN2p29K-LtI9yIRzyc0rzwVnvDPJ4aeTwmR3xjeubmbjPjgXaH3m335ZtElrTwvhyFNKOh8hijy0GyndBiwepY4MBnok8Zv9uPR10jYyH84u2ENnwSkI-DxSItY9x=w930-h173-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, 0]^T}"> and  <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 0]^T}"> are **inhomogeneous points** 3D points before and after front projection onto the *xy*-plane.
- In homogeneous coordinates, **Equation (8.2)** can be re-written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dl7Xb68ZTq9lN7Ne9pALvjG2UCxRmIr1qP6vCNuKYG5iYfk8qSVMaqPr-BGAufQGU-AM6xWS3cYW-A7_ALQM6_wVCc-NAXxqrJ6Uw-J5KECT3_9kUT5HhCz_zGKUHGTQMl8TcTp75rT9n9qeqLZlq6=w956-h194-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 0, 1]^T}"> are the **homogeneous 3D points** before and after front projection onto the ***xy***-plane.
- In order to project the same **3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> to a **2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}">, a **`2 x 3 matrix can be used`**:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cZRVp17ng801t3vLNs3FXwI8eJpaRme0z24S68NZNK5aNsIjLAUsNvdFTDeh78ugX7S5-G8jOrMNG22GUpU_xlJaZWAAuvpcdsDZ60at_dVWUyeEn9n9VelvqbTd3taUCCRjIWcrtuhcW645dUMb9e=w970-h213-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}"> are the **inhomogeneous points** before and after front projection onto the *xy*-plane.
- The same result can be obtained using a **`3 x 4 matrix`** with **homogeneous points** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cc5M28qo-dlDMUfrcxDG9lG4GZzoZifvOzee2_xv5yPIuH_nWYA571h6GblxysbAoxwsCvTMV2NHB14fIzFbkIUETpxAHQPpBS-IA5fk7IZcx0LsVK1J1HrUpmVr4hbtg0pRB7tRv3eJTPPSzTGR3r=w952-h192-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 1]^T}"> are the **homogeneous points** after front projection onto the ***xy***-plane.
***
	Using Scaling

- In general, an **inhomogeneous 3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x, y, z]^T}"> can be projected to another **inhomogeneous 2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}"> in front view after **`scaling`** and **`translating`** using <u>scaling factors</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_x}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_y}"> and a <u>translation vector</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_x, t_y]^T}">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cMM1yrYzkKdS0emSIcxeMkXL838m5ghET5hQoNjLtx9BkMl5hJ0G7H6QfmsOkQUvGgocF9aLhNwBQh3ghuMcZNkhOcbzfSiR3bhpUQOX4IgFI1qIC6VxEJ6mj5XtiT4rVcg3h5TlMArVQEUWobZxbx=w912-h174-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}"> are the **inhomogeneous points** before and after front projection onto the ***xy-*** plane.
- The same operation can be performed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eTJlHa0UlEQm1ft_hW7PI23NuEjQsXYbzxuGADLKUGRjmFW9XWg3gT6XsO9t8r10yQf8B0sMFedyl5qy4emZeeit-yj-W2yAKQ9CDUMUEXmeuBon8zBwWsRLXOVpjhNs_uydbRJ21wmSdfxLABqnyX=w965-h205-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 1]^T}"> are the **homogeneous points** before and after front projection onto the ***xy-*** plane.