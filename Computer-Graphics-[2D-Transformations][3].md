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

