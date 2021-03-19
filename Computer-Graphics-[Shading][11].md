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

>  - This shading model is **computationally inexpensive**.
> - But produces ***not very realistic images*** for 3D models especially with **`curves surfaces`** and when **`specular high lights`** are expected as shown in Fig. 11.23 (b).
>- Since it is <u>fast</u>, it is suitable for <u>preview purposes</u>.

### 11.5.3 Gouraud Shading
- ***Gouraud shading*** (Gouraud 1971a, b)(which is named after Henri Gouraud) is used to better simulate `gradual shading across polygonal surfaces` according to <u>differing effect of light and color</u>.\
&nbsp;
- The idea is as follows:
   1. For curved surfaces approximated as polygons, obtain the **normal vector** at **each vertex** of the polygon being shaded.
      - The normal is calculated as the **average normal** of **all polygons** meeting at that vertex.
   2. Calculate the **`intensity`**, **`shade`** or **`color`** at this vertex (e.g., using a **reflection model**).
   3. **Interpolate colors** among **vertices** to shade **internal pixels**.

> Different methods may be used to assign colors to pixels.
> > However, the same results are expected utilizing any method.
> - **Assumption:** The following sections assume that the polygons to be shaded are ***triangles***.
> - According to the `available input information`, one method may be preferred over the other.

#### 11.5.3.1 Scan Line Interpolation
> Coloring a pixel inside a triangle can be done using a (1) **`horizontal scan`** and (2) **`bilinear interpolation`**.
- Consider the triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> shown in **Figure 11.24** with known shades at its vertices.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e3cLO9awkduxJV9kxsMd49QwhFlgD2T_TbC8zNisYDoiyOsko2lYuNddTNLC6pgi5rpZglN8CqPtyJCvYzoG39E9KGRCf-jDcCm4piugaxJT4xHb6dtn02y5zhK6Na5eyuR_aZR5s5cNKUQss7REEz=w959-h333-no?authuser=0)
***
	Obtaining D and E.
	
- The **`intensity`**, **`shade`** or **`color`** of point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> can be estimated by linearly interpolating the shades along <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{B}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{C}}}"> to get the shades at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fuxp9aTfCtCO1L6FimH2Bg__8lZKQtn1gMaj9m_EFxRyFFJ1bjvvWTESDwjyY3f8CGI_YT9P6LFFyVgk8V5Lgov4jWIZqCKF1aDIghetUqOyaju2__kFCUZpBWA2xmVOkOocleQfBF7KSRgBBUk85g=w765-h102-no?authuser=0)\
and

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cbYHP0KRhyA6huHqnnHsOe7c554Mzxvjm4nOk9ygQb5fk8oc0iWHHt5T-somhpLZpMGcr9BSyVzYv83bp5C4Kazf17uvYJAE3v5RKgFbho94oyLsJI5cvMHYwFLCTipqAktk-tKtj5CHPvHYzOlk3V=w796-h112-no?authuser=0)

where <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{C}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{D}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{E}}}"> are the **`intensities`**, **`shades`** or **`colors`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> respectively.\
and <img src="https://render.githubusercontent.com/render/math?math=\textbf{||.||}"> denotes the norm.

***
	Obtaining F

- Once <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{D}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{E}}}"> are obtained, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{F}}}"> is ***estimated*** by linearly interpolating the shades along <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{D}\dot{E}}}"> as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eCNIz8K6powutRYbSdW9IafOBDQ_CvrHpgZT22zctbVvNeBfFgdtCmrXEQU539ZNQQvu-1J-CJhVWXLeYJzerTkHbqm9WbxIkfDdrEnihXOU0IsrS5yzTwR_SLhPaechMKMY-yZzHG8Jtjr3_TCYgN=w946-h111-no?authuser=0)

where <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{D}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{E}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{F}}}"> are the **`intensities`**, **`shades`** or **`colors`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> respectively.\
and <img src="https://render.githubusercontent.com/render/math?math=\textbf{||.||}"> denotes the norm.

***
	Rotating
> With this technique, a problem may happen when ***rotating a shape***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cMLTm_O1sOOvOO6klSctIzQ3dIXNViC5eI12X-EnBa8L9xYgDujvIUcCePz_tfhdY8ikVDQlvlDPqfsD38G9lgVwbdYYeKmxECqicV-FASYEJDiE2Qx_KriFa6HmTrgsyJewClIJ5fnXwTn8weRU4b=w978-h242-no?authuser=0)

> Consider **Figure 11.25 (a)**, which shows a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}">.
>    - In this case, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> gets its shade from <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{B}}}">.

> Consider **Figure 11.25 (b)**. If this triangle is rotated to show a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{C}\dot{A}\dot{B}}">
> - In this case, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> gets its shade from <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{B}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{C}\dot{B}}}">.

> Hence, different results might be achieved.

#### *Example 11.19: [Scan Line Interpolation]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} = [0, 5, 0]^T}">.
- The intensities found at the vertices are:
   - 100.
   - 150.
   - 200.\
   respectively.

> **Goal:** Calculate the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> using the **scan line interpolation method**.

#### *Solution 11.19:*
- The triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{C}\dot{B}}}"> is depicted in **Figure 11.26**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d8i5I_zAOubyKzTPLTobWryJp_ubJEwpEXKQFpnlMWfPURO5jYq_4yIDuU9AOQal958ytR_OLFjAwphHC0K20WZxP_VTcj4HiQieOOxGw9Jchvrvy8tTzeylrvleHi0gogf_e3cmYJODnTYV3z4ucm=w457-h149-no?authuser=0)

- It is easy to show the positions of:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D} = [0, 2, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E} = [3, 2, 0]^T}">.\
   where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> are the intersections between the horizontal scan line **y = 2** and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{B}\dot{C}}}"> respectively.\
&nbsp;
- **Step 1:** Get the intensity <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{D}}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> using **Equation (11.41)** where:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fWuErIdeaFclH9TIhgKaofHH1P4kQCqJSy4JISau2TTyN37FUwVBHcPYRD2oAmT__WAvrxZGVcFSDtcP0W2DfdZIj12A8ZQB0vK5gMDjCe-Qjbu6VcJ4oDUEyFxzH_kUp9eqFMk1nC8UmC_PmQFQCC=w466-h172-no?authuser=0)\
&nbsp;
2. **Step 2:** Get the intensity <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{E}}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> using **Equation (11.41)** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6_OY-MG8qRsREmYf2WLVPFo91_UvilVbbAPmbfe_I03635w0lMWEEgg4GVfXyE_aTlVtP9exiaFyA1bR_5xEgHtMUZExKU3AJRiKXpFJSWtmd51FSASAUkd2uGVdljIatxXsGlTUJMgMaPikI0b9g=w445-h173-no?authuser=0)
3. **Step 3:** Get the intensity <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_\dot{P}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> using **Equation (11.43)** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6-d6meZY7LQuLT3_WZWNMbOw_m8xJ2Iwcfa7IAw8co6bBo57sYQXU9SSZXQn96bz3da3qN7LEUlv-JuzyAs1GUXt8uxabPepgyiKXMwhAotxKP67VPbRGDOx6L4cMp4GmLat6iaixX9XA2-0ig5UN=w360-h79-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e1f4Y7JqXraMUWSyss_K7cuiKK1-MGfMfss_Abe85AgScDNgq7DJUuU-q9oouuboCJQ-JS0Y6n93ekOu-nLV9iAhvCAzJY_z5qNyi1E0P92Fs3dsGdI_gjBM17zHtJUi5efMdcaZvsKwugmESYFxWq=w457-h129-no?authuser=0)