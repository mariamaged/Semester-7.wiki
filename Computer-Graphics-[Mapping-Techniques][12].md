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

