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


### Side view projection
- **Figure 8.3 (b)** shows a `right-handed coordinate system`: 
   - Where the *y*-axis points upwards.
   - The `view plane normal` is ***parallel*** to the positive *x*-axis.
   - Equivalently, it can be said that the `view plane` is ***parallel*** to the *yz*-plane.

> In this projection type, all *x*-coordinates are neglected.
> > Only the *y*- and *z* coordinates are mapped to the view plane.

> If the view plane normal is parallel to the negative *x*-axis, the other side view is created.
***
	Calculations
- Similar to the front projection, the location of a 3D point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> can be estimated after side projection onto the *yz*-plane as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c-ICppuu78XlGXvTVR624nRjC5b6Q0aYwa4zwu0FsT2Mk6ij2BgxhHrZ8EVqrZKgzQSJLQJkIOTCt4mM33qGmv82P9J_MnB6_PjEgSfwNEaMSHq4Bl7jEpFGNsw8L1st1YSmmY5qbe4Iem9UMC_Jb2=w944-h146-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{[0, y^', z^']^T}"> is the point after side projection.
- In matrix form, this can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f87i0TuhnjI0_-_6ofDDsCpCqbJY8s5jlEwwvitqE-HlCVg7OjGhe9un1jNu1AYiMZeyXV1BCRIfdBrq-oDURWCXIqvYeXgSGa2piIESWQLBFlRxR2vm680G_AH2GV1Ikl3hGJArW0-b-cn5BdYkge=w936-h170-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [0, y^', z^']^T}"> are the **inhomogeneous 3D points** before and after side projection onto the ***yz***-plane.
- In homogeneous coordinates, **Equation (8.9)** can be re-written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f7CzIPvoceEvVEaUJtdUlpgWAXPnCutKJuQSSTbXvzcGYQ84tJLq7WhPrBUqe0q3ta-aEKEyjEAtfikhdwUUiGEXQSBL9D1GGVgsJyknAyZacICYiqn2KLxb6xdO8-QeYXFukJEAD4tefIPpU5KRbA=w955-h211-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [0, y^', z^', 1]^T}"> are the **homogeneous 3D points** before and after side projection onto the ***yz***-plane.
- In order to project the **`same 3D point`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> to a **`2D point`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^']^T}">, a **2 x 3** matrix can be used as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e0e0c39MIHe9ifRO9v18KxzU6Dwrbls_9fFpYZcXu-nC9kq10pP8C9iDHhH-spSvKQIMteo6Tj5xSDFR2fJEmTOY994a4falpSS5h-mDo0rsGPMbXGBGoWk3sk2mXsQsk1xjV0PUE5EL6uZJ89gE04=w935-h173-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^']^T}"> are the **inhomogeneous points** before and after side projection onto the *yz*-plane.
- The same result can be obtained using a **3 x 4** matrix with homogeneous points as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e0Si66_k7MGzpGrFiMoXfGSdcOsGEvjHRo-BJFHX4NW40lDlSDlTcVhikFKNUeBnplAmL5aijX20EtVghlAjx805U1eoUiCilacfxRO1b95wNcOy60rMGCQ_MVLOEd6vmaDCzBSW-ZLuWLg_py_jsJ=w973-h213-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^', 1]^T}"> are the **homogeneous coordinates** before and after side projection onto the *yz*-plane.
***
	Using scaling
- In general, an **inhomogeneous 3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> can be projected to another **inhomogeneous 2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^']^T}"> in side view after **`scaling`** and **`translating`** using <u>scaling factors</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_y}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_z}"> and a <u>translation vector</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_y, t_z]^T}">.
- Hence, the projection can be expressed for side view as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d3QDGcY0b2cDXpVu3WTIV1WRtsGag-h0e0CkkKQdGpMHJTDXP2R-Nhbc8fPxQgV-828_DnWH5GfcEKqTapCVmley4KcDDL--aMHJke2AhIs5PHMiGhHpoIzJbQnexc2BOfh7E7wMFxP7U5q0VfNSva=w952-h173-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^']^T}"> are the **inhomogeneous coordinates** before and after side projection onto the *yz*-plane.
- The same operation can be performed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e_b_UE3ZzKJgxF0WZjdckgkRs6nkyLGwCJTYHZSHwWHMEvOhjP7fRZfcCwjrVmmPdHzwlYEcf0bPjjFFX_NG3pTuxU4vAYTb0IFMDkxBP7SGTsEHB5U6zz8gx6R-9ZtmJ77IUWlVjc5JrTGUcJHGrY=w956-h213-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [y^', z^', 1]^T}"> are the **homogeneous points** before and after side projection onto the *yz*-plane.


### Top view projection
- **Figure 8.3 \(c\)** shows a `right-handed coordinate system` where:
   - The *y*-axis point upwards.
   - The `view plane normal` is ***parallel*** to the positive *y*-axis.
   - Equivalently, it can be said that the `view plane` is ***parallel*** to the ***xz***-plane.

> In this projection type, all *y*-coordinates are neglected.
> > Only the *z*- and *x*- coordinates are mapped to the view plane.

> If the view plane normal is parallel to the negative *y*-axis, the bottom view is created.
***
	Calculations
- Similar to other multi-view projections, the location of a 3D point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> can be estimated after top projection onto the *zx*-plane as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f0Kvq9KqvO1cYd4iuOO08Iw27_5JBcTqC1MkzvyrDx1GR_sDrxi9xu7DqjptOfyXtF075bU-AH53DavrbLKOdqW2omQSo45uFWUzNErHCQ1fFfmkldgZwSxobcmxovU19XCHlMdw9PuDoEXsNe9pNi=w985-h143-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x^', 0, z^']^T}"> is the point after top projection.
- In matrix form, this can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fSZi8lfQcSYdyiZH15mUivoMRk7ANmLcv7mk2y9YN7g5Yy4AxfFMdvOECZThFIExMU6HI_HisQ3mo7kJW47PZV6EU1dj1oi8WmUKcPiCcba-D-nS-YZVfKhZe7gfobDzW42tyoIK5kM3Rl5UEdStAo=w961-h177-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', 0, z^']^T}"> are the **inhomogeneous 3D coordinates** before and top projection onto the *zx*-plane.
- In homogeneous coordinates, **Equation (8.16)** can be re-written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fZJ96Od9MrWs-4QU91Y0lpaV--i8RCn6szaRJxcDtSm6YnvR00uJ2GMtbD9vPJm2d7CQX_bWz3uUTn0ssAefJ807VSHbxMPQyP4Pn51Ygt0Ris4SEGAiiapKZJfVpr75Jj1snq13VOY7Aw9115txG-=w927-h169-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', 0, z^', 1]^T}"> are the **homogeneous 3D points** before and after top projection onto the *zx*-plane.
- In order to project the **same 3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> to a **2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', z^']^T}">, a **`2 x 3`** matrix can be used as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fF9mZCLmVh5RAcyx2MTjG3y1fAWQ_t7oAVGs3MGWpmgpmRCTQG9CTpF086yQLo0puInlhaKcJMUqsOjlyiGFhVGYL7GQ9s1HnJGoh11AlhUFX4p2eYGP84GbXUnxnRwIADm1sRwHmxhN-UO2UVVxA5=w935-h174-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', z^']^T}"> are the **inhomogeneous points** before and after top projection onto the *zx*-plane.
- The same result can be obtained using a **`3 x 4`** matrix with homogeneous points as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e5ya_jyrKI-3NzRriJmsMencHQkruTD7mZ5IvBqKdL1IoZ05gk6kWx9w-veHoiPCsTMJtHPdloLZr-u2L3Nfhyt_cc2OeUgvJ9nIiq9P7fjbOs8ITo0L6T_AHCVWJm8baA_LAcWfYNCUjF6E8_OAdY=w945-h206-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', z^', 1]^T}"> are the **homogeneous coordinates** before and after the top projection onto the onto the *zx*-plane.
***
	Using scaling

- In general, an **inhomogeneous 3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> can be projected to another **inhomogeneous 2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', z^']^T}"> in top view after **`scaling`** and **`translating`** using <u>scaling factors</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_x}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{s_z}"> and a <u>translation vector</u> <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_x, t_z]^T}">.
- Hence, the projection can be expressed for top view as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fD53UrHQifTFqq3i7nnZcEO5R3HZMh_mPdqif--HfusnWchxjlAn3ViCn23jwv_7g1lb71d_ndI5j1XYxtIFijNLdfIttT_zUyoaSiAqCzP47Ubi6O64NpczgFTfcaCz6M0KUhO36V8-VtEW3WFmGS=w913-h166-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^'z^']^T}"> are the **inhomogeneous points** before and after top projection onto the *zx*-plane.
- The same operation can be performed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fF7rXs_Ct_Uzo1Jrq0rtoUVHwQvlNRgm-PDcA_A9jQ7PbzWbnPbvq_vxI0o66x7CMEE0cRKEDpstopQ0fs90sTqVFn1Qns2o5vnkkjhBBNshLAndSRhSyV7yB-xsoFInJS246biKRoi8M1w5NT2QQm=w941-h218-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', z^', 1]^T}"> are the **homogeneous points** before and after top projection onto the *zx*-plane.

#### 8.3.1.2 Axonometric Projections
> Unlike multi-view projections,
>   - In axonometric projections, the `view plane normal` is placed in ***any direction*** such that the ***three axes may be visible***.
>   - In this case, the `view plane` should ***intersect at least two of the principal axes***.

> If:
>    1. The `view plane normal` is placed ***parallel*** to ***one principal axis***.
>    2. The `view plane` intersects ***only one principal axis***.\
>    the projection turns to a multi-view projection as discussed in Section 8.3.1.1.

- In an axonometric projection, 
  - Parallel lines in reality remain parallel after projection.
  - Also, if a line is parallel to the view plane , its **`length`** will be **`reserved`**.\
  &nbsp;
  - Otherwise, ***line proportions*** (but not lengths) are ***maintained*** and ***equal lengths of parallel lines*** will be ***foreshortened equally***.
***
> Assume that the normal to the view plane is <img src="https://render.githubusercontent.com/render/math?math=\textbf{n = \dot{B} - \dot{A}}"> as shown in **Figure 8.4**. 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dP1-IDlPTaboZ7wGDkBo4vGuzLqMsxOdYzGWVtjUuWkxCsRslgnXkkWyNS8bjn5wNTVjY-UKMII00bBJ0aBZ3BJF3tFpTHSkO4DCKWbDICajz68uxP9IQdGjLRybFk-2xyUZb7jBaIk1raQ3GGtXen=w1006-h365-no?authuser=0)

- The top view projection of **n** is indicated by the vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} - \dot{A}}">, which makes an ***azimuth angle*** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\theta}"> with the *z*-axis.
- The ***elevation angle*** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\omega}"> is enclosed between the vectors <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} - \dot{A}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n = \dot{C} - \dot{A}}">.
- In **Section B.6**, we refer to the ***zenith angle*** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\phi}"> as the angle that is measured from the <u>positive y-axis</u>.
   - In other words, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\omega %2B \phi = 90}">.

> The axonometric projection matrix can be obtained by `rotating` the `normal vector` **n** to coincide with the **z-axis**.
> - Hence, the ***front projection matrix*** can be used.

- The steps are as follows:

1. **Step 1:** Rotate through an angle <img src="https://render.githubusercontent.com/render/math?math=\textbf{-\theta}"> about the **y-axis** using the matrix <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{R_y}}"> of **Equation (5.7)** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fQ2xcHqpdnMF5hQrRWcTSfqiUQWlNWj_EoQTjWPngh0s-Rjl3DU17Pp25VL5QAIc5iYC-TmXvuSNkdcieDSslQigV-w7jv08eBfGf849Gs0m4AZzNvUt80uML7h2NZvQ0ZNY6pP3lGVP2w7G8W2U3y=w947-h139-no?authuser=0)
2. Rotate through an angle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\omega}">  about the **x-axis** using the matrix <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{R_x}}"> of **Equation (5.5)** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fxGOOxNIcsQOQzJlmKRNwEHeJPPAuw7XU1T2gmLeeGqz6N3oHHuo8eBxhWaR_LTXp0z9ei8UavjBpOvH5d54IsK0BnyqYhEOzgMYshFF7uM3nFCGYQQFhahAWdGhewcEWzaRMs8jkzeCIyGYFestUl=w971-h137-no?authuser=0)
3. Use the front view projection matrix of **Equation (8.2)**.
   - Let us call it <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_f}}"> where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dTzqOfjvF0t2yDd42WoTCJVChwOWrRPkdnFI9N-DhnU94wkOljHzc88tkhtkp1mZuBXRsjFjsu3NebXVPGufO67AHGLvja0DclHnwjJDCyyPu006Fm5Bwifsk1MBqq8-0pvtIkTauQ_H2cJPtx3lKB=w940-h143-no?authuser=0)

> Hence, the overall axonometric projection onto the ***xy***-plane for a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> is estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fPiHGYk-8Gkvb_z6HcWN3S_-7Sae-ua2ifOOl2oeTNGCZ0EykYUBO5_eCI4QNTa58cP-hUV8VVS2dUeZtoJhWIus844elwPTM5p66Y2diEfRHF8VjT2E7mM9u-PGwBwujjQYG8q7XbP6Ns0TTjzCvp=w969-h307-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 0]^T}"> are the **inhomogeneous 3D points** before and after axonometric projection.
- This can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e9DWLIzK9I5Ofg_YkfxUgqIc5TOF7K7MG3kVXnT0gEcVQsMc3LDdUdPNRLgXWFaWLxp6lCPWNInanI94UR1cCstUtkmK9WUloeZaC1NsbUcbIz8ILnRuKNA_KPIqfmGuKSLdlynViJOhyheF_qk0QM=w915-h132-no?authuser=0)
- In **homogeneous coordinates**, **Equations (8.25) and (8.26)** can be re-written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fs4aZQmh91_S4FWEDIuf79hjpVy8kShc8XvXz6ICPGGX8eypN00oxyljimSvf3hru3UcAgiuotxMmWbfraL5cKvKE2cxvog6nGQXYmUtxVHS3EYs06JUbWXE6N6nym5PVU0pedJU2GneJlSMeRg0Vp=w955-h272-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 0, 1]^T}"> are the **homogeneous 3D points** before an after axonometric projection.
- In order to project the **same 3D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> to a **2D point** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}">, a **`2 x 3 matrix`** can be used as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3csdiO-0ul-Ao-wMiwUBlai5uMs3w5wxoRtvSAglECzSeqZq0ZQ9mtdTwcF__QUaeoNiD0TBJOInVMldTEoNd1xOhyNkXOODLL9aqOdmxd3udq9aLQ_tUdmzAqvYMWcBIW78jrE6LQwlggkUz3IqU63=w900-h164-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^']^T}"> are the **inhomogeneous points** before and after axonometric projection.
- The same result can be obtained using a **`3 x 4`** matrix with **homogeneous points** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e2NkXCvR1jbwgLDmH78_Obx1JjKGqDvTejnMavdgM8cIAtP6bMU-xO2D9LbwAASufb7CPRB8kAYurAvBoHnCjXUC6zbfRZq9kzgN7KhkOLRmPnwtNe2qiXvos2z3_Nh1uhWa2uMvJ97PhlOQOKveBP=w990-h180-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [x, y, z, 1]^T}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P^'} = [x^', y^', 1]^T}"> are the **homogeneous points** before and after axonometric projection.


> The variations of axonometric projections include:
>    1. Isometric.
>    2. Dimetric.
>    3. Trimetric.\
>    projections.

### Isometric Projection
- In isometric projection, the `view plane normal` makes **equal angles** with the **three principal axes** and the angles between the projections of 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eCgE6Y4SCG6EFa3VQ1RYWAZKgL9yf-5woa_E3guD5BfCnqseQHmcbwuDrHtlAMYSsFSBI-vb6Zr5SoPP8qsafI9KGXS8NDqbJMddyQ3SSwfV5E-8ZflSFGJ64l6a_jFfYVuscebGte2nBDdxEX4yLF=w981-h349-no?authuser=0)
 
