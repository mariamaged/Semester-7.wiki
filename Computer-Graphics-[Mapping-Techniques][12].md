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
     - As shown in **Figure 12.1 (b)**, this is a `2D space` with `two axes` (i.e., a `3D space` in homogeneous coordinates).\
&nbsp;
3. **Third space:**
   - The third is the **`output image after mapping`**.
   - Similar to the previous, this is a `2D space` with `two axes` as depicted in **Figure 12.1 \(c\)** (i.e., a `3D space` in homogeneous coordinates).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3clyKbvpzak8P0qBPluVkvbOyeCODDHXc025FeqQ46rdC7NeM1OoZAh0tM9sTKXDMrO7BAnGGQYXtYM7JlJW6RRUzCLBcAX4YEKYXeZyyGSjEsrJxcCsPjdz1bKMc2QqbEHGm55tioFoXHqLZzJYOKL=w301-h293-no?authuser=0)