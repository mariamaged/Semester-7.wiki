# Computer Graphics - Illumination, Lighting and Shading
> **Abstract:**
> - In order to achieve good rendering results, the **`scene under consideration`** should be ***illuminated***.
> - In this chapter, we will discuss **<u>illumination</u>** and **<u>lighting</u>**.
- **Illumination:** is the process of transferring `energy` from `light sources` to `surfaces`.
- **Lighting:** on the other hand, is the process of `computing` the `luminous intensity` at a `surface point`.

> Light rays may:
>    - **Option 1:** arrive **`directly`** from light sources to scene surfaces.
>    - **Option 2:** they may get **`reflected off`** or **`refracted through`** other surfaces before arriving at the point being lit.
> - **Option 3:** in addition, some objects may cast shadows on others; a situation that affects the **`final intensity`** of the points being lit.

> Thus, illumination of a scene can be ***direct*** and/or ***indirect***.

## 11.5 Shading Models
- In the previous sections, we discussed how lighting effect is estimated using **reflection models**.

> Such calculations may be done at surface vertices while the rest of the points comprising the surface are **`assigned colors`** through ***shading***.
- ***Shading*** is the `process` of <u>assigning</u> <u>shades</u> of <u>colors</u> to <u>pixels</u> or <u>points</u> based on their **`angles`** and **`distances`** to **`light sources`** (i.e., according to variations in lighting).

> Different angles and distances with respect to light sources result in different degrees of shading.
- Figure 11.22 (a) shows a box when `no shading effect` exists, which results in the `same color` getting assigned to `all faces of the box`.
- On the other hand, Fig. 11.22 (b) applies `shading effect` where the `same color` is assigned to all `pixels of a given surface`.


***
	In fact, the most common types of shading or shading models used on 3D objects are:

1. **Constant shading**. An example is shown in Fig. 11.23 (a).
2. **Flat or faceted shading**. An example is shown in Fig. 11.23 (b).
3. **Gouraud shading**. An example is shown in Fig. 11.23 \(c\).
4. **Phong shading**. An example is shown in Fig. 11.2 (d).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dOxSFRk6j0Lg2JOUaR3AMSE5ls9lpd-epYM8XttAkjmLzaz4wChkZNGOpbTjH7Ibplg70RYDSj3UMCuq00hu2kChZz61pwEim21zNF3R-zKfCZTiXtPvYDawNOigYtpAPvBsCxMxJz5WfpunvavIsZ=w1006-h299-no?authuser=0)

> Among these types, the <u>quality of the images produced</u> increases from constant to flat to Gouraud while the best quality is achieved using Phong shading model.
>> `Increasing` of image shading quality comes with **`more expensive computation`** that gradually increases to reach its **`maximum peak`** with Phong shading.

### 11.5.1 *Constant Shading*
- Constant shading applies `one color` or `one shade` to ***all points*** of the object as shown in Fig. 11.22 (a) and 11.23 (a).

> This shading model produces ***unrealistic images*** from 3D models.

### 11.5.2 *Flat Shading*
- One of the simplest and easiest shading models is ***flat*** or ***faceted*** model.
- In this model, `one color` or `one shade` is assigned to `each face or surface` as shown in Fig. 11.22 (b).
- The important factors affecting the computed color are:
1. The **`angle`** between the <u>normal</u> to the surface plane and the <u>vector connecting a point on the plane (e.g., a vertex) and the light source</u>.
2. The **`intensity/color`** of the surface.
3. The **`intensity/color`** of the light source.