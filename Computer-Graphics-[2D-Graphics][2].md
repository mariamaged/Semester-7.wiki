# Computer Graphics - 2D Graphics
	Abstract
- **Objects** can be `drawn`, `edited`, and `transformed` in 2D and 3D spaces.
- One can create objects ranging from:
    - 2D primitives.
    - Complex 3D environments.\
&nbsp;
- **Planar objects**, sometimes called ***2D shapes*** are created on a <u>single plane (usually the *xy*-plane).
- **3D objects** utilize all <u>three dimensions of space</u>.\
&nbsp;
> It is important to know how to create/draw such primitives as `groups of pixels` utilizing their `equations`.
> > The process is referred to as ***scan conversion***.
> - Working with graphics as `mathematical equations` is referred to as ***vector graphics***.
> - Working with graphics as a `series of pixels` is called ***raster graphics***.

***
	Different Cartesian Coordinate System
- There are `left-handed` and `right-handed` coordinate systems.
- In the **right-handed coordinate system**, 
   - The <u>origin</u> is at the <u>lower left corner</u> of the screen.
   - The <u>y-axis</u> is <u>pointing upwards</u>.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ezPfcyrfy3nDn8IdApjkvuDxBdlOVhJSjM4PsU8dYlZ1kQ8_nioXftz9zOVEVxWYjIW6M-4sP0fnJvPArv-Nkt-45_jsLCG6YdAjmhHgY83hEDUJUgATr65z8zSD32OxgjKxn5eUykJ2qFU8nrvyiQ=w880-h383-no?authuser=0)
- In the **left-handed coordinate system,**
   - The <u>origin</u> is at the <u>upper left corner</u> of the screen.
   - The <u>y-axis</u> is <u>pointing downwards</u>.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dT3E4XdGDfF1prbPN3kisiGyY9wssJp6OrPq0uQc00aKNxwwEGGiWRrInroBb3Q96NSmnPPJ3B2YUsaQbhFbJTu-p4poIkFy2p1goO_KfIDPfxr3Yhv-_YXxyQJBr-d7FPAx0-pp_PRX1b2MjqWLhR=w831-h309-no?authuser=0)

> In this chapter, we will show a line drawn in both system only once.
> - Afterwards, we will stick to the **`right-handed coordinate system`** to avoid confusion.

> - The `usual convention` working `with raster images` is to use the **`left-handed coordinate system`** where the origin is at the upper left corner and the y-axis is pointing downwards.
> - However, switching between the left- and right- hand coordinate system is easy and can be done using an equation.

## 2.1 Lines
> Drawing a line on a computer screen given its **two endpoints** is done by `intensifying (or turning on) pixels` along the `path of this line`.
- The pixels to be intensified could be ***exactly on*** or ***close to*** to the **`linear path`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fmCFgD2h2iH08e7q2370jPodwEoKTRaLRSKN9aE5XO5gyYbN2dIpi42Wyh5hIHtaTMUAlr_t-qiWw32ZnX_st-nzsdV0KgPlicZAg_6N410MkcRHY69yrn1D3Alnvj7mFbrNvJgMk7TWF-Sy1H8Uf3=w616-h509-no?authuser=0)
- Such a line can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d4zf57wkk5LMNLkYQY3Er5NJY5RGoqPDypjgGjiwmMYetVkw1VOTAP0bPptkRwMmRa29jd_PNNefl1QHyZeygmn5h9WMIqYgXMcZq2VIBzO1ANBpGglq2vK8dyp2KFY_4euamWzAvh9ojOXjxoI-Rf=w289-h97-no?authuser=0)
- This can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e4TSJHApzaBmI3kmShwq09IvOuOm6-Osl1FYFLU9CUYoJ4R7pdApvViv4s6nJsdeOBb5p_nyF0I89WpS1KY5OZI_fNRdkj0JG_T5mzMnFGOWaIoyH3zVSCuTa_lwRu3AYAINpOQVbWeTq3iF1xs1lI=w214-h43-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=m = \frac{\Delta{y}}{\Delta{x}} = \frac{y_1-y_0}{x_1 - x_0}"> is the **slope of the line**.\
&nbsp;
- **<u>Note 1:</u>** in the left-handed coordinate system, the slope of the line (i.e., *m*) in this case is < 1.
- **<u>Note 2:</u>** the cases where the line is `horizontal`, `vertical` or having a slope of +-1 are handled as **`special cases`**.

### 2.1.1 Digital Differential Analyzer Algorithm
> A simple and direct way to draw the line is performed by ***looping*** or ***iterating through*** the previous equation.
> - `Incrementing` the value of x from x0 to x1 (i.e., moving from one column to the next) and `obtaining the corresponding y` to plot the pixel <img src="https://render.githubusercontent.com/render/math?math=[x, y]^T">.
- There are some remarks to be mentioned here:
1. The x-value is an **`integer value`** as it is a **`column number`**.
    - However, the resulting y-value could be a **`floating point number`**.
    - In this case, the y-value must be rounded to the nearest integer in order to have the value.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSDnCO9bdNWqrq90V1ytMiAK3HKvhhGKVRyl3McfbZ4BEy97gTgOQgA4S4BOfkoH9PmFdM1Li-BPx-9ZwGg_-tvlTwMUcSPcKmSFw_okFxxayeUnB9wFGW9KiGvA7SEBD1uTGqNQrf0w9-f3faIg1x=w131-h45-no?authuser=0)\
 where this operation is a floor operation.
2. At each iteration, the **`slope`** *m* is ***re-calculated*** although the slope is a **`constant`** number that does not change for the entire line. 
   - This could be <u>time-consuming</u>.
   - Thus, the value *m* should be pre-calculated before looping.
   - Using the previous equation, we can write:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fOf6A5PlNSxEcD-xrmvgTjNNVb3eXbrunLBCX4btYVKBAazXTX2pC9GS-Hv16c0iVDI0OpB0CRBDNm8Aa_ZGywcMAyHDRCAGfDvK50B6hRzQISPlkNjb-IHs8WIeK_ANiqqYWAedxIpw9mi_ADBgOz=w575-h93-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=B = y_0 - mx_0"> is the **`y-intercept`**, which is a constant value for the line.
 - Since the x increment is **1**, the subsequent value of y is obtained as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cY6VbTnx2TyoKIiz3Lkk5ZTb3dUl4TKhY8vl-pI8Ni9QYS7LHH4Y_Qee5Hj8ls-lyR9s5vWXjP3EuL4o0IWX4U8RICxqulwNvtnvqz1GZx9HW8bAVzFF4gXfVXIWi2WDhZyybTCOXgHaNTFzl1nt22=w862-h84-no?authuser=0)
- This means that subsequent *y*-values can be calculated by `adding the value of the slope m` to the `previous y-value at each iteration`.

> Thus, for **|m| <= 1**, the algorithm can be written as follows.
> - This algorithm is referred to as the ***digital differential analyzer (DDA) algorithm***.
> - Note that for **|m| <= 1**, a fraction is added to the previous y-value each time.
> - This means that, after rounding, *y* may maintain the same value as in the previous iteration ***or*** be incremented by 1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-owB2NfWDsAnz2xqQGI-mH4ljE8YqgfXZrE3-9fOgrnZtj4c3s6-4wgmZKsMvOj0yxBbCQ7E05kXD4d-ZO6sGGPPoW3QDhnnk2WYYMgTmrXg81WDsruwQjvX_C1713X1LPbLxULHEWPDvrx6_BqOm=w622-h414-no?authuser=0)

***
#### *Example 2.1* [DDA line drawing algorithm]
> Using the DDA line drawing algorithm, determine the pixels along a line segment that goes from [3, 4] to [8,6].

#### *Solution 2.1* According to algorithm 2.1, the first step is to calculate the slope where
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fA7KaqzFxm_jyAtdH6uy1AqBJ-tFFDLkVXWwzTxECHp_pMcYVvpd1u38CbWWFUJ7kvvjS83aguVCzBniYFLCV01Z9C28VF3d7wflAlfCFm3oPL7e48vjlQ2fPT7gSn6jFOQbf30FM89Og4h_3WVupL=w531-h110-no?authuser=0)
- The second step is to loop along the x-direction from 3 to 8 using a step size of 1 and get the corresponding y-value by adding the value *m* to the previous *y* as listed in the following table.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cxNoEsN7_5Cl-9JOd7ptC7h6j6JQgzvCy6XyeNyAA0iifiBA0rk4Qkh4MP629H7h9oP_IjbYTR9dmCVeQlk8sVR4nCR2g4gVHY9kv9Mq29-ag7oAoLd0_5udZeWsH9hLF64rUmwg4LZxOc01E3CU_Z=w734-h301-no?authuser=0)
- Algorithm 2.1 assumes that **|m| <=1**.
- On the other hand, if **|m| > 1**, it can be written that:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eePGYBTJn0hScFzgHdtSzx-zSPR_zX-xrlahVuXhhyi2FKfAvrwKJPtUi6FElK7-Q3TnkBoT96U05ZuNva0hpABZhe-nkT_6Z4DKpgR85m72IoblFMMTrMPbYPXm6FcUV-TGYfDd0jSShB2nv3mvcT=w271-h107-no?authuser=0)

- Consequently, x_{i + 1} is calculated as by incrementing the value of *y* by *1*; so, we can write\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ecNulPND9_07XnKoFI0mR3YhixyXNgy_akABo-qRD347bTLkEzumEIqMTLh4c23CitjNKkEA8ypOKMSAH8TxEekfi7KjrN-UsVi5XHxlRTlfgxZ_pdjcz2PXBlFTS8uJ4IkZ7XvGml4c54jYJ9slSs=w942-h144-no?authuser=0)
- Thus, the **`roles`** of x and y are ***reversed*** by assigning an increment of 1 to *y* and increment of 1/m to x; consequently, the DDA algorithm can be modified as follows:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f8pzmaxmF5eurchCXR8tt0wPxlBYjI5_6yNRu6fHYSA-SFqORpzt2DIjfKDOjrTW3-HF3N_LAEUrO4Tud5Q2cZgjfTphTGGprfg75f0mr1MHoRDvTV5ul078lWqktFWqOCW4Ko-lOzdn-kuTi2LtQM=w536-h449-no?authuser=0)