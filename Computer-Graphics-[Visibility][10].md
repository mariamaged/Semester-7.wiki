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