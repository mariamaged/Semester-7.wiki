# Computer Graphics - Mapping Techniques
> **Abstract** -->
> - The concept of mapping centers around applying images (sometimes **real world images**) to **`graphical objects`** to:
>    - Achieve more interesting **computer-generated images**.
>    - Or to add realism to **rendered images** without computing additional geometry.\
>   &nbsp;
> - The images used in this regard are referred to as ***maps***.
> - Maps add <u>new characteristics</u> to the **`materials`** and hence to the **`objects under consideration`**.\
>&nbsp;
> - `Type 1:` For example, ***diffuse*** or ***texture*** mapping is used to paint an image onto a surface.
> - `Type 2:` ***Bump*** maps use their ***intensities*** to add ***wrinkles*** and ***grooves*** to the final images.
> - `Type 3:` Other maps add the ***illusion*** of ***reflection*** of ***objects*** that ***do not exist as 3D models*** in the scene.
> - `Type 4:` Similarly, ***refraction maps*** are used to give the effect that objects that do not exist in 3D space are seen through other objects.
> - Other types of mapping exist as well.\
> &nbsp;
> - Different spaces are considered when working with maps:
>     - Map space.
>     - 3D space.
>     - Final image space.
>  - Transformations among these spaces should be handled appropriately.\
>  &nbsp;
>  - Also, mapping treatment of **`planar surfaces`** is different from that of **`curved surface`**.\
> &nbsp;
> - One may think of the mapping process in different ways.
>    - For example, a **3D vertex** may be projected onto the **`output image`** and the **`map`**.
>    - Then transformation is utilized to apply this information of the map to the output image.\
>    &nbsp;
>    - The process of mapping can be viewed another where the ***surface meshes of the 3D model*** are ***flattened*** and map information is applied to the flattened meshes.

## 12.1 Mapping Spaces
- Three spaces or coordinate systems (**Figure 12.1**) are observed for mapping.

1. **First space:** 
    - The first is the **`modeling space`** or **`the space in which the models/objects`** are created.
    - As shown in **Figure 12.1 (a)**, this space maybe a `3D space` with `three principal axes` (i.e., a `4D space` in homogeneous coordinates).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cUM6P6SPGY3C67tZIaDCPUko94QeAxRXXhorZYh87W_DbvEd1sj9cuxbNj7jNykKCmH8MC71W4YZYoSGvQ-Y-HoTm_rkxnLZ1TJfgif77wKA2Co3IoG812PTp-9dR-v0xRBINI1VISIi5EoYzl9r0L=w312-h286-no?authuser=0)

2. **Second space:**
   - The second is a space containing information that will be mapped to objects.
     - It is often an ***image*** that is referred as a ***map***, a ***uv-map*** or a ***texture array***.
     - Its **`information`** is in **`discrete pieces`** that correspond to **`pixels`**.
     - Each of these pieces is called a **`texel`** or a **`texture element`**.
     - As shown in **Figure 12.1 (b)**, this is a `2D space` with `two axes` (i.e., a `3D space` in homogeneous coordinates).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f1hPHeGaC7_RJX0T9A45wm-s3xGHb_k93byu-Dyc7cCl1qsWpqYlG-UQGXlr_hWQtXrEHKRrjgme52U7OiCetBenP1b5Ng0L8ULfqUece_EY4QUGG6YwehhN9UgDqvHPHmyXO8pbjoFU6S3zN4HLZ7=w259-h290-no?authuser=0)

3. **Third space:**
   - The third is the **`output image after mapping`**.
   - Similar to the previous, this is a `2D space` with `two axes` as depicted in **Figure 12.1 \(c\)** (i.e., a `3D space` in homogeneous coordinates).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3clyKbvpzak8P0qBPluVkvbOyeCODDHXc025FeqQ46rdC7NeM1OoZAh0tM9sTKXDMrO7BAnGGQYXtYM7JlJW6RRUzCLBcAX4YEKYXeZyyGSjEsrJxcCsPjdz1bKMc2QqbEHGm55tioFoXHqLZzJYOKL=w301-h293-no?authuser=0)

## 12.2 Mapping Steps
- A **3D vertex** is projected to a **2D point** on the **`output image`** using a ***projection technique***.
> This projection represents the `transformation` from the `first coordinate system` mentioned above to the `third coordinate system`.
- Also, the **same 3D vertex** can be projected onto **`the map`** (i.e., the `second coordinate system above`) to determine its location on that map.

> Patches surrounded by three to four projected points can be transformed from the map.
>    - **From the source image to the output/destination/target image**.

> On the contrary to logical thinking, mapping is performed from the **destination image** --> to the **source image** as depicted in **Figure 12.2**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dF3snJ4d9ec0-JAjT_OLemVYyF2LolR8yhmv_1doS_P_wUOJVWmWW0ExVm5zrmV4ckr_zjnPfBdTRL2zm5lAEwXOlWerFWBzzkiVeiqxcE3lRBGxhKJStQuBrODAiJrBstl4kBOOhg9FKYMbfCw_5z=w879-h310-no?authuser=0)
***
	Mapping Steps

- Specifically, mapping process is implemented in a number of steps.

1. **Step 1:** Start with a pixel in the target image.
2. **Step 2:** Jump to its corresponding location in the source image and retrieve its color.
   - This is done through a transformation matrix. This is discussed in Section 12.3.
3. **Step 3:** If the location in the source image falls between pixels (i.e., position contains fractions), ***bilinear interpolation*** should be used as discussed in Section 12.4.

> These steps are depicted in **Figure 12.3**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fOCHb5l3TGy9nf_GZjH4CvHwSGcPWxKAf_faj4cUJW9yiiO9YL1fiPu5hRFu03Dd2WgtE5DQLYzDTg2gjxBAY4yNS1qi6nn3Q963r8iy3yXRdeXL6g3VJKVAdUMNXcROZxMUhUbFdkFlT3zKa1JQSB=w1006-h412-no?authuser=0)

## 12.3 Transformation for Mapping
- As depicted in **Figure 12.3**, Step 2 represents a transformation process from the **`target image`** to the **`source image`**.
- For ***planar surfaces***, this transformation may be achieved through different methods (e.g., ***homography matrix*** or ***affine matrix***).


### 12.3.1 Homography Transformation
- In order to map `four points` -->
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_1, y_1]^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_2, y_2]^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_3, y_3]^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_4, y_4]^T}">.\
  to four other points
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_1^', y_1^']^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_2^', y_2^']^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_3^', y_3^']^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[x_4^', y_4^']^T}">.\
  **eight equations** must be solved <u>simultaneously</u> to produce **plane projective transformation matrix**, which is represented by a **`3x3 matrix`** that is called **homography matrix, H**.

> This matrix is used to accurately map a source point  <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p} = [x, y]^T}"> to another dimension one <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p^'} = [x^', y^']^T}">.

- That is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eak5fIX0qmgxGPaCYz8inXIUx8dpcJDk9gU8wD15pqhWrNZuVnYm-J1jLnzweSd3sDgdO2LtGKQwtvdoEyj5wZ9fUe5mc8dzWXOAmF3ewbJcaXkADa9OnUkipcu33OaV75IiNIzRnVwD9_boN7jj7N=w935-h77-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{p}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{p^'}"> are the **`homogeneous source and destination points`**.

- **Equation (12.1)** can be re-written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fugTzhAW0e80q1XfeixDn7Kca2a-MEkBWdFV96DOHT6-JPWs5BRDeEul3mHM7vC02VLpqkLt_6Y1D1SmeXW8N8CVjAkSBFxRV0d7vN6l-vnHaE5uRIBb1CGNmdrho4Ze2VAAg1IzAQ5XLMpA43WyRm=w962-h192-no?authuser=0)
***
	How to estimate the homography matrix?

- A pair of corresponding points contributes to two linear equations for the elements of **H**.
- Removing the scale factor by dividing by the third component, we get:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eUbLua7U4E3FgmfxzSY8Ei0qbzyzDiEXxyhcYRzIlpkDsS497_myjoZTL1iUXkjxp9zTuQhk2GXau9x4Z4c6sCgCMgYPXV9yku2rjX9fgeg47xU41YLNyZhdgcVxDMxd3KBFg9DRzs-gWWQelBMfVX=w972-h111-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e4yxYm1rbuK26v9lH-l_mDgXpRvWCEEDfL7DkbgAqihDDhG0hJXaxFzqT5inz60_uvbMVVkvcA2qeJ5znnVUAh_mqE0WL1sdlb7qNIGdMjLQtyzeLrZ8G6ztBw7Wl7E82gDV-W-uTWkD6OCvS09xoG=w980-h114-no?authuser=0)
- Consequently, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cY4jYlRp_4H8vSNjJjdHv1pOeDfc9pWftfi1DD-Z2GsllmDW9_-cJwX6_ujeIHXmF_sPVUJmatFwgg7wTyrTcZgQx1Ha7bzMJlqwmIi4UYU0HjBigVRoU1aDKgrro_T1nGBhxuqbHy_Mou9BxSLews=w956-h40-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e3rEQuHrouTHlF99DfTZdEG_ECJ1XIRzhfIAOSIVzJuRsOctek3-jVB5ONX3ux0EKICCNB4pzrSW8FUaFrVeGzE5nem1ssJiBOySlohsDj0ry4w-_1lFaTCSDKGUsm6RdDRtMRWBSe1zJY0a1te_J-=w937-h98-no?authuser=0)
***
	Homography Matrix
- The homography matrix, **H**, has **8 degrees** of **freedom**.
- The homography matrix can be defined through **`four corresponding pairs`**.
- Having four correspondances results in **eight linear equations**, which are sufficient to solve for **H** up to a **scale factor**.

> We choose one matrix term to have a certain value, e.g., <img src="https://render.githubusercontent.com/render/math?math=\textbf{h_{33} = 1}">.
>> Thus, the eight equations can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e7vb8EVLR1FOqAhaHxQ7J7O30wwH3pXzcNM1f9YyeHZB9rqGMg1GVJBuGrgHRSocPcK4fUQdAjpwmeKMVMhTLLH7Hpdg5MY93S1UBqiLC87eIZezDjAo3Y_p06Y9uzhC_vhpNpvyAc5GGSIzrkcNmd=w905-h323-no?authuser=0)
- Consequently, a solution can be obtained as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dWqPGdtIdLFNcNm9GuKuo3zR73I6GRTHqvec35dyJZG8GB5kXGIoE1ZjAh2nl6Rnl3-ZGABtLUt_Kuu0QVDXt7gyAIq9JVHfDib9QtalfNfeMpiY6DBd73JG9cTwqtnqnbeBP1E1AIY7eUqpqzO00K=w894-h87-no?authuser=0)\
Where **h** is an **8D vector** that consists of the **`components`** of the homography matrix **H** --> <img src="https://render.githubusercontent.com/render/math?math=\textbf{h_{11}, h_{12}, h_{13}, h_{21}, h_{22}, h_{23}, h_{31}, h_{32}}">.


> If the location in the <u>synthesized target image</u> is <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p^'}}">.
> - Then the location in the <u>source image</u>, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}">, is given by:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cFklM7C1dzkDQf3k_6XuDMTesicc3DSV6IL3kdQ91dobjsB0VLCBgdNSAP3euaaSJxm3gNDIyyngyGz8ltSheupj2tVCRaEse5lkSfpNJTbQQDzx71KRNoM_atjd4vu26Czayg8PjTTEjRdw7_n3mh=w814-h61-no?authuser=0)

> **Bilinear interpolation may be used at this point to get the intensity of the synthesized image at the location <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p^'}}">.**

### 12.3.2 Affine Transformation
- Instead of working with **`quadrilaterals`** and **`homography matrices`**, it may be easier to <u>split each surface</u> into <u>triangles</u> as shown in **Figure 12.4**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cBIBNpOzsH09hl_u9W7Ag1AurnkRxlxy8B06VyBl21HWH6Z4tswrmjmwvImUAN6mYofIkRNDn3uK6gOeFLTDDklm30_A9j217_2wzfVRguZItIQbfBJPHJdl0gXHT1bEENCwEAJQJHGpA1Mevqey17=w903-h234-no?authuser=0)

> In this case, a **`3 x 3 affine matrix`** can be created to ***approximate*** the ***actual results*** of the **`3 x 3 homography matrix`**.
- **Advantage:**
   - The affine transformation matrix is a **simpler type of transformation**.
   - And has **6 degrees of freedom**.
   - Hence, it can be fully estimated using `three pair of points` --> mapping one triangle to another.\
&nbsp;
- As depicted in **Figure 12.5**, suppose that a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{p_1}\dot{p_2}\dot{p_3}}"> where:
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1} = [x_1, y_1]^T}">.
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_2} = [x_2, y_2]^T}">.
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_3} = [x_3, y_3]^T}">.\
    is to be mapped into another triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{p_1^'}\dot{p_2^'}\dot{p_3^'}}">, where
      - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1^'} = [x_1^', y_1^']^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_2^'} = [x_2^', y_2^']^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_3^'} = [x_3^', y_3^']^T}">.

> In other words, we need to find a **`3 x 3 transformation matrix A`** that maps a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}"> in the **`source triangle`** to another point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p^'}}"> in the **`destination triangle`**.

- Thus, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cJ34YEDGF6UR-ZFih9Q1Fd9eAQMImvb5X5BFOuYRBFDO8Nka3Ux6EDzj-46KW-7r5Gn4yx1OFCRWjb3o5AGOVrqW4WnKUh4y5XT5gbYVQ4rIRytD6avqgITUNFzQRa41Hyzc1KKp5UWVX-LKEL_-Eg=w926-h82-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{p}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{p^'}"> are the **`homogeneous`** **`source`** and **`destination`** points.


> We can write as **Equation (12.10)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3feoWOjtXeJ9-Wu4HIYh6k643m1RbK5W_V4JNfxSq1NUGEDDLbfK6m4bxbP2C6Kl6nMi5cRJ-7pbW013ELK7BDcxHEtIVHYsXJL5-RM0D1FB5zoXnvaV3_cBfhr6wZJDZ94Bf9q6dL52-5DAfRKgMCt=w916-h186-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{a_1^T, a_2^T, a_3^T}"> are the ***rows*** of the ***affine matrix***.
- Since we have three pairs of points, we can write:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3egNFS8QNIWy-mp9OTLcllYQTUbTbRWKukVcok_4k19Rpd3ifejNrH5Ff18eIRyF2mqiUacHm6GwrHz7c1Q8CGn_pJXog2ayOEIuEVnWP8xvaPA1Twdzkj2GjY6tSb6Yy1sG83culSJwFPbrcoB2w1B=w981-h166-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1}, \dot{p_2}, \dot{p_3}}"> are the ***three source vertices***.\
And <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1^'} = [x_1^', y_1^']^T, \dot{p_2^'} = [x_2^', y_2^']^T, \dot{p_3^'} = [x_3^', y_3^']^T}"> are the ***three destination vertices***.


> Then the first row in matrix ***A*** can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eaIv6YhrB9lWikh3m9qYfPELdzNQ4OgRUn2UA3fs1EqXoOhdXP_-oS4CYZDBe48y3ntqO4tjwJI7m0YRko0ya7C14wCVu821WC0ZsH2f8N_D5LWi0CkrbbKDzuJE8uTfHP1B6Y6qje99Ll_6QyiMms=w975-h164-no?authuser=0)
- Similarly, the **second** and the **third** rows can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f_r2zIsCPBpjzsvSUTmqcq_Qo0oEvrttDIgm2ohu6lOAvYOKUMccktfMV95xsexfbhzIUL5xuq76Z6HexQQXEO7wl6BCvvg9I6LlmpD9Mj6CUUVa7YA_-9XNg5ErdL9-0NNLn7XAJzTp9mBjUeoKml=w966-h161-no?authuser=0)\
and 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3edXNXpufRuDbr43LDzWARH-c7MUqz2RsfTr4u1DJK9W463NgAbXLwnOXhLpgpZqun4TOONE7K2qtuK37_XN7pUVFns00wvm3MppVyh4pLbZ5c9UIGxhPgMu_ziHNKNwNWpLza93Y6eK8vcyhdnpX6z=w937-h160-no?authuser=0)

> As done with the ***homography matrix***, the transformation from a destination point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p^'}}"> to its corresponding point source point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}"> can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e9Bs0Jbhs_kuNLHe3BE0QnKc7EteoFXxlajyRrKBThp_nz7StKPJwKSOnRqKg5vQ1sfx6DaspuU_c2pIirn-ruWEO-HJFXps1LOt3XHsRlI0Rjrg_24dbm2_-G2COeagiDCmLSTjHlUGgKlISpDfQa=w556-h276-no?authuser=0)
***
	Example
- **Equation (12.16)** has been used to generate the box sides shown in **Figure 12.6** by `splitting` each `four-sided area` into `two triangles` and then mapping through affine transformation thereafter.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6Vt1Sf4ExOgdWHvvmrG1lzwSK2t8cIJcNpC8uoBy2PlVjwqj3RBbIUlOD8cD7IqFVdaIpM1yhmazkSEmS44KOAXpknQieu1nY49GZpHL4jzt155Owyx2KQtCUm90lsaFY_cTkS50daPVeE9BRCLKX=w858-h273-no?authuser=0)

#### *Example 12.1: [Affine transformation matrix for mapping]*
- Derive the affine transformation matrix used for mapping from triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{p_1}\dot{p_2}\dot{p_3}}"> where:
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1} = [5, 3]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_2} = [3, 2]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_3} = [5, 5]^T}">.\
    to triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{p_1^'}\dot{p_2^'}\dot{p_3^'}}"> where:
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1^'} = [3, 8]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_2^'} = [9, 6]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_3^'} = [7, 4]^T}">.


#### *Solution 12.1:*
- **Equation (12.6)** can be used.
- Thus,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f10O3-tcLRyOBwIsC0hPeaEFXl3TUFKe1w1CoXLpQsT9DbWhPfsueUh8ZzP3yBPwWWON3UFQKann1W6jGfxmOG5IRCN_CZWm3bNaJmHqSf7wiysrhMFRf3azz3qIqH52Npdl0V1lO0_j1YWUeDH4cC=w806-h141-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d9RCAwM5Lbm6tzz9m4FgSILNL7DLM9i3Ck3xEw3twwfyul5XRuJApBB2YevaTcmWf9277CpV1ePia7ABcVM402E4LxejAHlAeLuzgDWDPVkfOnCGDRDrpdgEI7J4R7mrkOIf0kGl6vq0LDIlxkuHbf=w592-h437-no?authuser=0)

## 12.4 Bilinear Interpolation
- Applying the inverse of a **`3 x 3 transform`** matrix will locate the position <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}"> of the **source intensity/color**.
- In **homogeneous coordinates** --> the result is a **`3D vector`**  <img src="https://render.githubusercontent.com/render/math?math=\textbf{p = [x, y, s]^T}"> and in order to get the **`real 2D location`**, each element must be `divided` by the `third element`. ***s***.\
&nbsp;
- Thus, the source intensity/color position is expressed as: 
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{[\frac{x}{s}, \frac{y}{s}]^T}">.
- These operations may result in fractions --> <u>the position falls between pixels as shown in Figure 12.7</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d-mo7AnRJuGkkNkiTZ4jPQJtl6h0mEWLVWwcBchslUX_Q3EpyyVExk5iFoD76S2is1Fz2RMLK4c63_LGJPhPDRTkN34xvGK-38OLLGqKvTMoctulMno3JdUNC-vzQiEGcpKq1jvyKOHTk-svWRzRd0=w744-h408-no?authuser=0)

> In order to get the intensity/color at the in-between point, ***bilinear interpolation*** must be used.

- Bilinear interpolation consists of ***successively interpolating*** intensity/color values along the ***principal directions*** --> `the rows and columns`.

1. **Step 1:** Interpolate along rows:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dGZW2agNGHjJPiIszxTUnz-jfQWZJmtdIdAvzKGjaXAdtQlGM5MuaqjLNs3t52TrphWrBndWw4PME91ioPwgJz025pJEmeuYr9WzwCZGJL0SFjSw87S0r6vycQeUrYvf4QezYpAwHqcuggDIwprjQm=w1006-h145-no?authuser=0)

2. **Step 2:** Interpolate among columns:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fHol18Pab7Gf3NhSTk9HeGcipx1VQz3TfkHCl8uWLjY0Uc3VzJfP3psmPmgHr1CiWREP4VKF-n5Tuc3q4JMXeRJWpraoMbc2Pp2vSLgZWKdpBMkDo48IudoxNVWlWZemGUcQGnzp7aiIB-7XlXStVs=w1006-h109-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{I(\frac{x}{s})}"> is the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[\frac{x}{s}, \frac{y}{s}]^T}">.


> **Note:** Switching between these two steps -->
>   - Interpolation along columns then interpolation along rows results in the <u>same outcome</u>.

#### *Example 12.2: [Intensity using bilinear interpolation]*
- **Figure 12.8 (a)** shows the **`upper left corner`** of an image -->
   - The intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[0, 0]^T}"> is `100`.
   - The intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[3, 2]^T}"> is `109`.

> Use bilinear interpolation to get the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[2.2, 2.7]^T}">.

#### *Solution 12.2:*

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f_RLAzLkv3FZM8ohMmUNCRPxtkpzEy5LVz1tKzCJi0XEfm3rt5ZjIXQlHT-H9OYKyGuVTmvFAdsQ27uxgsWk7gCwU1oxCJJH2LKBk-JGhnGysPD3-eJ8SlSjwpF356IV7APs4YDpwGAupo5AJx4h0G=w1006-h419-no?authuser=0)
#### *Solution 12.2:*
> Consider **Figure 12.8 (b)** which shows point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{c}}"> at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[2.2, 2.7]^T}"> and use **Equation (12.17)** to interpolate along the rows.

- Thus, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cH7nI0nSu7O3m8dJBH1_DlcTfERKhnUJUyyC-Goaezmu7-k0hbYxYkBXkLzAm-AfcGtlNXz5ufhoQ_Bkb_CKCjGAOZJbCvWtXmxcY9MS67OntdoOzVc4hnC_a4vAW5b4tUfAwGbUWOl-6XcA-GAgZ7=w618-h341-no?authuser=0)

> **Final answer:** The intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[2.2, 2.7]^T}"> should be **`approximated`** to the **`nearest integer`**.
> - i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{I(x_\dot{c}, y_\dot{c}) = I(2.2, 2.7)}"> should be approximated to <u>106</u>.

#### *Example 12.3: [Intensity using bilinear interpolation-barycentric coordinates]*
> **Figure 12.9 (a)** shows the `upper left corner` of an image.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cRAihGCWABAZBrUEQVk8oxVqbZChq7KD3dqxCrZ2trjzx_GmI_Kc1OPDRX-mKUbnI7JXCFYPjBi5EtOF3Z63xhuAxNieqTG6PxJyAjPj_aOVckiiHMWCSbQsBDag0su5VTf2KHJAGcbKBH4i4WIuI9=w1006-h441-no?authuser=0)
- Consider the triangle with vertices:
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{a} = [2, 0]^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{b} = [4, 2]^T}">.
  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{a} = [0, 4]^T}">.

> **Goal:** Determine the **`intensity`** of a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}"> whose **`barycentric coordinates`** are <img src="https://render.githubusercontent.com/render/math?math=\textbf{[0.4, 0.3, 0.3]^T}">.

#### *Solution 12.3:*
> The answer to this problem has two steps:
1. **Step 1:**
   - Get the `Cartesian coordinates` of point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}"> whose `barycentric coordinates` are <img src="https://render.githubusercontent.com/render/math?math=\textbf{[0.4, 0.3, 0.3]^T}">.
   - This can be done using **Equation (B.16)** as:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e7cWOuP2Elst1uhTTIpftT_lqoEELw_D07i03rNzYwzGUqqX8UiUxYy3U4nwD1IOijWZHJdwt7ZuNbOXhKbdiZgPoi4ABeVMZdmSuF4JdKlYeWVlN6GlXWQU69iHWtr1TXFHn04p-M-QpaAkTAkWYf=w862-h117-no?authuser=0)

2. **Step 2:** 
   - Get the **`intensity`** of point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p}}">, which lies along column 2 as shown in **Figure 12.9 (b)**.
   - We use **Equation (12.18)** to interpolate along this column.
   - Thus,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e9yUU5I-NkKLTGCLxEJrvM1Wh9jMcRLflz7Nz2aZquIzxwHEgBNDAxuBWgwESMcOUX6SpiUE4z7-rBU5PFWQCJqA3V-Sg0MbvIWd0qXGohfq_LO-cI5oh66rJ-bzjDyJ1NhjIlewvnvC16U3bNExOD=w887-h165-no?authuser=0)

