# Computer Graphics - Mapping Techniques
> **Abstract** -->
> - The concept of mapping centers around applying images (sometimes **real world images**) to **`graphical objects`** to:
>    - Achieve more interesting **computer-generated images**.
>    - Or to add realism to rendered images without computing additional geometry.\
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