# Computer Graphics - Visibility
> **Abstract:**
> - **Rendering** is generating a **`2D image`** for a **`3D scene`** and `assigning colors` to each of the `generated pixels`.
>  - The colors assigned to pixels depend on factors like:
>      1. **Illumination**.
>      2. **Textures**.
>      3. **Radiance**.\
>      flowing out of the surfaces in the scene.

> When rendering an image, some `surfaces` will be `projected` onto that image while others will be hidden behind them.
> - It be wise to determine which surfaces are **`visible`** and which **`are not`** in order to eliminate those that are hidden from **`further processing`**.
> > This process is known as ***visible-surface determination***, ***hidden-surface elimination*** or ***hidden-surface removal***.

## 10.1 Viewing Frustum
- The `clipped finite view volume` for **perspective projection** or the `part of space than can be seen by the camera` is referred to as the ***viewing frustum***.

> Any objects outside this frustum will not appear on the generated image unless they are reflected off or refracted through other objects in the frustum.
- The depth of this frustum is determined by <u>two planes</u>:
    1. The ***hither*** and the ***yon*** planes.
    2. The ***front*** and ***back*** planes.
    3. The ***near*** and ***far*** planes.\
    with respect to the camera or the eye.

> Note that the viewing direction is **perpendicular** to both planes.


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cR7Qk2bXCYYqMxdpOzr-PCCAWoF75aoJKyz-J5h7BEPHkiQz1WwACegKL9Fu2_ky6lpmt3ciUfgpbJFr7VY8kKEOE6ODR9WPxCAuEavqCB7iR1TwwyeHONK9b8dXDBsyHwOGaTKbsiXiI0hLbyzxIj=w674-h333-no?authuser=0)
- We should mention that not all objects inside the frustum will appear in the generated image.
   - Some objects may hide others inside the frustum.
   - Also, surfaces of a single object facing away from the camera will not appear in the generated image.

> <u>`Importance:`</u> determining surfaces that are hidden is important not only (1) for getting the `correct rendering results` but for (2) `speeding up the rendering process as well` by removing hidden surfaces from the calculations.

> Determining which surface is **visible** and which is **invisible** is referred to as the ***visibility problem***.
> - There are many algorithms that are devised to deal with the visibility problem.
> - We will talk about:
>    - The painter's algorithm.
>    - Back-face culling.
>    - *z*-buffering.
>    - Space partitioning.

## 10.2 Painter's Algorithm
> The painter's algorithm performs what a simple painter would do to paint `different objects` having `different depths`.
1. **The first step:** is to <u>sort all faces or polygons</u> according to their <u>distances</u> (i.e., <u>depths</u>) from the **`camera location`**.
   - In case each vertex of a polygon has its own depth, the depth of the whole polygon is determined as the **farthest** among all its vertices.
   - The sorting order is then used to paint all the ***farthest polygon or face*** followed by the ***closer ones***.

> Of course, closer polygons or faces may be painted over farther ones, which results in hiding parts or all of what have been painted before.

> An example is shown in **Figure 10.2(a)**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fcCl-3TwGXCAPB8BEKR-rl8-JQfaLZU8YerLN9udrCYMb2QAdvQbJQnNbUc-6M9RuzE2JR7cpWn_ClwLEibgAeA3tSBdpBR6lu1m9Wn89PgIfRzB2osyYcNg86NAuWzwAg9e8pkSO8XL7LUkVNvF3a=w848-h359-no?authuser=0)
- Note that in order to use this algorithm, `all faces must be available` **`for sorting`** before even starting to paint.
   - In some cases where faces and polygons are **overlapping**, this algorithm will ***fail***.

> An example of this situation is shown in Fig.10.2(b).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fcCl-3TwGXCAPB8BEKR-rl8-JQfaLZU8YerLN9udrCYMb2QAdvQbJQnNbUc-6M9RuzE2JR7cpWn_ClwLEibgAeA3tSBdpBR6lu1m9Wn89PgIfRzB2osyYcNg86NAuWzwAg9e8pkSO8XL7LUkVNvF3a=w848-h359-no?authuser=0)

## 10.3 Back-face Culling
- Some surfaces facing away from the camera or the viewer's eye (i.e., **back side of some faces**) are not visible and should be removed from the calculations.

> ***Back-face culling*** or removing is a method used to determine what surfaces are visible and what surfaces are hidden in order to remove the hidden surfaces.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cJLjtg42y0bvUXJ7YVUrklx-EYVsdUEQpJjbZBPydunLUSPOz0uZugWqTZIy_vHYXDL34js4JbYH-3s-gPwogSG5xVcTeCACnNWfU384ydJGTx4-dR1rnW3Zy72cma-YgXEguCcGJa814_7FilVHON=w957-h380-no?authuser=0)
> Consider the back-face shown in Fig. 10.3.
- In order to ensure that this is a back-face, we get the vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{v} = [v_x, v_y, v_z]^T"> extending from the camera location to a point **P** on the face.
- Then the normal vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{n} = [n_x, n_y, n_z]^T"> to the face at this point is **`estimated`**.
- The angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> enclosed between the vectors **v** and **n** is **`calculated`**.
- If <img src="https://render.githubusercontent.com/render/math?math=\theta"> is between **-90** and **90**, then this is a ***black-face*** and should be `culled` or `removed`.\
&nbsp;
> The exact value of the angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> does not have to be determined.
> - It is only the range -90 <= <img src="https://render.githubusercontent.com/render/math?math=\theta"> <= 90 that matters.
> - Hence, it is easier to use the **`dot product`** as follows to detect if <img src="https://render.githubusercontent.com/render/math?math=\theta"> falls within this range.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d1jDqshXgnCxEGlh9o1oeqomhRvVPZLi_XZVOUZaN0-T7eRumYWNfMIY8Fp5ZSm8B64zmnH6850m7u5NpNlD25gD_kzmKdW_B5BQBjzFYtPhz78DgNFpqfrc9m7EAkut46AINYNrxzJOIKXfnAvXsa=w934-h136-no?authuser=0)\
Where **.** denotes the dot product.
- Note that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dPgaemFKgYYRQyPx2yUAd9DS_d-IPBjHNxC_VsHpzowEV7yD_e0kJx7AYJPg7gpu8zuvk8I7Z9lHsuUy4v5eH0QSt2Xrahvwn04TEnmby5XqT8JrkMcEXAmPel76E1fhaZul9SSQWhi71TRSHVxYRb=w885-h72-no?authuser=0)\
Where **|| ||** denotes the norm.
- If the result of **n.v** obtained from **Eq. (10.1)** is **`nonnegative`**; hence, <img src="https://render.githubusercontent.com/render/math?math=\theta"> must be between -90 and 90 or <img src="https://render.githubusercontent.com/render/math?math=\theta \in [-90, 90]">.
- Consequently, the polygon is back-facing and should be culled.

> Notice that the special cases of <img src="https://render.githubusercontent.com/render/math?math=\theta"> = +- 90 means that the vector **v** is **orthogonal** or **perpendicular** to the vector **n**.

> Almost half the faces can be removed this easy way, which speeds up the rendering process.

> ***However***, not all hidden surfaces can be removed this way.
> - There are some situations we have to pay attention to when using this back-face culling test.

- **Figure 10.4** shows that when a 3D object is **`not convex`**, parts of its front-faces may not be visible.
   - Clearly, back-face culling test is not enough in such a situation.

### Example 10.1: [*Back-face culling*]
- Assume that a `virtual camera` is located at <img src="https://render.githubusercontent.com/render/math?math=[2, 4, 6]^T"> and pointed towards the point <img src="https://render.githubusercontent.com/render/math?math=[7, 8, 9]^T">.

> Determine whether or not the planar surface with a surface normal <img src="https://render.githubusercontent.com/render/math?math=n = [-2, 5, -5]^T"> is back-facing with respect to this virtual camera.

- **Solution 10.1:** The direction vector **v** from the camera located at <img src="https://render.githubusercontent.com/render/math?math=[2, 4, 6]^T"> to the point <img src="https://render.githubusercontent.com/render/math?math=[7, 8, 9]^T"> is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f8gxUTlU2_p0fIJoLjEjvq_IST6GevxVwoVY_qAHjwNBPoLEGoW50AOKYlYo8mK8ZGddi9q7oUHpnPGxT6J0osPtokPp3zsCu5oNe2snZ42sGurycD21yOV9zxKt_1fuUJ9aYGnMm6JnSCE1tjbVED=w993-h128-no?authuser=0)
- Then the dot product is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fsgktvjEqGfD3Mf_1ylVcMn72M2YE_gYDHDj4FQJPdxLL8w4tr6Kd9EmZHgQb0UOlUWm56u3zXqMbzq_Q46ObJSfiDSnZ7H-YicShXRMVnk7aJhrP8aITnOHObxR_NgwHVKwiDTAPGc_LadKhFdcup=w897-h135-no?authuser=0)

> This face is front-facing as the dot product results in a **negative result**.

## 10.4 Z-Buffering
- The ***z-buffer*** or ***depth-buffer*** algorithm (Catmull 1975) is an easy algorithm used to solve the visibility problem by maintaining the `nearest depth coordinates`.

> Assume that the 3D points are projected onto the ***xy***-plane that corresponds to the ***image plane***.

- The ***z***-buffer algorithm stores the ***z***-coordinate of **`each generated point`** in a **2D array**.
   - i.e., the ***z***-buffer or the depth buffer.
   - Where each element of the array corresponds to one image pixel.

> In case a new object projects onto a visited pixel, the `new` and `stored` ***z***-coordinates are compared and the `old value` is <u>replaced</u> by the `new value` if the **`new one is closer to the viewer (or at the same depth)`** with respect to the stored one.
>    - Consequently, farther objects are hidden behind closer ones.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cijcVn_2rgZ4wQemWl6axkWp94Fey5SXFzULgPz69GGVNVV__H6IzKdjtPY1DNAspAEw5a_yljk8G56iHTjBJQ_dw69JQDIs6bc-szBI5qE_xlkuRqrnq8QVV-ykQmvTinQYaqVgxicNxuhv2hEHkM=w735-h521-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eOqkrtGzP0ilu5EC5OqxQG2hnDadNk26cDa526PUjM6_OqV9fNucq4ZEtGZC0ENf4QEZuaUtil2aTo3kvM5Eyqr08RE-sT8LqZUjQBb15BMWxEa7dIR3qvlIgpagjdvitsm1G3s6jmvxzSIbu7EWcT=w744-h324-no?authuser=0)

### Example 10.2: [Z-*buffering*]
> Consider a *z*-buffer of **size 8 x 8 pixels** where each of the **64 slots** is `initialized to 0` as shown in Fig.10.6 (a).

- If the planar quadrilateral of Fig.10.6 (b) (where the numbers indicate the *z*-values) is to be added to the *z*-buffer, determine the final state of the *z*-buffer.

### Solution 10.2
 > Applying Algorithm 10.1 to this *z*-buffer results in the final state shown in Fig.10.6 \(c\).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fxvsTnrAb3012YaK3FjTFmbQ4Lx3l25xn6EBlQC3GGM8ewNlbMT7P1LesBf4_2CT8e34Q55aXg-Ntt-uZ3Tya8wUJpW_XW2BIZ3IcjZY6ZJKZLBNw4-IKSdQszA3-omU2jhbM9N7IVGquxZ-Ei0h9S=w700-h319-no?authuser=0)

### Example 10.3: [Z-*buffering* and Painter's Algorithm]
- In Example 10.2, if the painter's algorithm is used instead, will the results change?

### Solution 10.3
- In Example 10.2, the farthest depth (i.e., the background depth of 0) will be considered before the quadrilateral depth (i.e., 2).
- In other words, there is **`no depth overlapping`**.

> Hence, the results should not change.

### Example 10.4: [Z-*buffering*]
- Consider the *z*-buffer shown in Fig.10.7 (a) where the numbers indicate *z*-values.
- If the square shown in Fig. 10.7 (b) is to be added to the *z*-buffer, determine the final state of the *z*-buffer.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cI0_wPkZmXOB9SOjUDy5J4hTKY9Y9qipXm13zH1dfqhEIOlgaErZjBt-6LzfRIwHYK56NHRuZUP4fe_UE6VfOwrrcfEZKAZ01bIQh69Ui3BYVsas_7SsbqCJHwf6OAs2xlCif5LOYmC_esTgLcL4qN=w802-h349-no?authuser=0)

### Solution 10.4:
- The final state of the *z*-buffer is shown in Fig. 10.7 \(c\).
- Adding various depths to the *z*-buffer will only change its state if the depths values are **`greater than or equal to`** the `stored z-values`.

> Note that the *z*-values of the pixels <img src="https://render.githubusercontent.com/render/math?math=[4, 3]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[4, 4]^T"> were replaced by those of the new polygon although they have the same values (i.e., 2) due to the existence of the equality on Line 9 of Algorithm 10.1.

### Example 10.5: [Z-*buffering*]
- Algorithm 10.1 assumes that the coordinate system used is **`right-handed`**.

> What change should be made to the algorithm to accommodate **`left-handed coordinate systems`**? 

### Solution 10.5: 
- In a <u>right-handed coordinate system</u>, the depth values (i.e., the *z*-values) **`increases`** **`outwards`** the screen that is represented by the *xy*-plane as shown in Fig. 10.5.
- In case of using a <u>left-handed system</u>, the depth values (i.e., the *z*-values) should **`increase`** **`inward`** the screen.

> Consequently, the condition appearing on Line 9 of Algorithm 10.1 should change to:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f40WE9o5xBCZ9YmNCBnrGfkrYnlkCh2iJYg0wKeSFzRjNo3vuULou2weG1Tm0ECDvcJybbvLCZM1hj2gYqSzJ4MmvaKF9mpEB5ZiTEA719HrPllMS9eRgCS-qhutv0onH8qQPos7U3lFxN3zh4BlL9=w785-h67-no?authuser=0)

> Notice that in case of a left-handed system, the *z*-buffer should be `initialized` to the **`largest possible value`** rather than **`0`** on **Line 3** of Algorithm 10.1.

### Example 10.6: [Z-*buffering*]
- In Algorithm 10.1 and in case two points having the same depth, which point should be maintained? How may we choose another point?

### Solution 10.6:
- According to Algorithm 10.1, and since that the condition on **Line 9** is *z* >= *zBuffer(x, y)*, the `contribution` of the `second object` will overwrite that of the `first one`.

> In case we want to always keep the first contribution in case of **equal depth**, we change the condition appearing on **Line 9** to:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f40WE9o5xBCZ9YmNCBnrGfkrYnlkCh2iJYg0wKeSFzRjNo3vuULou2weG1Tm0ECDvcJybbvLCZM1hj2gYqSzJ4MmvaKF9mpEB5ZiTEA719HrPllMS9eRgCS-qhutv0onH8qQPos7U3lFxN3zh4BlL9=w785-h67-no?authuser=0)


## 10.5 Space Partitioning
- ***Space partitioning*** is a `process` that `partitions` the `space` into <u>two</u> or <u>more</u> **`disjoint`** **`non-overlapping`** **`adjacent`** **`parts`** or **`sub-spaces`**.

> Each part or sub-space can be split recursively again into other parts.
> - These parts can be organized into a tree that is referred to as a ***space partitioning tree***.
> > Such a tree can be `traversed easily` to obtain the `correct order` of the parts in space.
- A ***hyperplane*** is used to partition the space.
   - Points on one side of the hyperplane belong to one of the sub-spaces resulted out of the partitioning process.
   - While points on the other side belong to the other sub-space.
- Practically, points residing on the hyperplane are assigned arbitrarily to any of the sides.

> A hyperplane may be a:
>    1. Point dividing a line into two rays.
>    2. A line dividing a plane into two half-planes.
>    3. A plane dividing a dividing a 3D space into two half-space.

> A hyperplane is defined as listed in Table 10.1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dS3jrsXdYt6uearffjvNjhr51i5Sgi8avhe3DcWRT7jEHHIfl-B5rc7D5JFsYUDssu-yq0yRpPs2YtT0tJtUmKKYtf42HzXr5ZaeH_A1miI25pQ25QBX9dAkrN6RdOmr8e5U4U71Ykt6u2sGD-YHtY=w1006-h208-no?authuser=0)
- Different space partitioning trees (.e.g, **BSP trees**, **quadtrees**, and **octrees**) are the outcome of different space partitioning techniques where:
   - The `number` of `dividing hyperplanes`.
   - The `number` of `sub-spaces` formed differ as listed in Table 10.2.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dS3jrsXdYt6uearffjvNjhr51i5Sgi8avhe3DcWRT7jEHHIfl-B5rc7D5JFsYUDssu-yq0yRpPs2YtT0tJtUmKKYtf42HzXr5ZaeH_A1miI25pQ25QBX9dAkrN6RdOmr8e5U4U71Ykt6u2sGD-YHtY=w1006-h208-no?authuser=0)

> In the following section, we will discuss BSP trees as an example of **`list-priority algorithms`** that can be used to determine:
>    - Which surfaces are displayed in the beginning.
>    - And which may overdraw them.

### 10.5.1 Binary Space Partitioning Trees
- As listed in Table 10.2, any space can be split or partitioned using a single plane into sub-spaces.
  - This **splitting process** can be expressed as a **`binary tree`** where a <u>root node</u> representing the `whole space` has <u>two children</u> representing the `two sub-spaces after splitting`.

> This binary tree is referred to as a ***binary space partitioning tree*** or a ***BSP tree***.
- The BSP tree algorithm (Fuchs et al. 1979a, b, 1980a, b) is an efficient approach to solve the visibility problems for ***static scenes*** where objects ***do not move*** (while viewpoint moves).

#### 10.5.1.1  Constructing BSP Trees
- The algorithm of constructing the BSP tree starts with picking up a **surface** or a **polygon** to represent the root of the tree.

> Note that the <u>BSP tree generated may differ</u> according to the polygon selected to represent the root.
> > However, rendering the scene should be the same regardless of the choice of the root polygon.
> - The plane of the root polygon is used to split or partition the scene into two sub-spaces.

- One sub-space is in **`front`** of the root polygon according to its **`surface normal`** while the other one is **`behind it`**.

> In some cases, polygons may lie on <u>both sides</u> of the partitioning plane.
> - In such cases, those polygons get split into parts by the root partitioning plane.
> - Each part is assigned to the corresponding sub-space.

> The same procedure is applied again to the front and back sub-spaces.
> - Thus, for each sub-space, a **`polygon`** is picked to be a **`child`** of the previous tree root.
> - This child's plane is used to partition this sub-space again into two sub-spaces.

> The procedure is repeated recursively until each sub-space contains only `one polygon`.

- This algorithm for creating the BSP tree is listed in Algorithm 10.2.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fq9nZtKZdJGduKCO-mVqfOvaSeTNOZcUov8u49sCFQ0HW5zG7nOdyXqFtWvWCbdqMYe5i1ftX-UKxjb8Jre3DeLaJEd5Br6z0Q-kNg2vPHxH-n201FVYghcwKcdIpCT8bY1zT5yeQBZOnm0_D0jGPw=w583-h464-no?authuser=0)

### Example 10.7: [Partitioning using BSP trees]
- Figure 10.8 shows a top view of a 3D scene that contains **`six polygons/surfaces`** where the **`normal vectors`**  to those surfaces are shown as ***arrows***.
   - It is required to partition this scene using a BSP tree.
   - Use polygon `"3"` as a root for the tree.

### Solution 10.7: 
- The partitioning process starts with splitting the space along polygon "3" as shown in Fig. 10.9 (a).
   - This step corresponds to creating the root of the BSP tree as shown in Fig. 10.9 (b).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwhQd4OHgaDWVvFltnrNWR3PLklK23Z8Ysz5hKsXPw8fOnYtqgocBi_TrRfnilZXd627DrwH6Xn0mAxR7yhp_pRxOK-v3CGVdwJ2vzd7o2nL_LhSeG5rih8pu2o0mkW6017E9U3IjNg-uUi9NB6VoG=w435-h481-no?authuser=0)

> Now, the whole space is split into two sub-spaces.
>    - ***Front***.
>    - ***Back***.\
>    with respect to the normal to polygon "3" that represents the root.

> We can split the front sub-space along polygon "1" as shown in Fig.10.9\(c\).
> - This step creates node "1" as a <u>front child node</u> under the root as depicted in Fig. 10.9 (d).
> - Notice that polygon "2" is in the <u>back of polygon "1"</u>; hence a back  child is created for "node 1".
> - Also, notice that no surfaces exist in front of "node 1"; hence, <u>no front child</u> is created for this node.

> Working with <u>back sub-space</u> of the root "3", we split along **`polygon "5"`** as shown in Fig. 10.9 (e) where there are **`polygon "4"`** in `front` and **`polygon "6"`** in the `back`.
>   - This step creates node "5" as a <u>back child</u> of the root and nodes "4" and "6" as its front and back nodes respectively.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwhQd4OHgaDWVvFltnrNWR3PLklK23Z8Ysz5hKsXPw8fOnYtqgocBi_TrRfnilZXd627DrwH6Xn0mAxR7yhp_pRxOK-v3CGVdwJ2vzd7o2nL_LhSeG5rih8pu2o0mkW6017E9U3IjNg-uUi9NB6VoG=w435-h481-no?authuser=0)

### Example 10.8: [Partitioning using BSP trees-choosing different root]
- Resolve Problem 10.7 using **`polygon "5"`** as a root for the BSP tree.

### Solution 10.8
- The steps of partitioning the space and creating the BSP tree are shown in Fig. 10.10.
  - Notice that the **`final tree`** created is **`different`** from that created in Fig. 10.9 (f).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eFWFJRnr9gsfTJ1od2wDk2hBZARFrUS5YpM6rrAXzbMk4G1FPYZ0hNa2-26U6wcbaYtsQyzYQ1YxO76yapE-UvplSrWo0ShqqMBVxsy41Tv_ZiCTY5TUb8Ojl0pnhXxFBWfaxHqwxej1ueG3s_ehTx=w459-h492-no?authuser=0)

### Example 10.9: [Partitioning using BSP trees]
- A 3D game is designed as consisting of a number of rooms specified by their walls.

> One of those rooms is shown as a <u>top view</u> in Fig. 10.11 (a) and as a <u>3D model</u> in Fig. 10.11 (b).
- The **`normal vectors`** to the `planes of these walls` are pointed to the inside of the room as shown in Fig. 10.11 (a).

> It is required to partition this space using a BSP tree.
> > You may use **`"wall 3"`** as a root for the tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dflJTPGMgUUS8Nzvdh-dq_8TATVgG9e9Yn-DE4XCi_B0uGi5mADuXFATGD-zneuXxP9SBP8a6GPJmPZ-Ti0ieWZit7TiyNZb2wiKh0Vu3X37D7dyL8ZJCoLcAUnAoPt7Duq8-xGn9ixV0_O6yqJhtj=w1006-h403-no?authuser=0)

### Solution 10.9:
- The partitioning process starts with splitting the space along wall "3" as shown in Fig. 10.12 (a).
  - This step corresponds to creating the root of the BSP tree as shown in Fig. 10.12 (b).
  - This also creates two sub-spaces; one in front of **`wall "3"`** and the other behind it.\
&nbsp;
- Complying with this partitioning, **`wall "6"`** is split into two parts; **"6a"** and **"6b"** that go with the back and front sub-spaces respectively.\
&nbsp;
- Now, partitioning the front sub-space along **`wall "6b"`** (Fig. 10.12 \(c\)) creates the front child **`"6b"`** for the root as shown in Fig. 10.12 (d).
  - There are no walls in back of **`wall "6b"`**; hence, no back child is generated for node "6b".
  - On the contrary, a front child is generated for **`node "6b"`** to refer to wall **`"7"`**.\
&nbsp;
- The same procedure is applied to the back sub-space of the root represented by **`node "3"`**.
  - This is by partitioning along **`"4"`**, **`"5"`** and **`"1"`** as shown in Fig. 10.12 (e), (g) and (i).

> These steps generate nodes **`"4"`**, **`"5"`**, **`"6a"`**, **`"1"`** and **`"2"`** as shown in Fig. 10.12 (f), (h) and (j) respectively.
> - The later represents the final BSP tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-EuXhzGBn-Q-Q7mFfozTUHHI2kDDMluDh8h1gXnXksb_0js2iRPORpDSXYXDK2PNLtp0WP8Ncik7M5Wb69NtEWF2ZVGIE7a4VVN4Sq1jfcUkCRfZxZ1tz1JBS_watUcJOmPaIZrcQmAKa4zDUfyLt=w338-h479-no?authuser=0)


### 10.5.1.2 Rendering Using BSP Trees
> Once a BSP has been built for a given static scene, it can be used to **`render`** the scene from an **`arbitrary viewpoint`**.
> - The BSP tree can be <u>traversed</u> to lead to an <u>priority-ordered polygon list</u> according to the viewpoint.
- Considering the root of the tree, if the `viewpoint` is in the `front side` of the `root's plane`, then polygons in the `back side` should be displayed first.
   - This is followed by displaying the `root` that may hide polygons in the back side.
   - Then displaying the polygons in the `front side`, which may hide the root.

> The **order** of **displaying polygons** is reversed if the viewpoint is in the back side of the root.
> - In other words, polygons in the front side are displayed before the root, which is displayed before the polygons in the back side of the root.
- **Finally,** the algorithm is applied ***recursively*** to the root's children.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cSUUQNC1zkTQxCFbzZXFhz7DCrxC8zL42q0Yf51M02unDKDOhzqF5JpwlnNwTR3z-P_8Dr6eOss4DkRny4dskE5Qgs49N5VcbII4FVvVqW44-HIwVgLpxIJNwVg5FufSxFF31-OJvEYFPdTSla24K-=w614-h383-no?authuser=0)

### Example 10.10: [Order of displaying polygons given a BSP tree]
- Figure 10.13 shows a top view for a scene while Figure 10.12 (j) shows the BSP tree to partition this space.
- Using the BSP tree, determine the order of displaying the polygons of the scene according to the **location** of the **viewpoint** as well as the **viewing direction** as indicated in Fig. 10.13.

### Solution 10.10: 
- The <u>first step</u> in the solution is to determine the **`relative position`** of the viewpoint with respect to the root node.

> In our case, the viewpoint is in the <u>front sub-space</u> of the root node.
> - Hence, the back sub-space should be displayed followed by the root followed by the <u>front sub-space</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cN-8MavzLycwG1c6wXe4iwToHctszFdFYXYVEksseIKjb40ToMH9q2KKMg5daHJyW5eMby368blEkOL3D79QvamEwpnqn1L-g6gl5VcOdeA7iWJZLf7W1DUZYudKk_ygrHgOn_HCsAllt4TaHPSgFA=w749-h420-no?authuser=0)
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fKSij_2Yuk6zJGxOupFjExP5zp2D-hjtG-xa4UMOaJ7-xhm0H8RuEVPDNJgqEj2wRAfYPWSMzfZEaqBthtUjE0Jlv1-_AifjRNz9ezoAkGAxa2WQKADNnv8iSC2QAognkmKXFUGm8vlu5RxHmGupo6=w750-h300-no?authuser=0)
1. The back sub-tree rooted at **`node "4"`**:
   - The viewpoint is in back of **`node "4"`**
   - Hence, the front sub-space rooted at **`"node 5"`** should be displayed followed by 4.\
   &nbsp;
       - The back sub-space contains nothing.
       - Display **`node 5`**.
       - The front sub-tree rooted at **`node "6a"`**: The sub-tree is the leaf node "6a". Thus, display node "6a".\
     &nbsp;
    - The back sub-tree rooted at **`node "1"`**: The viewpoint is in front of **`node "1"`**. Hence, the back sub-space should be displayed followed by the root followed by the front sub-space.\
    &nbsp;
       - The back sub-space contains nothing.
       - Display **`node "1"`**.
       - The front sub-tree rooted at **`"2"`**: The sub-tree is the leaf node "2". Thus display **`node "2"`**.
2. Display the main root; **`node "3"`**.
3. The front sub-tree rooted at **`node "6b"`**:   
   - The viewpoint is in front of **`node "6b"`**.
   - Hence, the back sub-space should be displayed followed by the root followed by the front sub-space.
       - The back sub-space contains nothing.
       - Display **`node "6b"`**.
       - The front sub-tree rooted at **`node "7"`**: The sub-tree is the leaf node "7". Thus, display node "7".\
&nbsp;
- **Conclusion:** the sequence of displaying the nodes is **"5"**, **"6a"**,**"4"**, **"1"**, **"2"**, **"3"**, **"6b"** and **"7"**.

> The projects of these nodes onto the image plane are shown in **`Fig. 10.14`**.
> > Notice that these are the same projections displayed in **`Fig. 10.11 (b)`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3co2lRwDDT_y5FFefDb3LTz1LtxuwHLTUTrqhuGUeZhTH68wD1yedT1yKCIWC_VZsdJTASL_WLyWlL4G28jq543WvDzusZHN7M157LoEAvsxCWT1NvPKfqSWi7M3aLguru3nREOP4Skg58YKaVkmNFZ=w715-h451-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d90xaS8xtiBc5CO9GGw1AlUvEOfeAc0BHU_3WLQzFALj5bUu46ltc0B62p-Y8vdwfgQnFncRGmSZdLdL83Glb2cYcbo7Dz2TaO4zweBmz90yhoyl4cM2L7DlJ14Bphb5dwom2yOQInKysHNTCq_LHY=w352-h220-no?authuser=0)

## 10.6 Ray Casting
- ***Ray casting*** is a `technique` used to determine the **`objects`** seen in an **`image`** through a **`camera`** by detecting objects intersected by **`rays`**.

> You may think of an image as a window that you use to see what is in the scene.
- Emit a <u>ray</u> from the <u>camera location</u> (i.e., center of projection) to intersect <u>each and every pixel</u> in the image and <u>extend it</u> until it hits an object in the scene. 
   - The point of intersection is the location of what should be seen through that pixel.
   - The color assigned to the pixel under consideration depends on the ***radiance*** emanating from the ***surface*** of the ***object*** at the ***point of intersection***.

### 10.6.1 Ray Through Pixels
> As mentioned above, a ray is constructed for each pixel.
- In order to determine the equation for the ray, you need to specify:
   - The location of the camera in space, which is <u>known</u> (i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}">).
   - And the location of the pixel in space (i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{P}">) , which can be <u>estimated</u>.

> Figure 10.15 (a) shows the location of the camera at <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}"> along with three vectors;
>    - **up**, which points **upwards**.
>    - **towards** which points towards the image plane.
>    - **right** which is perpendicular to both **up** and **towards**; i.e., **right = towards x up**.

> Do not get confused between `these axes` and the `view reference coordinate system` discussed in Sect. 9.1.1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eNRtcnD_Qx0zpS8arIUQ5sWe6VxnN8vH3OecC4m9PN0gfWPa310v3x-xt9AWDblwcl0PFz9fM920NqygZjuoz_OK_fDkioefdagpFe4yvHAH91Y4yaZ-63uQ1_C_dr4R6tmXWA1-wH9ylsJQcOl3U-=w485-h498-no?authuser=0)
- Figure 10.15c shows the dotted triangle <img src="https://render.githubusercontent.com/render/math?math=\bigtriangleup\textbf{P_0P_1P_2}"> that appears in Fig. 10.15 (a) from the relationships depicted, we can write:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dGAOTs3m_k8sAjiHcm9lc8XXbvD_PV4SXyc8ekiw49rqDCaXeA-h_bXsP1ZdgrUfe-hHlnMLl8x4OFLO8YR5oxFbb1VQmgRDkCB60eQsmrCCJK71U2VKufQeK24JVFNrx9aIBSwGEeRqVaIno8q0eq=w824-h87-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}"> is the **`3D location`** of the camera.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2}"> are the **`3D locations`** of the `first` and `last` pixels in the `current image pixel row`.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{up}"> is a **`3D unit vector`** that points upwards.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{towards}"> is a **`3D unit vector`** that points perpendicularly to the image plane.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{right}"> is a a **`3D unit vector`** that is perpendicular to both <img src="https://render.githubusercontent.com/render/math?math=\textbf{up}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{towards}">.\
# Computer Graphics - Visibility
> **Abstract:**
> - **Rendering** is generating a **`2D image`** for a **`3D scene`** and `assigning colors` to each of the `generated pixels`.
>  - The colors assigned to pixels depend on factors like:
>      1. **Illumination**.
>      2. **Textures**.
>      3. **Radiance**.\
>      flowing out of the surfaces in the scene.

> When rendering an image, some `surfaces` will be `projected` onto that image while others will be hidden behind them.
> - It be wise to determine which surfaces are **`visible`** and which **`are not`** in order to eliminate those that are hidden from **`further processing`**.
> > This process is known as ***visible-surface determination***, ***hidden-surface elimination*** or ***hidden-surface removal***.

## 10.1 Viewing Frustum
- The `clipped finite view volume` for **perspective projection** or the `part of space than can be seen by the camera` is referred to as the ***viewing frustum***.

> Any objects outside this frustum will not appear on the generated image unless they are reflected off or refracted through other objects in the frustum.
- The depth of this frustum is determined by <u>two planes</u>:
    1. The ***hither*** and the ***yon*** planes.
    2. The ***front*** and ***back*** planes.
    3. The ***near*** and ***far*** planes.\
    with respect to the camera or the eye.

> Note that the viewing direction is **perpendicular** to both planes.


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cR7Qk2bXCYYqMxdpOzr-PCCAWoF75aoJKyz-J5h7BEPHkiQz1WwACegKL9Fu2_ky6lpmt3ciUfgpbJFr7VY8kKEOE6ODR9WPxCAuEavqCB7iR1TwwyeHONK9b8dXDBsyHwOGaTKbsiXiI0hLbyzxIj=w674-h333-no?authuser=0)
- We should mention that not all objects inside the frustum will appear in the generated image.
   - Some objects may hide others inside the frustum.
   - Also, surfaces of a single object facing away from the camera will not appear in the generated image.

> <u>`Importance:`</u> determining surfaces that are hidden is important not only (1) for getting the `correct rendering results` but for (2) `speeding up the rendering process as well` by removing hidden surfaces from the calculations.

> Determining which surface is **visible** and which is **invisible** is referred to as the ***visibility problem***.
> - There are many algorithms that are devised to deal with the visibility problem.
> - We will talk about:
>    - The painter's algorithm.
>    - Back-face culling.
>    - *z*-buffering.
>    - Space partitioning.

## 10.2 Painter's Algorithm
> The painter's algorithm performs what a simple painter would do to paint `different objects` having `different depths`.
1. **The first step:** is to <u>sort all faces or polygons</u> according to their <u>distances</u> (i.e., <u>depths</u>) from the **`camera location`**.
   - In case each vertex of a polygon has its own depth, the depth of the whole polygon is determined as the **farthest** among all its vertices.
   - The sorting order is then used to paint all the ***farthest polygon or face*** followed by the ***closer ones***.

> Of course, closer polygons or faces may be painted over farther ones, which results in hiding parts or all of what have been painted before.

> An example is shown in **Figure 10.2(a)**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fcCl-3TwGXCAPB8BEKR-rl8-JQfaLZU8YerLN9udrCYMb2QAdvQbJQnNbUc-6M9RuzE2JR7cpWn_ClwLEibgAeA3tSBdpBR6lu1m9Wn89PgIfRzB2osyYcNg86NAuWzwAg9e8pkSO8XL7LUkVNvF3a=w848-h359-no?authuser=0)
- Note that in order to use this algorithm, `all faces must be available` **`for sorting`** before even starting to paint.
   - In some cases where faces and polygons are **overlapping**, this algorithm will ***fail***.

> An example of this situation is shown in Fig.10.2(b).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fcCl-3TwGXCAPB8BEKR-rl8-JQfaLZU8YerLN9udrCYMb2QAdvQbJQnNbUc-6M9RuzE2JR7cpWn_ClwLEibgAeA3tSBdpBR6lu1m9Wn89PgIfRzB2osyYcNg86NAuWzwAg9e8pkSO8XL7LUkVNvF3a=w848-h359-no?authuser=0)

## 10.3 Back-face Culling
- Some surfaces facing away from the camera or the viewer's eye (i.e., **back side of some faces**) are not visible and should be removed from the calculations.

> ***Back-face culling*** or removing is a method used to determine what surfaces are visible and what surfaces are hidden in order to remove the hidden surfaces.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cJLjtg42y0bvUXJ7YVUrklx-EYVsdUEQpJjbZBPydunLUSPOz0uZugWqTZIy_vHYXDL34js4JbYH-3s-gPwogSG5xVcTeCACnNWfU384ydJGTx4-dR1rnW3Zy72cma-YgXEguCcGJa814_7FilVHON=w957-h380-no?authuser=0)
> Consider the back-face shown in Fig. 10.3.
- In order to ensure that this is a back-face, we get the vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{v} = [v_x, v_y, v_z]^T"> extending from the camera location to a point **P** on the face.
- Then the normal vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{n} = [n_x, n_y, n_z]^T"> to the face at this point is **`estimated`**.
- The angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> enclosed between the vectors **v** and **n** is **`calculated`**.
- If <img src="https://render.githubusercontent.com/render/math?math=\theta"> is between **-90** and **90**, then this is a ***black-face*** and should be `culled` or `removed`.\
&nbsp;
> The exact value of the angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> does not have to be determined.
> - It is only the range -90 <= <img src="https://render.githubusercontent.com/render/math?math=\theta"> <= 90 that matters.
> - Hence, it is easier to use the **`dot product`** as follows to detect if <img src="https://render.githubusercontent.com/render/math?math=\theta"> falls within this range.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d1jDqshXgnCxEGlh9o1oeqomhRvVPZLi_XZVOUZaN0-T7eRumYWNfMIY8Fp5ZSm8B64zmnH6850m7u5NpNlD25gD_kzmKdW_B5BQBjzFYtPhz78DgNFpqfrc9m7EAkut46AINYNrxzJOIKXfnAvXsa=w934-h136-no?authuser=0)\
Where **.** denotes the dot product.
- Note that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dPgaemFKgYYRQyPx2yUAd9DS_d-IPBjHNxC_VsHpzowEV7yD_e0kJx7AYJPg7gpu8zuvk8I7Z9lHsuUy4v5eH0QSt2Xrahvwn04TEnmby5XqT8JrkMcEXAmPel76E1fhaZul9SSQWhi71TRSHVxYRb=w885-h72-no?authuser=0)\
Where **|| ||** denotes the norm.
- If the result of **n.v** obtained from **Eq. (10.1)** is **`nonnegative`**; hence, <img src="https://render.githubusercontent.com/render/math?math=\theta"> must be between -90 and 90 or <img src="https://render.githubusercontent.com/render/math?math=\theta \in [-90, 90]">.
- Consequently, the polygon is back-facing and should be culled.

> Notice that the special cases of <img src="https://render.githubusercontent.com/render/math?math=\theta"> = +- 90 means that the vector **v** is **orthogonal** or **perpendicular** to the vector **n**.

> Almost half the faces can be removed this easy way, which speeds up the rendering process.

> ***However***, not all hidden surfaces can be removed this way.
> - There are some situations we have to pay attention to when using this back-face culling test.

- **Figure 10.4** shows that when a 3D object is **`not convex`**, parts of its front-faces may not be visible.
   - Clearly, back-face culling test is not enough in such a situation.

### Example 10.1: [*Back-face culling*]
- Assume that a `virtual camera` is located at <img src="https://render.githubusercontent.com/render/math?math=[2, 4, 6]^T"> and pointed towards the point <img src="https://render.githubusercontent.com/render/math?math=[7, 8, 9]^T">.

> Determine whether or not the planar surface with a surface normal <img src="https://render.githubusercontent.com/render/math?math=n = [-2, 5, -5]^T"> is back-facing with respect to this virtual camera.

- **Solution 10.1:** The direction vector **v** from the camera located at <img src="https://render.githubusercontent.com/render/math?math=[2, 4, 6]^T"> to the point <img src="https://render.githubusercontent.com/render/math?math=[7, 8, 9]^T"> is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f8gxUTlU2_p0fIJoLjEjvq_IST6GevxVwoVY_qAHjwNBPoLEGoW50AOKYlYo8mK8ZGddi9q7oUHpnPGxT6J0osPtokPp3zsCu5oNe2snZ42sGurycD21yOV9zxKt_1fuUJ9aYGnMm6JnSCE1tjbVED=w993-h128-no?authuser=0)
- Then the dot product is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fsgktvjEqGfD3Mf_1ylVcMn72M2YE_gYDHDj4FQJPdxLL8w4tr6Kd9EmZHgQb0UOlUWm56u3zXqMbzq_Q46ObJSfiDSnZ7H-YicShXRMVnk7aJhrP8aITnOHObxR_NgwHVKwiDTAPGc_LadKhFdcup=w897-h135-no?authuser=0)

> This face is front-facing as the dot product results in a **negative result**.

## 10.4 Z-Buffering
- The ***z-buffer*** or ***depth-buffer*** algorithm (Catmull 1975) is an easy algorithm used to solve the visibility problem by maintaining the `nearest depth coordinates`.

> Assume that the 3D points are projected onto the ***xy***-plane that corresponds to the ***image plane***.

- The ***z***-buffer algorithm stores the ***z***-coordinate of **`each generated point`** in a **2D array**.
   - i.e., the ***z***-buffer or the depth buffer.
   - Where each element of the array corresponds to one image pixel.

> In case a new object projects onto a visited pixel, the `new` and `stored` ***z***-coordinates are compared and the `old value` is <u>replaced</u> by the `new value` if the **`new one is closer to the viewer (or at the same depth)`** with respect to the stored one.
>    - Consequently, farther objects are hidden behind closer ones.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cijcVn_2rgZ4wQemWl6axkWp94Fey5SXFzULgPz69GGVNVV__H6IzKdjtPY1DNAspAEw5a_yljk8G56iHTjBJQ_dw69JQDIs6bc-szBI5qE_xlkuRqrnq8QVV-ykQmvTinQYaqVgxicNxuhv2hEHkM=w735-h521-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eOqkrtGzP0ilu5EC5OqxQG2hnDadNk26cDa526PUjM6_OqV9fNucq4ZEtGZC0ENf4QEZuaUtil2aTo3kvM5Eyqr08RE-sT8LqZUjQBb15BMWxEa7dIR3qvlIgpagjdvitsm1G3s6jmvxzSIbu7EWcT=w744-h324-no?authuser=0)

### Example 10.2: [Z-*buffering*]
> Consider a *z*-buffer of **size 8 x 8 pixels** where each of the **64 slots** is `initialized to 0` as shown in Fig.10.6 (a).

- If the planar quadrilateral of Fig.10.6 (b) (where the numbers indicate the *z*-values) is to be added to the *z*-buffer, determine the final state of the *z*-buffer.

### Solution 10.2
 > Applying Algorithm 10.1 to this *z*-buffer results in the final state shown in Fig.10.6 \(c\).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fxvsTnrAb3012YaK3FjTFmbQ4Lx3l25xn6EBlQC3GGM8ewNlbMT7P1LesBf4_2CT8e34Q55aXg-Ntt-uZ3Tya8wUJpW_XW2BIZ3IcjZY6ZJKZLBNw4-IKSdQszA3-omU2jhbM9N7IVGquxZ-Ei0h9S=w700-h319-no?authuser=0)

### Example 10.3: [Z-*buffering* and Painter's Algorithm]
- In Example 10.2, if the painter's algorithm is used instead, will the results change?

### Solution 10.3
- In Example 10.2, the farthest depth (i.e., the background depth of 0) will be considered before the quadrilateral depth (i.e., 2).
- In other words, there is **`no depth overlapping`**.

> Hence, the results should not change.

### Example 10.4: [Z-*buffering*]
- Consider the *z*-buffer shown in Fig.10.7 (a) where the numbers indicate *z*-values.
- If the square shown in Fig. 10.7 (b) is to be added to the *z*-buffer, determine the final state of the *z*-buffer.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cI0_wPkZmXOB9SOjUDy5J4hTKY9Y9qipXm13zH1dfqhEIOlgaErZjBt-6LzfRIwHYK56NHRuZUP4fe_UE6VfOwrrcfEZKAZ01bIQh69Ui3BYVsas_7SsbqCJHwf6OAs2xlCif5LOYmC_esTgLcL4qN=w802-h349-no?authuser=0)

### Solution 10.4:
- The final state of the *z*-buffer is shown in Fig. 10.7 \(c\).
- Adding various depths to the *z*-buffer will only change its state if the depths values are **`greater than or equal to`** the `stored z-values`.

> Note that the *z*-values of the pixels <img src="https://render.githubusercontent.com/render/math?math=[4, 3]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[4, 4]^T"> were replaced by those of the new polygon although they have the same values (i.e., 2) due to the existence of the equality on Line 9 of Algorithm 10.1.

### Example 10.5: [Z-*buffering*]
- Algorithm 10.1 assumes that the coordinate system used is **`right-handed`**.

> What change should be made to the algorithm to accommodate **`left-handed coordinate systems`**? 

### Solution 10.5: 
- In a <u>right-handed coordinate system</u>, the depth values (i.e., the *z*-values) **`increases`** **`outwards`** the screen that is represented by the *xy*-plane as shown in Fig. 10.5.
- In case of using a <u>left-handed system</u>, the depth values (i.e., the *z*-values) should **`increase`** **`inward`** the screen.

> Consequently, the condition appearing on Line 9 of Algorithm 10.1 should change to:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f40WE9o5xBCZ9YmNCBnrGfkrYnlkCh2iJYg0wKeSFzRjNo3vuULou2weG1Tm0ECDvcJybbvLCZM1hj2gYqSzJ4MmvaKF9mpEB5ZiTEA719HrPllMS9eRgCS-qhutv0onH8qQPos7U3lFxN3zh4BlL9=w785-h67-no?authuser=0)

> Notice that in case of a left-handed system, the *z*-buffer should be `initialized` to the **`largest possible value`** rather than **`0`** on **Line 3** of Algorithm 10.1.

### Example 10.6: [Z-*buffering*]
- In Algorithm 10.1 and in case two points having the same depth, which point should be maintained? How may we choose another point?

### Solution 10.6:
- According to Algorithm 10.1, and since that the condition on **Line 9** is *z* >= *zBuffer(x, y)*, the `contribution` of the `second object` will overwrite that of the `first one`.

> In case we want to always keep the first contribution in case of **equal depth**, we change the condition appearing on **Line 9** to:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f40WE9o5xBCZ9YmNCBnrGfkrYnlkCh2iJYg0wKeSFzRjNo3vuULou2weG1Tm0ECDvcJybbvLCZM1hj2gYqSzJ4MmvaKF9mpEB5ZiTEA719HrPllMS9eRgCS-qhutv0onH8qQPos7U3lFxN3zh4BlL9=w785-h67-no?authuser=0)


## 10.5 Space Partitioning
- ***Space partitioning*** is a `process` that `partitions` the `space` into <u>two</u> or <u>more</u> **`disjoint`** **`non-overlapping`** **`adjacent`** **`parts`** or **`sub-spaces`**.

> Each part or sub-space can be split recursively again into other parts.
> - These parts can be organized into a tree that is referred to as a ***space partitioning tree***.
> > Such a tree can be `traversed easily` to obtain the `correct order` of the parts in space.
- A ***hyperplane*** is used to partition the space.
   - Points on one side of the hyperplane belong to one of the sub-spaces resulted out of the partitioning process.
   - While points on the other side belong to the other sub-space.
- Practically, points residing on the hyperplane are assigned arbitrarily to any of the sides.

> A hyperplane may be a:
>    1. Point dividing a line into two rays.
>    2. A line dividing a plane into two half-planes.
>    3. A plane dividing a dividing a 3D space into two half-space.

> A hyperplane is defined as listed in Table 10.1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dS3jrsXdYt6uearffjvNjhr51i5Sgi8avhe3DcWRT7jEHHIfl-B5rc7D5JFsYUDssu-yq0yRpPs2YtT0tJtUmKKYtf42HzXr5ZaeH_A1miI25pQ25QBX9dAkrN6RdOmr8e5U4U71Ykt6u2sGD-YHtY=w1006-h208-no?authuser=0)
- Different space partitioning trees (.e.g, **BSP trees**, **quadtrees**, and **octrees**) are the outcome of different space partitioning techniques where:
   - The `number` of `dividing hyperplanes`.
   - The `number` of `sub-spaces` formed differ as listed in Table 10.2.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dS3jrsXdYt6uearffjvNjhr51i5Sgi8avhe3DcWRT7jEHHIfl-B5rc7D5JFsYUDssu-yq0yRpPs2YtT0tJtUmKKYtf42HzXr5ZaeH_A1miI25pQ25QBX9dAkrN6RdOmr8e5U4U71Ykt6u2sGD-YHtY=w1006-h208-no?authuser=0)

> In the following section, we will discuss BSP trees as an example of **`list-priority algorithms`** that can be used to determine:
>    - Which surfaces are displayed in the beginning.
>    - And which may overdraw them.

### 10.5.1 Binary Space Partitioning Trees
- As listed in Table 10.2, any space can be split or partitioned using a single plane into sub-spaces.
  - This **splitting process** can be expressed as a **`binary tree`** where a <u>root node</u> representing the `whole space` has <u>two children</u> representing the `two sub-spaces after splitting`.

> This binary tree is referred to as a ***binary space partitioning tree*** or a ***BSP tree***.
- The BSP tree algorithm (Fuchs et al. 1979a, b, 1980a, b) is an efficient approach to solve the visibility problems for ***static scenes*** where objects ***do not move*** (while viewpoint moves).

#### 10.5.1.1  Constructing BSP Trees
- The algorithm of constructing the BSP tree starts with picking up a **surface** or a **polygon** to represent the root of the tree.

> Note that the <u>BSP tree generated may differ</u> according to the polygon selected to represent the root.
> > However, rendering the scene should be the same regardless of the choice of the root polygon.
> - The plane of the root polygon is used to split or partition the scene into two sub-spaces.

- One sub-space is in **`front`** of the root polygon according to its **`surface normal`** while the other one is **`behind it`**.

> In some cases, polygons may lie on <u>both sides</u> of the partitioning plane.
> - In such cases, those polygons get split into parts by the root partitioning plane.
> - Each part is assigned to the corresponding sub-space.

> The same procedure is applied again to the front and back sub-spaces.
> - Thus, for each sub-space, a **`polygon`** is picked to be a **`child`** of the previous tree root.
> - This child's plane is used to partition this sub-space again into two sub-spaces.

> The procedure is repeated recursively until each sub-space contains only `one polygon`.

- This algorithm for creating the BSP tree is listed in Algorithm 10.2.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fq9nZtKZdJGduKCO-mVqfOvaSeTNOZcUov8u49sCFQ0HW5zG7nOdyXqFtWvWCbdqMYe5i1ftX-UKxjb8Jre3DeLaJEd5Br6z0Q-kNg2vPHxH-n201FVYghcwKcdIpCT8bY1zT5yeQBZOnm0_D0jGPw=w583-h464-no?authuser=0)

### Example 10.7: [Partitioning using BSP trees]
- Figure 10.8 shows a top view of a 3D scene that contains **`six polygons/surfaces`** where the **`normal vectors`**  to those surfaces are shown as ***arrows***.
   - It is required to partition this scene using a BSP tree.
   - Use polygon `"3"` as a root for the tree.

### Solution 10.7: 
- The partitioning process starts with splitting the space along polygon "3" as shown in Fig. 10.9 (a).
   - This step corresponds to creating the root of the BSP tree as shown in Fig. 10.9 (b).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwhQd4OHgaDWVvFltnrNWR3PLklK23Z8Ysz5hKsXPw8fOnYtqgocBi_TrRfnilZXd627DrwH6Xn0mAxR7yhp_pRxOK-v3CGVdwJ2vzd7o2nL_LhSeG5rih8pu2o0mkW6017E9U3IjNg-uUi9NB6VoG=w435-h481-no?authuser=0)

> Now, the whole space is split into two sub-spaces.
>    - ***Front***.
>    - ***Back***.\
>    with respect to the normal to polygon "3" that represents the root.

> We can split the front sub-space along polygon "1" as shown in Fig.10.9\(c\).
> - This step creates node "1" as a <u>front child node</u> under the root as depicted in Fig. 10.9 (d).
> - Notice that polygon "2" is in the <u>back of polygon "1"</u>; hence a back  child is created for "node 1".
> - Also, notice that no surfaces exist in front of "node 1"; hence, <u>no front child</u> is created for this node.

> Working with <u>back sub-space</u> of the root "3", we split along **`polygon "5"`** as shown in Fig. 10.9 (e) where there are **`polygon "4"`** in `front` and **`polygon "6"`** in the `back`.
>   - This step creates node "5" as a <u>back child</u> of the root and nodes "4" and "6" as its front and back nodes respectively.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwhQd4OHgaDWVvFltnrNWR3PLklK23Z8Ysz5hKsXPw8fOnYtqgocBi_TrRfnilZXd627DrwH6Xn0mAxR7yhp_pRxOK-v3CGVdwJ2vzd7o2nL_LhSeG5rih8pu2o0mkW6017E9U3IjNg-uUi9NB6VoG=w435-h481-no?authuser=0)

### Example 10.8: [Partitioning using BSP trees-choosing different root]
- Resolve Problem 10.7 using **`polygon "5"`** as a root for the BSP tree.

### Solution 10.8
- The steps of partitioning the space and creating the BSP tree are shown in Fig. 10.10.
  - Notice that the **`final tree`** created is **`different`** from that created in Fig. 10.9 (f).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eFWFJRnr9gsfTJ1od2wDk2hBZARFrUS5YpM6rrAXzbMk4G1FPYZ0hNa2-26U6wcbaYtsQyzYQ1YxO76yapE-UvplSrWo0ShqqMBVxsy41Tv_ZiCTY5TUb8Ojl0pnhXxFBWfaxHqwxej1ueG3s_ehTx=w459-h492-no?authuser=0)

### Example 10.9: [Partitioning using BSP trees]
- A 3D game is designed as consisting of a number of rooms specified by their walls.

> One of those rooms is shown as a <u>top view</u> in Fig. 10.11 (a) and as a <u>3D model</u> in Fig. 10.11 (b).
- The **`normal vectors`** to the `planes of these walls` are pointed to the inside of the room as shown in Fig. 10.11 (a).

> It is required to partition this space using a BSP tree.
> > You may use **`"wall 3"`** as a root for the tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dflJTPGMgUUS8Nzvdh-dq_8TATVgG9e9Yn-DE4XCi_B0uGi5mADuXFATGD-zneuXxP9SBP8a6GPJmPZ-Ti0ieWZit7TiyNZb2wiKh0Vu3X37D7dyL8ZJCoLcAUnAoPt7Duq8-xGn9ixV0_O6yqJhtj=w1006-h403-no?authuser=0)

### Solution 10.9:
- The partitioning process starts with splitting the space along wall "3" as shown in Fig. 10.12 (a).
  - This step corresponds to creating the root of the BSP tree as shown in Fig. 10.12 (b).
  - This also creates two sub-spaces; one in front of **`wall "3"`** and the other behind it.\
&nbsp;
- Complying with this partitioning, **`wall "6"`** is split into two parts; **"6a"** and **"6b"** that go with the back and front sub-spaces respectively.\
&nbsp;
- Now, partitioning the front sub-space along **`wall "6b"`** (Fig. 10.12 \(c\)) creates the front child **`"6b"`** for the root as shown in Fig. 10.12 (d).
  - There are no walls in back of **`wall "6b"`**; hence, no back child is generated for node "6b".
  - On the contrary, a front child is generated for **`node "6b"`** to refer to wall **`"7"`**.\
&nbsp;
- The same procedure is applied to the back sub-space of the root represented by **`node "3"`**.
  - This is by partitioning along **`"4"`**, **`"5"`** and **`"1"`** as shown in Fig. 10.12 (e), (g) and (i).

> These steps generate nodes **`"4"`**, **`"5"`**, **`"6a"`**, **`"1"`** and **`"2"`** as shown in Fig. 10.12 (f), (h) and (j) respectively.
> - The later represents the final BSP tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-EuXhzGBn-Q-Q7mFfozTUHHI2kDDMluDh8h1gXnXksb_0js2iRPORpDSXYXDK2PNLtp0WP8Ncik7M5Wb69NtEWF2ZVGIE7a4VVN4Sq1jfcUkCRfZxZ1tz1JBS_watUcJOmPaIZrcQmAKa4zDUfyLt=w338-h479-no?authuser=0)


### 10.5.1.2 Rendering Using BSP Trees
> Once a BSP has been built for a given static scene, it can be used to **`render`** the scene from an **`arbitrary viewpoint`**.
> - The BSP tree can be <u>traversed</u> to lead to an <u>priority-ordered polygon list</u> according to the viewpoint.
- Considering the root of the tree, if the `viewpoint` is in the `front side` of the `root's plane`, then polygons in the `back side` should be displayed first.
   - This is followed by displaying the `root` that may hide polygons in the back side.
   - Then displaying the polygons in the `front side`, which may hide the root.

> The **order** of **displaying polygons** is reversed if the viewpoint is in the back side of the root.
> - In other words, polygons in the front side are displayed before the root, which is displayed before the polygons in the back side of the root.
- **Finally,** the algorithm is applied ***recursively*** to the root's children.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cSUUQNC1zkTQxCFbzZXFhz7DCrxC8zL42q0Yf51M02unDKDOhzqF5JpwlnNwTR3z-P_8Dr6eOss4DkRny4dskE5Qgs49N5VcbII4FVvVqW44-HIwVgLpxIJNwVg5FufSxFF31-OJvEYFPdTSla24K-=w614-h383-no?authuser=0)

### Example 10.10: [Order of displaying polygons given a BSP tree]
- Figure 10.13 shows a top view for a scene while Figure 10.12 (j) shows the BSP tree to partition this space.
- Using the BSP tree, determine the order of displaying the polygons of the scene according to the **location** of the **viewpoint** as well as the **viewing direction** as indicated in Fig. 10.13.

### Solution 10.10: 
- The <u>first step</u> in the solution is to determine the **`relative position`** of the viewpoint with respect to the root node.

> In our case, the viewpoint is in the <u>front sub-space</u> of the root node.
> - Hence, the back sub-space should be displayed followed by the root followed by the <u>front sub-space</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cN-8MavzLycwG1c6wXe4iwToHctszFdFYXYVEksseIKjb40ToMH9q2KKMg5daHJyW5eMby368blEkOL3D79QvamEwpnqn1L-g6gl5VcOdeA7iWJZLf7W1DUZYudKk_ygrHgOn_HCsAllt4TaHPSgFA=w749-h420-no?authuser=0)
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fKSij_2Yuk6zJGxOupFjExP5zp2D-hjtG-xa4UMOaJ7-xhm0H8RuEVPDNJgqEj2wRAfYPWSMzfZEaqBthtUjE0Jlv1-_AifjRNz9ezoAkGAxa2WQKADNnv8iSC2QAognkmKXFUGm8vlu5RxHmGupo6=w750-h300-no?authuser=0)
1. The back sub-tree rooted at **`node "4"`**:
   - The viewpoint is in back of **`node "4"`**
   - Hence, the front sub-space rooted at **`"node 5"`** should be displayed followed by 4.\
   &nbsp;
       - The back sub-space contains nothing.
       - Display **`node 5`**.
       - The front sub-tree rooted at **`node "6a"`**: The sub-tree is the leaf node "6a". Thus, display node "6a".\
     &nbsp;
    - The back sub-tree rooted at **`node "1"`**: The viewpoint is in front of **`node "1"`**. Hence, the back sub-space should be displayed followed by the root followed by the front sub-space.\
    &nbsp;
       - The back sub-space contains nothing.
       - Display **`node "1"`**.
       - The front sub-tree rooted at **`"2"`**: The sub-tree is the leaf node "2". Thus display **`node "2"`**.
2. Display the main root; **`node "3"`**.
3. The front sub-tree rooted at **`node "6b"`**:   
   - The viewpoint is in front of **`node "6b"`**.
   - Hence, the back sub-space should be displayed followed by the root followed by the front sub-space.
       - The back sub-space contains nothing.
       - Display **`node "6b"`**.
       - The front sub-tree rooted at **`node "7"`**: The sub-tree is the leaf node "7". Thus, display node "7".\
&nbsp;
- **Conclusion:** the sequence of displaying the nodes is **"5"**, **"6a"**,**"4"**, **"1"**, **"2"**, **"3"**, **"6b"** and **"7"**.

> The projects of these nodes onto the image plane are shown in **`Fig. 10.14`**.
> > Notice that these are the same projections displayed in **`Fig. 10.11 (b)`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3co2lRwDDT_y5FFefDb3LTz1LtxuwHLTUTrqhuGUeZhTH68wD1yedT1yKCIWC_VZsdJTASL_WLyWlL4G28jq543WvDzusZHN7M157LoEAvsxCWT1NvPKfqSWi7M3aLguru3nREOP4Skg58YKaVkmNFZ=w715-h451-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d90xaS8xtiBc5CO9GGw1AlUvEOfeAc0BHU_3WLQzFALj5bUu46ltc0B62p-Y8vdwfgQnFncRGmSZdLdL83Glb2cYcbo7Dz2TaO4zweBmz90yhoyl4cM2L7DlJ14Bphb5dwom2yOQInKysHNTCq_LHY=w352-h220-no?authuser=0)

## 10.6 Ray Casting
- ***Ray casting*** is a `technique` used to determine the **`objects`** seen in an **`image`** through a **`camera`** by detecting objects intersected by **`rays`**.

> You may think of an image as a window that you use to see what is in the scene.
- Emit a <u>ray</u> from the <u>camera location</u> (i.e., center of projection) to intersect <u>each and every pixel</u> in the image and <u>extend it</u> until it hits an object in the scene. 
   - The point of intersection is the location of what should be seen through that pixel.
   - The color assigned to the pixel under consideration depends on the ***radiance*** emanating from the ***surface*** of the ***object*** at the ***point of intersection***.

### 10.6.1 Ray Through Pixels
> As mentioned above, a ray is constructed for each pixel.
- In order to determine the equation for the ray, you need to specify:
   - The location of the camera in space, which is <u>known</u> (i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}">).
   - And the location of the pixel in space (i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{P}">) , which can be <u>estimated</u>.

> Figure 10.15 (a) shows the location of the camera at <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}"> along with three vectors;
>    - **up**, which points **upwards**.
>    - **towards** which points towards the image plane.
>    - **right** which is perpendicular to both **up** and **towards**; i.e., **right = towards x up**.

> Do not get confused between `these axes` and the `view reference coordinate system` discussed in Sect. 9.1.1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eNRtcnD_Qx0zpS8arIUQ5sWe6VxnN8vH3OecC4m9PN0gfWPa310v3x-xt9AWDblwcl0PFz9fM920NqygZjuoz_OK_fDkioefdagpFe4yvHAH91Y4yaZ-63uQ1_C_dr4R6tmXWA1-wH9ylsJQcOl3U-=w485-h498-no?authuser=0)
- Figure 10.15c shows the dotted triangle <img src="https://render.githubusercontent.com/render/math?math=\bigtriangleup\textbf{P_0P_1P_2}"> that appears in Fig. 10.15 (a) from the relationships depicted, we can write:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dGAOTs3m_k8sAjiHcm9lc8XXbvD_PV4SXyc8ekiw49rqDCaXeA-h_bXsP1ZdgrUfe-hHlnMLl8x4OFLO8YR5oxFbb1VQmgRDkCB60eQsmrCCJK71U2VKufQeK24JVFNrx9aIBSwGEeRqVaIno8q0eq=w824-h87-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_0}"> is the 3D location of the camera.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2}"> are the 3D locations of the `first` and `last` pixels in the `current image pixel row`.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{up}"> is a **`3D unit vector`** that points upwards.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{towards}"> is a **`3D unit vector`** that points perpendicularly to the image plane.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{right}"> is a a **`3D unit vector`** that is perpendicular to both <img src="https://render.githubusercontent.com/render/math?math=\textbf{up}">.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{d}">, representing the **`focal length`**, is the distance along the direction **towards** in world coordinate system units (e.g., millimeters).\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the viewing frustum or field of view (FOV) horizontal half angle.


> Hence, the **`3D location`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{P}"> of the image pixel <img src="https://render.githubusercontent.com/render/math?math=[i, j]^T"> can be determined as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dk6ePnt6eU3NEvh8jbm4IjE4rtull7O3een9ST1nHX6VSJ8YPtf0YWIASaL7fxgiic6dC27nrNKqkiDnbgfxdnBsKESoLnMz7ffs7VggRvAuXb9QxHxjYlSblsLQyF2GcXj1RlZg-wmzHw2nvgz0f0=w787-h90-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{P}"> is the **`3D location`** of the pixel under consideration.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{P1}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{P2}"> are the 3D locations of the `first` and `last` pixels in the current image pixel row [Obtained using Eq. (10.3)].\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{i}"> is the **`pixel count`** in the current row.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{width}"> is the **`image width`** in pixels (i.e., the number of pixels in each image row).


> Note that <img src="https://render.githubusercontent.com/render/math?math=\textbf{P2} - \textbf{P1} = 2dtan(\theta)\textbf{right}">.
> - This value represents the image width in `world coordinate system units (e.g., millimeters)`.

> Also note that the center of the pixel <img src="https://render.githubusercontent.com/render/math?math=[i, j]^T">is <img src="https://render.githubusercontent.com/render/math?math=[i + 0.5, j + 0.5]^T">.
>    - This is why the fraction 0.5 appears in the equation.