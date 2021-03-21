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

> Such calculations may be done at **surface vertices** while the **rest of the points** comprising the surface are **`assigned colors`** through ***shading***.
- ***Shading*** is the `process` of `assigning` <u>shades</u> of <u>colors</u> to <u>pixels</u> or <u>points</u> based on their **`angles`** and **`distances`** to **`light sources`** (i.e., according to variations in lighting).

> Different angles and distances with respect to light sources result in different degrees of shading.
- Figure 11.22 (a) shows a box when `no shading effect` exists, which results in the `same color` getting assigned to `all faces of the box`.
- On the other hand, Fig. 11.22 (b) applies `shading effect` where the `same color` is assigned to `all pixels of a given surface`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fhv4dV_dQtu0gFxoKBIqjfDakkEWjD8t7lBq6u5rl0HYt49UMW4LTj8DT9WbN7baTxxSNv6-fgbQ5r-_bK1TfebZH80bacd_ZT5_cVe5PZwC_pgzXISt1AlHC1Sp24IhzGg_2MDCYWKY2TxNs1THwd=w1006-h275-no?authuser=0)
***
	In fact, the most common types of shading or shading models used on 3D objects are:

1. **Constant shading**. An example is shown in Fig. 11.23 (a).
2. **Flat or faceted shading**. An example is shown in Fig. 11.23 (b).
3. **Gouraud shading**. An example is shown in Fig. 11.23 \(c\).
4. **Phong shading**. An example is shown in Fig. 11.2 (d).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dOxSFRk6j0Lg2JOUaR3AMSE5ls9lpd-epYM8XttAkjmLzaz4wChkZNGOpbTjH7Ibplg70RYDSj3UMCuq00hu2kChZz61pwEim21zNF3R-zKfCZTiXtPvYDawNOigYtpAPvBsCxMxJz5WfpunvavIsZ=w1006-h299-no?authuser=0)

> Among these types, the <u>quality of the images produced</u> increases from constant to flat to Gouraud while the best quality is achieved using Phong shading model.
>> `Increasing` of image shading `quality` comes with **`more expensive computation`** that gradually increases to reach its **`maximum peak`** with Phong shading.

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
> - But produces ***not very realistic images*** for 3D models especially with **`curved surfaces`** and when **`specular high lights`** are expected as shown in Fig. 11.23 (b).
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

> Consider **Figure 11.25 (b)**. If this triangle is rotated to show a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}">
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
- The triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{B}\dot{C}}}"> is depicted in **Figure 11.26**.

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

#### 11.5.3.2 Parametric Coordinates
- As discussed in **Sect. B.2.1** --> considering a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> and an internal point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}">, the **`parametric coordinates`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> are calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cJCLVLlny4QgLOZR9roG_VdQhYc6uasgnXJwAqQ-AvYPZ359HaP95H2MnEWhmPDsKTOElRxYNE8iwlzyFUF09AmJI4e9LRklHd6f7XpF_SCKhVajvzG9MVAd9e7vHuNkUTNUxJKMBOwV8YDGenpmBk=w728-h218-no?authuser=0)\
where **.** indicates the **dot product**.
- Then, the **`intensity`**, **`shade`** or **`color`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}}"> is defined as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eX0n4c9ic4ni8MDNw7EwdlZS2WzPwmeJC26xzUUfycEdWszFGEseM08vLQm5hrx8Evojybli9RdttOQvGLISUMnoBxFCAx6HnAuCteze3g7w72Xkw1F_KemQS9fbVQAbbGHUQrESvEH7Q7wOUU3-8B=w718-h46-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{P}}}"> are the **`intensities`**, **`shades`** or **`colors`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> respectively.\
and <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> represent the **parametric coordinates** of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}">.


#### *Example 11.20: [Intensity using parametric coordinates]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} = [0, 5, 0]^T}">.
- The intensities found at the vertices are:
   - 100.
   - 150.
   - 200.\
   respectively.

> **Goal:** Calculate the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> using parametric coordinates.

#### *Solution 11.20*
- Consider <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}"> to be the origin of the **`parametric system`**.
- Using **Eq. (11.44)**, the parametric coordinates <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> can be calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3exZSA2YeDaxQ40mtLk9VBFt-E1fwmmnQmV-Gdpy2U3R3xRuHlpDlx3JDz1slJOIGd9V9TZ7_CtzIk98TzJ4NI8JWSK0nSgWHBlMKubwrkMpWuJXtKKDBUL7uJ3Lj3ovcDDIlckVLyFahQAOqxnyw5s=w673-h144-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ctLBvmoVeDZgxMKmiVxSnLO7ShQX53hwGykGHCVm5LHKsIekP0El7V_H7z__agvQL1KMO1xei0Y4Jy0DPPg-TrdYAbXpoDoec4NYxTNhtD1V_-dyv17i81YPEKOmSUJE1f9flYavcz4Wctpi4Bm2-A=w380-h440-no?authuser=0)


#### 11.5.3.3 Barycentric Coordinates
> A **point** in a triangle can be expressed in **barycentric coordinates** as a **`triplet of numbers`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_{\dot{A}}, t_{\dot{B}}, t_{\dot{C}}]^T}"> as discussed in Section B.3.

- These coordinates; i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{t_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{t_{\dot{B}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{t_{\dot{C}}}"> correspond to ***ratios*** of the ***sub-triangles*** formed by the **`vertices`** of the **`triangle`** and the **`internal point`**.
***
	Example

> Considering a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}">, the barycentric coordinates of an internal point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> is estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cTixTLLUUzUu9ulYgD65A__GOcBqU-NkD_3cwberSk65p26dq5n3iBA4ApUGgEmSn-zTWJlRR4YRCG6IO8dpvJs3bmkmAWJk-Xj8VVtY7xIlrUS8uDDcamzJW-cQY0FpjVM7D7qpET4i1qjWESIXdM=w896-h139-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{A_{\dot{C}}}"> is the **area** of the **subtriangle** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{A}\dot{B}}">\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{A_{\dot{A}}}"> is the **area** of the **subtriangle** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{B}\dot{C}}">\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{A_{\dot{B}}}"> is the **area** of the **subtriangle** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{C}\dot{A}}">\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{A}"> is the **area** of the **triangle** <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}">, which is **equal to**  <img src="https://render.githubusercontent.com/render/math?math=\textbf{A = A_{\dot{A}} %2B A_{\dot{B}} %2B A_{\dot{C}}}">.
- Hence, the **`intensity`**, **`shade`** or **`color`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{P}"> is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3efjrBWNEaXz4IzFsJsjesnphslvVcHHrvbzrVi9zkOTqs9l1PZhbQ_OwH1igruFwngVm46eti65WKWSnZtgtOVtN5S_-xBIJSDle6f4zXmS-AdVZNCPeAQtM6Ho-2xUoe6_tFCmfCzIJf0Ntd-9R4S=w854-h60-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{I_{\dot{P}}}"> are the **`intensities`**, **`shades`** or **`colors`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> respectively.\
And <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_{\dot{A}}, t_{\dot{B}}, t_{\dot{C}}]^T}"> represent the barycentric coordinates of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}">.

#### *Example 11.21: [Intensity using barycentric coordinates]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 5, 0]^T}">.
- The intensities found at the vertices are:
   - 100.
   - 150.
   - 200.\
   respectively.

> **Goal:** Calculate the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> using **barycentric coordinates**.

#### *Solution 11.21:*
- The triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> is depicted in **Figure 11.27**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3faFdWzBoNJ73wznXwZhKPkHfUlyskY56CUNT7uh2idfgLEvhMl2Itg0EIATIAUgo1AIx4Um9Z89YPyfssh9nQEk0fZYwd7C-zQyVGHStrdUP6ojRHGUYWwQlbFQPnL3DFQKWmsSvwyaLRAJCom8Fg-=w894-h269-no?authuser=0)
- The area of the triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dxKiuD57CjdA3C97bE9HDKbHLphfwj6UC4R0hXF3wAobqBC20EjoHZ9yfLEO9XEYMGAlHJbtvs3CQd27goO3XYKB0Z_J89yyaDVeeK2LZe7l2Nrj0sU0XxJV9sfDNfrFsYsV5LgupRBJgp1MHuq71C=w807-h89-no?authuser=0)
- The area of the subtriangles <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{A}\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{B}\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{C}\dot{A}}"> are the following:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cR5d_OohSNCon6rPOMaQATrevQQUo3zbs9w4yfPGsL7aRzo4zu1b9mDxsKEk8eEPFf4AmRunahRo6xRCEzzv6-fnUG0MCiuKPHCyYZbCsA9surSu141eS3049T7kQUX47F5zIebLjAdV5KfH9p5z4F=w775-h228-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eRYu7_L3Lg6uaQ-UdnO6d3KyQ3ggwZOcKY8pvnl52d99J-ZAw1q9Z1byyrT7DNie8Pd13wsU7cCVKfnHHP7RQA5B6-e6ZlbKpXvgLQBp5S-thTQGS92GGuLPLv3gj__jAIusR3PAV3LlEOoYYorCBo=w685-h58-no?authuser=0)
- Thus, the ratios are calculated using **Equation (11.46)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dzBd4us5lImcTUebhgSZGhdHxeDLHrctQSg1S_Ah1nqhn7ZqxwTvm5U8is4622UQrUEzjval6QCICrK_dVlL4Vv1oCQTtLAT1X-fRGGlVkxIXRqCFVO9EiU1tR_mTBefEwWb9H1cAZCGs3u8CyrNHT=w798-h126-no?authuser=0)
- Hence, the intensity at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> is estimated using **Equation (11.47)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3en-klEa3PXrc5P-GUQN7xP1Mli4uZCR-NlQSiFXFsSZsnUFAzpAoesT4OJ2qoDnXP4Q6Eg8VoBHM27SZf6jEW6ghrsx641rI-FeV0CwvrecNWfDjdW4yBE_lxE9VHoHZv5c4IxWqf13SG8gRXf53jW=w839-h125-no?authuser=0)


### 11.5.4 Phong Shading
- ***Gouraud shading model*** uses the <u>colors</u> calculated at the <u>vertices</u> of a polygon to <u>interpolate shades</u> across the <u>polygon</u>.

> Consequently, if there is a **`specular highlight`** (i.e., a **`bright spot`** appearing on **`shiny objects`** when ***illuminated***) near the center of the polygon, it will be missed.

- ***Phong shading model*** avoids this problem by proceeding as follows:
  1. **Step 1:** Obtain the normal vectors at each vertex of the polygon being shaded.
  2. **Step 2:** Interpolate normal vectors for each pixel among vertices to get <u>one normal vector per pixel</u>.
  3. **Step 3:** Use the normal vector obtained at a pixel after normalization to calculate the **`intensity`**, **`shade`** or **`color`** at this pixel using a **reflection model**.

> `Advantage:` Phong shading results in a **`more realistic look`** than Gouraud shading especially at specular highlight areas.
>    -  This comes with a **`cost`** of **`more computation`**.
***
	Note: Difference between Phong Reflection Model and Phong Shading

- ***Phong reflection model*** is <u>not</u> ***Phong Shading***.
- ***Phong reflection model*** --> uses an `equation` to assign `intensity`, `color` or `shade` to points based on:
   - Surface normal.
   - Material.
   - Illumination.
- ***Phong shading*** is an `interpolation process` that is used to `interpolate normals`.
   - This shading process may be used with Phong reflection model or any model in this regard.


#### 11.5.4.1 Scan Line Interpolation
- Similar to what was done in Sect. 11.5.3.1, the **`normal vector`** at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> of **Figure 11.24** can be estimated by:
   - Linearly interpolating the **`normal vectors`** along <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{B}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{A}\dot{C}}}"> to get the **`normal vectors`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}">.
   - These are:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e33gOpfPYXXUvilAEiB_t2z7h4FJWRcIJps5TzEDHV9ZhAkjRxKZG4Bw4RplRSg_gamOuD9VBZ1BDW5PJCYnIVez-WLSjhaVhBZPHuh8plr3xnuOEhFxEe3KW6YBm2CYTyq77IIM2VPEij0A9V0Xhz=w879-h244-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{C}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{D}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{E}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{F}}}"> are the normal vectors at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> respectively.\
And **||.||** denotes the norm.
- Once <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{D}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{E}}}"> are obtained, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{F}}}"> is estimated by ***linearly interpolating*** the normal vectors along <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{D}\dot{E}}}"> as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dycT_hJHjfpdfP--iNQHXGvD_BAychWQAPZgsDCui-x7Tpjh3-yklVDQ189WQBJgTnIN4N5LRrFeO1Ta3ImoyIY12N3oIB8BRuqi9EXMBziajgySccTM74zOZChNMvvwNK-27J5o_uWUaGfVHuV-FU=w846-h102-no?authuser=0)\
Where where <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{D}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{E}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{F}}}"> are the normal vectors at  <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{F}}"> respectively.\
And **||.||** denotes the norm.

#### *Example 11.22: [Phong Shading-calculating normal vector using scan line interpolation]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} = [0, 5, 0]^T}">.
- The normal vectors at the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> are:  
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}} = [3, 4, 5]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}} = [7, 8, 6]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{C}} = [10, 10, 7]^T}">.\
   respectively.

> **Goal:** If Phong shading is to be applied to this triangle, calculate the **`normal vector`** at position <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}">.

#### *Solution 11.22:*
- The triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}\dot{B}\dot{C}}"> is depicted in **Figure 11.26**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d8i5I_zAOubyKzTPLTobWryJp_ubJEwpEXKQFpnlMWfPURO5jYq_4yIDuU9AOQal958ytR_OLFjAwphHC0K20WZxP_VTcj4HiQieOOxGw9Jchvrvy8tTzeylrvleHi0gogf_e3cmYJODnTYV3z4ucm=w457-h149-no?authuser=0)

- **Step 1:** Get the normal vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{D}}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{D}}"> using **Equation 11.48** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cOX7kkSc0Z4gPXroDRtGd6nhPH_1VmnHbBV5hixQIOR0W9HWxiGtsaSf3PvFmsCpI6-YtZTxep3FWVpla8T7OAAIQd88Ku8UhEMBgEIxMe66dVGHCqVa07Eq5v93fFiPaXwrxaKKY_5_8AQ3TPuuiB=w831-h459-no?authuser=0)

2. **Step 2:** Get the normal vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{E}}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E}}"> using **Equation (11.49)**.
    - Note that it is easy to show that <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{E} = [3, 2, 0]^T}">.
    - Thus, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fh-S4xgdxqhv9EKg36SvCN3wLGmKA-pN1AZzBPS3s3gCobiNTeRV01T91niPtNe0UKXsyWLLo85WOgzyEEGCtNsHqmOGLAnAGoBNgzr-rJooSZA7ZthW-33moqQbYAyv7ArB5SyfSalOlnzi4llSpw=w822-h375-no?authuser=0)

3. **Step 3:** Get the normal vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{P}}}"> at point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> using **Equation (11.50)** where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3edI_c6fGe2jPyvrWLMtoYb-HipbXmJ2fmUDyYt1KwdT_tboOL0oocxFXYxnKGvJj8ZAvzHYlC2hJS3fDDMAU_Xi_mwmV72Np4qb5gj2mVNlNBkkTtRXJ9YUbBAuhA5mqsQcn33R5LKK8J4yE-zGxQ6=w732-h384-no?authuser=0)

#### 11.5.4.2 Parametric Coordinates
- As done in **Section 11.5.3.2**, a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> in a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> can be expressed in parametric coordinates <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> using **Equation (11.44)**.
- The coordinates can also be used to get the normal vector at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> if normal vectors at the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> are known.
- This is estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3djoRfmwxEmsmwLdg8W5SjDgmqs4CVy0qG2K06Y10vPx-7ZojfJwAC6QQ_NZ8UXZRoB4INTPGkRTviHluC4YkTRZVviWlvHL6eVaqh-VedKw4quqqoJPJssTPBO6FhhKXXfU9B3EnBkvjG1Xm5jVWK_=w783-h80-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{P}}}"> are the normal vectors at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> respectively.\
And <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> represent the parametric coordinates of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}">.


#### *Example 11.23: [Phong Shading-calculating normal vector using parametric coordinates]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} = [0, 5, 0]^T}">.
- The normal vectors at the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> are:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}} = [3, 4, 5]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}} = [7, 8, 6]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}} = [10, 10, 7]^T}">.\
   respectively.

> **Goal:** If Phong Shading is to be applied to this triangle, calculate the normal vector at the position <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}">.

#### *Solution 11.23:*
- Consider <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}"> to be the **origin** of the parametric system.
- Using **Equation (11.44)**, the parametric coordinates <img src="https://render.githubusercontent.com/render/math?math=\textbf{[u, v]^T}"> can be calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eDQebaAKYI-J3IKrk_XhsMrJTaKNEe8l4qAzfYwMTNUelR1rxJepcGs3sNZxG7bC2ilh9AtH7xxkbqdkdFh19hOm8MRyb0UjjcfkNKaC1FM-q7PE6QefcY1mUHcQ7-2QL-T5YCpWcTtM-gSBRGYhY3=w441-h505-no?authuser=0)
- Hence, the normal vector at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> is estimated using **Equation (11.51)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d7PQFdLNuJJtN3k0GFeVKSch_e-p2R5T6DprP-LE_Fzf5K29N3NcIkTih8KWixY7c1_O4iMu6WMESK9nBlpDyvodKu28FY6EXFrdcRJSDyM7kR1MOT1ZYYOeolIqLRTwWyPSwOSkVQ-CiaIr1rUrs6=w932-h188-no?authuser=0)

#### 11.5.4.3 Barycentric Coordinates
- As done in **Section 11.5.3.3**, a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> in a triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> can be expressed in barycentric coordinates as a triplet of numbers <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_{\dot{A}}, t_{\dot{B}}, t_{\dot{C}}]^T}"> using **Equation (11.46)**.
- The coordinates can also be used to get the **`normal vector`** at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> if the **`normal vectors`** at the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> are known.
- This is estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3djdbmBgj0VF938yx9vO3qS3GobD3vnCGmBa1eWJQyAv_14TiMjzP6Hf80h-PG4nlQr9KCX4EIiDE_RHPhCra3xn_ylwqHIJakr_Ow9IZYB893ZgsmegKsSxFBFz276pcHj5JIsC1NrPaqo7r32-Bi3=w949-h140-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{C}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{P}}}"> are the normal vectors at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}"> respectively.\
And <img src="https://render.githubusercontent.com/render/math?math=\textbf{[t_{\dot{A}}, t_{\dot{B}}, t_{\dot{C}}]^T}"> represent the barycentric coordinates of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P}}">.


#### *Example 11.24: [Phong Shading-calculating normal vector using barycentric coordinates]*
- The vertices of a triangle are placed at the positions:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A} = [0, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B} = [5, 0, 0]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C} = [0, 5, 0]^T}">.
- The normal vectors at the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{A}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{B}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{C}}"> are:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{A}} = [3, 4, 5]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{B}} = [7, 8, 6]^T}">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{n_{\dot{C}} = [10, 10, 7]^T}">.
> **Goal:** If Phong Shading is to be applied to the triangle, calculate the **`normal vector`** at the position <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> using barycentric coordinates.

#### *Solution 11.24*:
- The area of the triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{A}\dot{B}\dot{C}}"> is calculated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3deyeOIuaR1plAgRrCvbl4LxxnJOKLGgyaIilWkTJMkrBT-BcLzF3QMpS0ROckhtgfl9Bhd0evoOlJNB5mQprx9tN0vJAFGfW-OyIGtv6xUHYJrR2b6BT4Ke5CG4Zc3RTnCAmaweBaA128uKfbJuQtW=w810-h94-no?authuser=0)
- The area of the subtriangles <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{A}\dot{B}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{B}\dot{C}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P}\dot{C}\dot{A}}"> are the following:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cuENRChbMQSVFRpgzsoso9qvV3_y3sSXgjuroTkBRUuDQxe6r7FdTUu0JQ-C2tNnOqTIFkh7uodZK_ZvGxL9uirtSPGP9WFreUb0Q2leq70u1qEc2WwlihMtyB16BWsvs9UAccy9tzy8kXqio6z22R=w855-h296-no?authuser=0)
- Thus, the ratios are calculated using **Equation (11.46)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwtd-vPgYzw2A8Auwl9ILqjgtw-X5a58gsQFBOKIRdqx4CnBCa4G5L1MjIbUuIsXUgfrQ58CFfOL7Wkk9m7sW72K5pzNOsa0xJzS27eKaF3ujuaZllET-aU695ExoWWyuGNk6edyvoNlc6Mb7-6BI2=w775-h107-no?authuser=0)
- Hence, the normal vector at <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P} = [2, 2, 0]^T}"> is estimated using **Equation (11.52)** as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3efoGEWlix87sVQu5Ms8hWBtp_nbFAxKjC1TVtKKatJoOWns7P8FP6QFoLRTpcVie_3gl5-8MSP2Ihw3dov6DdH5LZe1QWsPUvUbmlIVghqHAXbQr_zDjRK-ZLRer944ISS-3DBcmmJKoKayQUbvj59=w815-h214-no?authuser=0)

## 11.6 Shadowing
- The ***shadow*** of an object is an `area of darkness` the object causes by ***obstructing*** that path of a ***light array***.

> Casting a shadow is the process of generating (or simulating shadows).
- **Figure 11.28** shows:
   - A light source <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{L}}">.
   - A triangle <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P_1}\dot{P_2}\dot{P_3}}">.
   - A horizontal infinite plane.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f7g99nS5koGezkB_Mfwu63N1daM9QEY73uxIInNKwTRXju7XwIXQ-J8CEVfp8mw1jSvnNbWBjfh7KhXQZiewSEMhgSNSwcaWRfoVSXI89ahKqCQab_nU69zYp6Wndtsii2d65N9DuOvDsJNg8ZQHGv=w523-h163-no?authuser=0)

> Sharp shadow for the triangle is cast on the horizontal plane to form the triangle:
>  - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\triangle \dot{P_1^'}\dot{P_2^'}\dot{P_3^'}}">.
***
> The following algorithm is used to get the locations of the vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1^'}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_2^'}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_3^'}}"> .
   - **Assumption:** assuming that the **y-axis** of the world coordinate system is pointing upwards:
1. **Step 1:** 
   - Get a vector connecting the light source to each vertex. i.e., <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1^'}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_2^'}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_3^'}}"> .
2. **Step 2:**
   - Extend these vectors until hitting the horizontal plane.
   - The vertices of the shadow are located at the points of the intersection with the horizontal plane.

> Thus, the location of <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1}}"> is estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cWaaptarhuEDINyLLbQpAus2XyUJmiwuOcro6fLT1Oy4VmkoGXGtWh7WqmAdMJPcdKyOcuAQ2zaeANBn26fjGCm2g5tvwXuCmyBWtNrFrwul41YZl9jaFwxfk8FXs7ILK12THOxc7U7CyCdj7MDRq-=w472-h57-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{L}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1}}"> are the locations of the **`light source`** and the **`point for which the shadow is cast`** as <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1^'}}">.\
And <img src="https://render.githubusercontent.com/render/math?math=\textbf{y_1 %2B y_2}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{y_2}"> are the y-components of the vectors <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{L}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> respectively.

> Note that the previous case is not a generic one as it has some restrictions.
- **First restriction:** the object is a polygon having defined vertices.
- **Second restriction:** the shadow generated is sharp.
- **Third restriction:** Finally, the case assumes that the shadow is cast on a horizontal infinite plane.

#### *Example 11.25: [Shadowing-determining points of sharp shadow]*
- **Figure 11.29** shows a triangle with vertices:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1 = [3.7, 3, 5.1]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2 = [4, 6, 7.6]^T}">.
    - <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_3 = [6.8, 8, 8.2]^T}">. 

> The triangle is placed in a room as shown near the floor and a wall.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c_xMM6Zl5eYX2ey0zD80unMjZAg5U5YKc2S7GTFCrtwqkvp54Q_rgozT1r3esH3rnVtvqU2BlLAT4F-iWdsTSv7CgfKnObPYrABIssHgraa1zpsZu2IlXWYb8U9T5TCwEGFGf-XMUZfsWl8dICzsHS=w545-h281-no?authuser=0)
- **The floor** coincides with the ***zx-plane***.
- **The wall** coincides with the ***yz-plane***.
- Also, a light source <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{L}}"> located at <img src="https://render.githubusercontent.com/render/math?math=\textbf{[10, 10, 10]^T}"> casts a **`sharp shadow`** on the floor as well as the wall.

> Determine the positions of points <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{I}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{J}}">.

#### *Solution 11.25:*
> There are more than way to solve this problem.

> We will discuss one of them below.
1. **Step 1:** Determine the locations where the vertices cast shadow on the **floor** (i.e., the ***zx***-plane) using **Equation (11.53)**.
   - These are points <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1^'}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_2^'}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_3^'}}"> where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cWDMGkpiCF6k67Q4Uzf7LZKxoCI77Pe5srAWMHcAOMU9OwAW1Yf6nwUP5-NLd02nqABc0taQ3wKf_i5DWw03MNBvTUP19rXBNSJoMW4EXLPV6KBmXxqZsM3N5eQe_N5o-XQuPp_2Ramo9J1If7IFkW=w397-h90-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3edpVJse2a0u5BbmmXFeAXLeCWPug9x2flrnrihtRBWeAjD74bQpOrU8s6ZWCPX9WlwF95sngdtOSwACQ0oYaPFPIAnQ3ly4bG95btAjuqilGUBcu5vvI88wB7oktFb3pXigSsnaLSa1zwFgypo_OSE=w543-h298-no?authuser=0)

2. **Step 2:**
- The following deals with a line as a path between **2D points** on the ***zx***-plane.
  - Thus, points <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_1^'}}">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_2^'}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{P_3^'}}"> can be regarded as:
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_1^'} = [1, 3]^T}">.
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_2^'} = [-5, 4]^T}">.
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{p_3^'} = [-6, 1]^T}">.\
     respectively.
   - Now get the equations of the lines <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{p_3}\dot{p_1}}}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{p_2}\dot{p_1}}}">.
   - The following uses a ***cross product*** of homogeneous points:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c_Ppe5CL3T4nMKFnhTHjxgaD_xUWc-6k0PhmuLqj1RH2_u3de7N-C80BYXhWe3Bqc7ap4J4g1UsjpXZ_-78_qO57DFDvB14DKgyGEGs33lfgNhwCW5R1QTCog0rteJaCHeZyKf1bX0_9BDWTxLieBJ=w441-h152-no?authuser=0)
3. **Step 3:**
  - The point <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{i}}"> is the ***intersection*** between  <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{p_2}\dot{p_1}}}"> and the ***z-axis***.
  - While the point  <img src="https://render.githubusercontent.com/render/math?math=\textbf{\dot{j}}"> is the ***intersection*** between <img src="https://render.githubusercontent.com/render/math?math=\textbf{\overline{\dot{p_3}\dot{p_1}}}"> and the ***z-axis***.
  - Note that the ***z***-axis on the ***zx***-plane is represented as `x = 0` or <img src="https://render.githubusercontent.com/render/math?math=\textbf{[1, 0, 0]^T}">
  - Therefore, **i** and **j** are estimated as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-tBrC8ngiNRnvFazvP1hsXmilS9IKnG_FdcIH6X1VDeszljoVZkAKbfRc98ygVo3ySQvr22k9R5NuzyJY5QVayIHb6-dt14JIKuNlfa12yxSD7K-yEhRyObVutcX1YJm4DSPnxG3dzo0tD-9-TQb4=w626-h231-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fA7QrCdWW5_m1Ssx1Dx-DBJXmlEr9fVBco-TdKdZQPawtlxhClrA28YyIJomQcORXD9rE4xPpkCMC0mV6-TDRP343M-m-whAClYwn_ftvITxxiGUG6e7Xe4FNj-QaDk1Q5O7XO9tYmoVyi8FMOt3SK=w932-h324-no?authuser=0)
