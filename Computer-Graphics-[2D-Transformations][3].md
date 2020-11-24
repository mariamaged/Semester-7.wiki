# Computer Graphics - 2D Transformations
## 3.1 Translation in 2D Space
- The translation operation in `2D space` is performed when a `2D point` is ***moved*** or ***translated*** from a position <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1]^T"> to another position <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2} = [x_2, y_2]^T">.
   - In this case, the **`magnitude`** and **`direction`** of the translation (ore movement) are characterized by a **`2D vector`** <img src="https://render.githubusercontent.com/render/math?math=\textbf{t} = [t_x, t_y]^T = [x_2-x_1, y_2-y_1]^T">.
   - This vector is referred to as the ***translation vector***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cXbyqNApyrOxVYu2A3Fwi7pgw874SZuEtYH8jp7Dn_eSmTKrh5xVUgQMFe2UI1JqXK7PE07x9jOmR5giA0iemhj-PztfMVhudQ-i0ha6YvHXof3ulnsForz2psgBHy9Mn3eo0GwooPFAD8WhB8VP_N=w920-h147-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eUnQToWOcMjpP-m6LTs4bpCZ3NlmbLQSHzaqfkTGHv6yJXMf9Yr6GVvWAuGJLOcHmUeIK3I073FoJH2pgGpmfV1iT3uEPkXWFIOcbIlKcxZjglhka4B-4rz3AAEJQ4LAMrPYB18i7SrnFcvpeEvze4=w994-h323-no?authuser=0)

> Hence, in order to translate an `object` in 2D space, `each of its vertices` is to be translated using this equation.
***
	Homogeneous Coordinates
- To translate a homogeneous `2D point` <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1, 1]^T"> to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2} = [x_2, y_2, 1]^T">, we use:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dfdf2Vs8VE0baWPC2jJ2i8uuH2SH6EdPe2cETFFPIQfuSJWkSw-0v0k-kbonD8LF7DsNp9VGf0ZYD-vYV3nX-o3UAh7re18O6ewMpD0hgiNNio0KSexjEpk9Jj04rtBgU835gIDhHty79i_5kHAEZR=w943-h166-no?authuser=0)\
where **T** is a **3 x 3 matrix** representing the `translation operation` for `homogeneous points in 2D space`.\
and <img src="https://render.githubusercontent.com/render/math?math=[t_x, t_y]^T"> is the translation vector.

#### *Example 3.1: [2D Translation]*
- Consider a **`triangle`** with vertices located at <img src="https://render.githubusercontent.com/render/math?math=\textbf{a_1} = [1,0]^T">, <img src="https://render.githubusercontent.com/render/math?math=\textbf{b_1} = [0, 1]^T"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{c_1} = [-1, 0]^T">.
- This triangle is translated using a translation vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{t} = [2, 3]^T">.
- Determine the new locations of its vertices <img src="https://render.githubusercontent.com/render/math?math=\textbf{a_2}, \textbf{b_2}, \textbf{c_2}">.\
&nbsp;
- **Solution 3.1 using equation 3.1 and the translation vector:**

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fqjsm1tMXR4xhyJmJhoauMdeM-a0RlSAunreRudW3uM0ms9iPgT4-z07RCsv4B_ddkw0LSlZpo6Zi8gvCc5QZuutIRHst1kxYBLDWZJRFooDVEcvZPGvhT8BlW8aQ8KDLLBwTRBEXZ0S5m76FIvnqz=w468-h359-no?authuser=0)
- **Solution 3.1 using homogeneous coordinates and the 3x3 Translation Matrix:**

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c7r1Rv_-2409D04PK3MRwBEUtmnArx-v5JR1LTkF9FPTbrV6aAnFAZln5mhiMFfVttQGjOtZakxHeYJzsWBij6xMVl8pHjSa8FmbRSvxcmpEGcRlWdYCb0HrDODPWKxb7Yp4GPyrAM6UnuHyDkw6WI=w826-h458-no?authuser=0)

## 3.2 Rotation in 2D Space
- A point can be rotated in 2D space if:
   - `The center of rotation (or the pivot)`.
   - `The angle of rotation`.\
   are specified.
- A point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1]^T"> is ***rotated*** about the <u>origin</u> through an <u>angle</u> <img src="https://render.githubusercontent.com/render/math?math=\theta"> to reach another point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2} = [x_2, y_2]^T">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ct7loo2sRXXG_BnJFP1tysKlS43RFXz_g56NU6Hu7ERqHK3CMPYq76LRCict9uETTr4_JLhLCiLh2mvIjbR91jxKF4Pe_6ILXFcWMf9BT4lCTK1zelLGOjiUdQKMzxirtFzQTvZJmObmw5jaIUo6My=w985-h368-no?authuser=0)
\
&nbsp;
- If <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is at ***distance r*** from the **`origin`**, its coordinates can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[rcos(\alpha), rsin(\alpha)]^T">.
- Where <img src="https://render.githubusercontent.com/render/math?math=\alpha"> is the **`inclination angle`** of the line <img src="https://render.githubusercontent.com/render/math?math=\overline{\textbf{p_0}\textbf{p_1}}"> with respect to the **x-axis**.
> **Note 1:** the `positive direction of rotation in 2D space` is calculated:
>   - `Anti-clockwise` if the **y-axis** is **`pointing upwards`**.
>   - `Clockwise` if the **y-axis** is **`pointing downwards`**.
- After the rotation, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[rcos(\alpha %2B \theta), rsin(\alpha %2B \theta)]^T">.
- From `basic trigonometry`, we know that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3esURbdqFDskMd_cg-QKTzggwuF3otH04uPf45OuL_9xdmlHqHWuY6P7U4sAYC1kjtIpSJPuzAWpfmF4x_1Y2NE4U_5GxoJ-qcPLfLevVyTvNzhqDw-aZcESFYWGN8e3EAKo5lJhTZ3Vm0PHPkYfMW_=w919-h112-no?authuser=0)
- Applying equation 3.3 to the coordinates of the point after rotation, we get the following where:
    1. **R** is a **2 x 2** matrix representing the `rotation operation` for `inhomogeneous points in 2D space`.
    2. And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the angle of rotation.
- Note that the center of rotation or the pivot in this case is the `origin`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cgSGs0OUsIxN9Iub79QeDDxHhTWkPXI2wDxs6CAmwQvehLkZu7yxCnbaxEkzw6tn3qrxbnyqs1WzuvPkBZugBaaNWWQBl3_dlrVxMO0661mq5IG1QsX-MkqEd1xeSRRAspj7NnDRNd9jiluxp-bGgZ=w961-h453-no?authuser=0)
***
	Homogeneous Coordinates
- In order to work with homogeneous coordinates, Eq (3.4) is altered to rotate a 2D homogeneous point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1, 1]^T"> to another 2D homogeneous point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2} = [x_2, y_2, 1]^T">.
- Where **R** is a **3x3 matrix** representing the `rotation operation` for `homogeneous points in 2D space`.
- And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.

#### *Example 3.2: [2D rotation about the origin-homogeneous coordinates]*
- Consider a `line segment` spanning from <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [3, 4]^T"> to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2} = [10, 7]^T">.
- If this line is rotated through an angle of `45 degrees` about the `origin`, calculate the new positions of **its endpoints**.
> You may use homogeneous coordinates in your calculations.
> > Solving the same problem using inhomogeneous coordinates is left as an exercise.
 - **Solution 3.2:**
   - Let us assume the homogeneous points <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> are rotated to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_3}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_4}">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fUIyCA4d82N47ro-SA_eT_ll7euHLATT5V4Np9dDT8Gjv4WQ8bCaX94SG95pFGdwwPMo4qrVHnbLApnk122as9-Zs1OIzYju0zvFtw49thZccIdBWlnByJPbbC5mAuvnIgjeJT_7xPC3rFsHFlYqve=w614-h445-no?authuser=0)

### 3.2.1 General Rotation in 2D Space
> Most of the time, rotation operations are performed about a `general point` rather than the `origin`.
> - In this case, the rotation matrix **R** of **equation (3.4)** and **equation (3.5)** <u>cannot be used directly</u>.
- Instead, the [1] **`center of rotation`** ( [2]**`with the point to be rotated`**) must be translated to the `origin` before applying the rotation.
- Afterwards, translation must be `reversed`.\
&nbsp;
- Hence, if a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is rotated about another point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> to get <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}">, the following three steps should be performed:
   1. Translate <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> by a translation vector **t** that moves <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> to the origin.
     - <img src="https://render.githubusercontent.com/render/math?math=\textbf{t} = [-x_0, -y_0]^T">.
    2. Rotate about the origin as done before.
    3. Translate back using the vector **-t** or <img src="https://render.githubusercontent.com/render/math?math=[x_0, y_0]">.\
&nbsp;
- We can express the previous operations in mathematical form as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dVg1zTyhtbCzwuibSz01nEJV0yYL5eXGzKbQapQkyrSS9Kd31-0cINnU_cEwtyXdR_uLPyTCK8qykBw6ocbi2MlJDDOU1GSlPFBJFFW3owGKd5zEFmulAhmt2lm5ivOnL90kDAnGz1dsc_Ax9Aapiz=w652-h79-no?authuser=0)
- In **matrix form**, the translation-rotation-translation process can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dEKczsDSdMrjscRPTqPfZSh4y-VqDVUugLzFMNA91A-eu0xS2CSo8Agb4DT0_fSUmJtdEnaXJ9QnxHa0yTndiYy59pLwrxcfdvKmMpvVeqJmBzM_Z8rjQY5ZVk88GlQrTzttKIAOiJWIU6-KCd_m2q=w807-h129-no?authuser=0)\
Where **R** is the rotation matrix.\
<img src="https://render.githubusercontent.com/render/math?math=\theta"> is the rotation angle.\
<img src="https://render.githubusercontent.com/render/math?math=[-x_0,-y_0]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[x_0,y_0]^T"> are the translation vectors.
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> is the center of rotation, <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is the point before rotation, <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> is the point after rotation.

***
	Homogeneous Coordinates
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c86nZzAiPfPxsRd1ouiKh_6m10BpOfLQ5j4JNzswE5LPHdDSDXREv0fCagDXJW_cE8eTxlPry7YDcs6wqo_cdqQPLy2wMma1N5YQirF3jmRLRtH7TvOpRMOq1kuYkaB9buFfoZjczbVS3DakvHw1pK=w886-h310-no?authuser=0)
\
Where **R** is the rotation matrix.\
And **T** is the translation matrix.\
<img src="https://render.githubusercontent.com/render/math?math=\theta"> is the rotation angle.\
<img src="https://render.githubusercontent.com/render/math?math=[-x_0,-y_0]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[x_0,y_0]^T"> are the translation vectors.
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> is the center of rotation, <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is the point before rotation, <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> is the point after rotation. 


#### *Example 3.3: [2D general rotation-inhomogeneous coordinates]*
- If the center of rotation in Example 3.2 is changed to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [3, 4]^T">; one of of the endpoints of the `line segment` , get the new positions of the endpoints.
> You may use inhomogeneous coordinates in your calculations.
- **Solution 3.3:**
- Let us assume that point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is rotated to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_3}">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cIOw7YvH-rCvRu3Ix3gUpj9mECTgmLOFa8XPhK0g6rQ0wa-NVvD56aw0AAHS9De7FAYu5jLpXxyjPYmp1Vuj9prYBulfN1DCCxjUwVgo4-mW4puzw145PngVgD0tGh5UJ3gYzMDCOuynsDERhFwkGx=w580-h237-no?authuser=0)\
This result is expected as <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> rotates about itself.\
To get <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_3} = \textbf{p_1} = \textbf{p_0}">.
  - Now let us assume that point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> is rotated to <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_4}">, which can be obtained using **equation (3.7)**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3evSEcQZPXLRwlYL5WRtUkt3mSQSg1-BTtpNNP8njeD6qpq3qaCAo7NLlu0xxiwsUGV6mt4YqyOI27PHMbqCV9ldsAybPPCxINWKBJ3uep1CGSzGLjjgUGgKVBFHzgdDkW_jY7yIm2uLTlgGFXej-jD=w769-h282-no?authuser=0)
#### *Example 3.4: [2D general rotation]*
> Show that in order to rotate around <img src="https://render.githubusercontent.com/render/math?math=[t_x, t_y]^T"> through an angle <img src="https://render.githubusercontent.com/render/math?math=\theta">, a matrix **M** is required where:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fouHELdy09rs1Qv3cbkHvldhu0nn4vR32KgUgl-_dpSK94y1q5vMD97wubPR3EjjO6qmde5pAjpPMEpslGDie1CHLEDRMTLO7g-UsrqmTfLXENFw_dKXqmMOjoZWVcNU_9BjxWcIF-MWL3yOnBFxeH=w568-h118-no?authuser=0)
- **Solution:** Three transformations should be performed in the following sequence:
1. Translate using the vector <img src="https://render.githubusercontent.com/render/math?math=[-t_x, -t_y]^T">. This is represented by **M1** where 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fGCEU5dTb-Qd-UdjyFlDA7DIEQK8XCYwcCNXN_aa1ICU394Jn2wH1detYxQ9Fiiau7sWlqj3S28K5ZKLjVk8xNlYHxTaCXHfCTqS4fdzmDUBqyw6Hf1N-D2Lpkgyn-wl0G2bl2m4u9NVHMgSu9es_A=w393-h111-no?authuser=0)

2. Rotate through an angle <img src="https://render.githubusercontent.com/render/math?math=\theta">. This is represented by **M2** where 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3evNTTGoR4Yw-BMAgYUmt-KLpdT-rshh2bJm4MzyiRofRNd74mSceIARBaOB4mRP5GpkXUc1L35G77kADFXjJEAyD4QoC8_fYKxgcwK8a7iAQ80IXZfY2TT8tHgBzYDpczA3gJ8eJl0rqIIpE7VpgAe=w489-h114-no?authuser=0)

3. Translate back using the vector  <img src="https://render.githubusercontent.com/render/math?math=[t_x, y_y]^T">. This is represented by **M3** where

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dssZ_2ZgrRJ_qOujCxAly9gh3OmLAD8MFgI67H_5HV0h0uWK488NOF3w1PqS0Wbvw1IXOr3gSidn52cSbvWlmiZ4taSKtzzokoUVg_ceUVxLNlBjPjk74lzSOvemStDZAQPa7XAcBbAoNuExUr80_K=w411-h111-no?authuser=0)
- **Conclusion:** Then, the overall transformation matrix is expressed as, which is the required matrix:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fM-mD08ImRM_BIj0V3qBWHbkB1r0qLVH80e-FLshSwB9TvKnY5-AbBEOGjzNeXC40ScJJSgpd5-8MPQy_IOCj9-51e4DLehAC5ihsThevomKyt5-P65qFpW6-m5GqyLtU9rTvR6x2cOMXyAKeM6DvC=w662-h140-no?authuser=0)
***
	Commutativity 
- One important point to be mentioned here is that transformations are ***not*** commutative.
- This means that the `order of performing the transformation operations` is <u>important</u>.
> For example, a <u>translation operation</u> followed by <u>rotation</u> would lead a `result` that is `totally different` from that produced by a <u>rotation operation</u> followed by <u>translation</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eKgdXwvzvkj0py1Y0SLsYMFkRIvEa8gwNQV9_HeyjI3mzeYvPnrt5ynrttJLA7mSpG-UoQfAwr_fZ3Iq9HeKsv68Lr40pgPmp--jKsBJjwhzJSD2204AWlGPEpceHCSNegKB9tYvUUpsrrMu0qV90N=w833-h351-no?authuser=0)
#### *Example 3.5: [Order of transformations]*
- Derive the overall transformation if an object is:
   - Translated by a vector <img src="https://render.githubusercontent.com/render/math?math=[t_x, t_y]^T">.
   - Rotated about the origin through an angle <img src="https://render.githubusercontent.com/render/math?math=\theta">.
- Re-estimate the matrix if the order of performing operation is reversed.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eVO9JncsfXlpN_NgXdd-SGOGrk7-kfkj5OoZogrHsK2s2IA_j5E7opNAI0hMPyptSfU3j3ycOHDemhx-Xt3uBs801bFU82cXENq4zy4M7O13t8cnBdI-JCYmHmAJ9JmuSThMOR7fcchq5FP1xzIaun=w743-h462-no?authuser=0)
> It is clear that different orders of multiplication result in different outcomes.
#### *Example 3.6: [2D general rotation]*
- A circle with radius `4` is centered at <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [3, 5]^T">.
- If the circle is rotated an `angle 10`.
- About a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0} = [1, 1]^T">.
- **`Calculate its intersections with the y-axis`**.\
&nbsp;
- **Solution 3.6:** Let us determine the location of the center point after rotation, <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> through three steps:
1. Translate the circle using the translation vector <img src="https://render.githubusercontent.com/render/math?math=-\textbf{p_0} = [-1, -1]^T"> in order to move the fixed point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> to the origin.
2. Rotate through an angle of `10 degrees`.
3. Translate back using the translation vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0} = [1, 1]^T"> to reverse the translation of Step 1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3erjDs1w43NiFarfPdSkZ6kE47DjXGIRHPG2Xgmd1tT5qpMWJuU_eN2XvBFI-qav_zfyQGC5E4uiVuMrOAZvidAW11njMiwk4M98Rh-Q6bo1T5lTp6cAjHcp3bVRmGPsHDt3-5N-ylwVuGnmC1ytvE-=w856-h133-no?authuser=0)
- The intersections with the y-axis can be calculated using the `circle equation` as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cITUCqUbRyGoeRfT4B1A11yRPqMIoI6T20D8rn5Nh7sGD0Jp3gt5HqWwKFK8GkkItBlJ6Um_3CL8zFV0vEW8ULKI7fhW2FFAoTDyNGyuQGYbHQ7abGyTBqfrCZYuVfkWQS58Il_oKjWjdFhujP0ZAC=w563-h132-no?authuser=0)
> Here the intersection points between the circle and the y-axis are **[0, 8.5765]** and **[0, 1.9965]**.

## 3.3 Scaling in 2D Space
- In order to **`scale`** (i.e., **`enlarge`** or **`shrink`**) an object in 2D space by a ***factor s*** along both directions, the position of its vertices <img src="https://render.githubusercontent.com/render/math?math=[x_i, y_i]^T"> are ***multiplied*** by this factor to get <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [sx_i, sy_i]^T">.
- Hence, to scale a point <img src="https://render.githubusercontent.com/render/math?math=[x_1, y_1]^T"> using scaling factors <img src="https://render.githubusercontent.com/render/math?math=s_x"> and <img src="https://render.githubusercontent.com/render/math?math=s_y"> to get <img src="https://render.githubusercontent.com/render/math?math=\text[x_2, y_2]^T">, we may use:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c3qPm_vutQ1wDZZMzf-XMiSkHrQ4QUBweuuVN3_JPdwp9JJ0d10IKmy5QqxXEzjbpVUMkPaDajaxI_FKoi7p0l0XDpbcuTwm6i1PwNIlnt2KoBWWJoHz24a_oFUGTK5t2MTmBIn1W02_GUJFtFVNoF=w1006-h104-no?authuser=0)
- In a matrix form, for a vertex <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1]^T">, this can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dL6qrrDx0gVb-1CoZ-dj_wX3QMFiOd250j8qsyRerwRN_GujyEKQb7NGmKx-5KEltRUbB3nPmDZIOGO7hF_QKvDqaa1V-Jg1jXlyVp5QF21VNwmJkEsfK11X5aq31KImu3wuILkjoEeeFbOuFRFKjB=w1006-h166-no?authuser=0)\
Where **S** is a **2 x 2 matrix** representing the `scaling operation` for `inhomogeneous points in 2D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=s_x"> and <img src="https://render.githubusercontent.com/render/math?math=s_y"> are the `scaling factors` along the x- and y-directions respectively.


> Note that if <img src="https://render.githubusercontent.com/render/math?math=s_x = s_y = s">, the object will be scaled by the `same ratio` in both directions.
> - This is referred to as ***2D uniform scaling***.
>> If <img src="https://render.githubusercontent.com/render/math?math=s_x \neq s_y">, a `different scaling ratio` will be applied along each direction.
>- This results in ***2D non-uniform scaling***.
***
	Homogeneous Coordinates
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cVdraEe5bdyUEnMuPgv3CCn2jTLfBQQNWgvZAgvCazaRmGn0AmVRwLEWe7iBH8F0gYQJUQko-p58yp5yQ0RY2g0Ytyn6QSLrPWbEQK2OY9esKbEZdFACu0ZyC329FwbhtBSK4uD90FeE4jfgs2aJQ5=w861-h219-no?authuser=0)\
Where **S** is a **3 x 3 matrix** representing the `scaling operation` for `homogeneous points in 2D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=s_x"> and <img src="https://render.githubusercontent.com/render/math?math=s_y"> are the `scaling factors` along the x- and y-directions respectively.


### 3.3.1 General scaling in 2D Space
> Any scaling operation must keep `one fixed point` at its original position while `altering the rest of the points` under consideration.
> - This fixed point does not have to be:
>    - One of the vertices considered.
>     - Inside the boundaries of the object.
- In **equation (3.9)** through **equation (3.11)**, the fixed point assumed is the **`origin`**.
- Of course, in the general case, the fixed point can be `any arbitrary point in 2D space`.\
&nbsp;
- In this case, we should translate the object under scaling so that the fixed point **`coincides with the origin`** before applying **equations (3.9, 3.10)** or **equation 3.11**.
- Afterwards, translation is performed again to reverse the effects of the first translation.
> The sequence of operation is similar to what was implemented in **`Sect 3.2.1`**.
- Hence, given a vertex <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1} = [x_1, y_1]^T"> and a fixed point <img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0} = [x_0, y_0]^T">, we can express the sequence of operations as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cfWOGahFku_zHcr4Q1hEI6c_i6hSr6VzNVxye9X9pqdmNWECkwjnwDxnKUixqyfvwNxXgg5k9rCnBrbatF58T645U1Kc2bSKpT9-Q9SxFtflDW8Q-UNWYRtL2yXp_e3UtbzObxiEajxdmpS18Ehgbx=w1006-h146-no?authuser=0)\
Where **S** is the `scaling matrix`.\
<img src="https://render.githubusercontent.com/render/math?math=s_x"> and <img src="https://render.githubusercontent.com/render/math?math=s_y"> are the `scaling factors`.\
<img src="https://render.githubusercontent.com/render/math?math=[-x_0, -y_0]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[x_0, y_0]^T"> are the `translation vectors`.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> is the fixed point.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is the point before scaling.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> is the point after scaling.


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ftYq007Txhb2pxKppeBb8Kux_kuNuQVBESnjlj_D-HzJLEutbFVJsXrPOFDTr283M0b92rbG_zmGh4txdaUl98kamgv9srcvuBqDs5xDWIS5yxjSCdTBHyLgPDAtWUrYoFB44LZNiYKDoEhwu8cHMr=w797-h482-no?authuser=0)
***
	Homogeneous Coordinates
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cwCMVXUmbis2IOl52MqREd4SwxjrtGImWm0bdjqUbx8q9sxr2Eo_6726OmPYoVPSpm9EP7jgY3zYKdSJAVeUnhvW4EFrVZDkwuta5lgnVpqzcV0zUKgXnA4qj4s5EXn-0CSD1YOQvWXMyKwPQIyVIQ=w703-h236-no?authuser=0)\
Where **S** is the `scaling matrix`.\
<img src="https://render.githubusercontent.com/render/math?math=s_x"> and <img src="https://render.githubusercontent.com/render/math?math=s_y"> are the `scaling factors`.\
<img src="https://render.githubusercontent.com/render/math?math=[-x_0, -y_0]^T"> and <img src="https://render.githubusercontent.com/render/math?math=[x_0, y_0]^T"> are the `translation vectors`.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_0}"> is the fixed point.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_1}"> is the point before scaling.\
<img src="https://render.githubusercontent.com/render/math?math=\textbf{p_2}"> is the point after scaling.


#### *Example 3.7: [2D General transformation]*
> Derive a single matrix that transforms a triangle bounded by:
>    1. <img src="https://render.githubusercontent.com/render/math?math=[1, 0]^T">.
>    2. <img src="https://render.githubusercontent.com/render/math?math=[2, 0]^T">.
>    3. <img src="https://render.githubusercontent.com/render/math?math=[2, 2]^T">.
>    > To another triangle bounded by:
>    1. <img src="https://render.githubusercontent.com/render/math?math=[1, 0]^T">.
>    2. <img src="https://render.githubusercontent.com/render/math?math=[3, 0]^T">.
>   3.  <img src="https://render.githubusercontent.com/render/math?math=[3, 2]^T">.
- **Solution 3.7:** Sketch if for better visualization.
   - The value for [1, 0] didn't change even though the width increased by 2.
   - This means that the point was translated [-1, 0] so that it would be [0,0] and any scaling factor in the x component would still result in [0].
- This is a `three-step transformation operation` that is performed as follow:
1. Translate the triangle using the vector <img src="https://render.githubusercontent.com/render/math?math=[-1, 0]^T">.
     - Thus, the translation matrix is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dCa7xpTwBeSWcSbAHGjKiXzxNZpOgDndp-JL1cgig_vfLL2Z85aV3ZXqiXcFpBBHzIUDF7xrfSYc5ThKRmdSqf--b-GFWUUgAxgKZLTKWXR8HPnP9yhp3hg_g09M4SAb85XxHY-pKTmVxijkRw5hSs=w653-h169-no?authuser=0)

2. Scale the triangle using a factor of **2** in the *x*-direction
   - Thus, the scaling matrix is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d-NBYwc043AmNnyO2rw3nb8w2hZ2LXwKJOYoN9PRCJz0qWGSagA4Op1gIPu8A0YJ6o7Hm8maIXZT_jtjoomC_YzvNB1R6z6v9WyjT1rgT8ZEhOy6ZZhQABSA3jB8obs1gGlWPtuxADJU2Yzu8nV3df=w1006-h138-no?authuser=0)

3. Translate the vector back using the vector <img src="https://render.githubusercontent.com/render/math?math=[1, 0]^T">.
   - Thus, the translation matrix is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d9hXOTGU3oQa8anoFbeug2skwLCok72C2W9kPbc_TGNlCEDhZPFfU7vJKdovqjHkFUcyWarJkdRVLhjk3j733-RKxMSIXq4uRYVLZogEt5FsJtTKbZ4EOXV6opLdaJ_W5dLj0pzKLV4TwaTKFyYNaR=w970-h140-no?authuser=0)
- Consequently, the overall transformation is estimated as:
   - **M = M3M2M1**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3db5GZInVVOqjjUenmRY3wgoxgCc-ZSnniBCSoW-h5Drd7zkjDGe723Cs7SZmzEZolnqJWitPrT2J69VMP9ErHHaQUyxpfugfsKpu2cPdinBel2vIdIqV5fAiaz406eAt7jLStiQN1CphOC63RUtWKN=w828-h219-no?authuser=0)
#### *Example 3.8: [2D general scaling-inhomogeneous coordinates]*
- Consider the `triangle`: <img src="https://render.githubusercontent.com/render/math?math=\textbf{a}\textbf{b}\textbf{c}"> where:
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{a_1} = [0, 0]^T">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{b_1} = [1, 1]^T">.
   - <img src="https://render.githubusercontent.com/render/math?math=\textbf{c_1} = [5, 2]^T">.
- If the triangle is **magnified** in **both directions** to `twice its size` while keeping point <img src="https://render.githubusercontent.com/render/math?math=\textbf{c_1}"> <u>fixed</u>.
> Estimate the new positions <img src="https://render.githubusercontent.com/render/math?math=\textbf{a_2}"> and <img src="https://render.githubusercontent.com/render/math?math=\textbf{b_2}">.
- **Solution 3.8:** There are three steps to achieve the transformation:
1. Translate using the vector <img src="https://render.githubusercontent.com/render/math?math=-\textbf{c_1}"> so that point <img src="https://render.githubusercontent.com/render/math?math=\textbf{c_1}"> coincides with the **`origin`**.
2. Scale the triangle using scaling factors **2** and **2** in both *x*- and *y*-directions.
3. Translate back using the vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{c_1}"> to reverse the effect of translation in step 1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cpIAx2D0ZmGXY894VsuKYpMY4ehcN0jCcGGDzubF3W5S4SbrPMLlNs88VgLirNAFRQymPN_9T1GIi4Om9MwDgQSxj9nEEgnjHYrIPhSIv6KbUHtnL3_awTgYO0wx8ierbpx9LjC2ik6-16AunqL6bY=w708-h208-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fd_PWwFPBhVoeJ83UzmYSx4TwtwBxZ_nelkZD4pI2Ws5DPe21-9pHIdOmxf5nVqPv7HmkDr72s6HNKHVxOt7cz1MtRA9xdasWG7o3EWI_8MB5r9qtM6bb1fw78rMhOYJTw3hBGBV2r94h6tWqIuyFC=w1006-h174-no?authuser=0)
