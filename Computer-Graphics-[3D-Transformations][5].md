# Computer Graphics - 3D Transformations
### Abstract
- Similar to transformations in 2D space, transformation operations can be applied to objects in 3D space.
  - These operations change the **status** of objects. 
  - `Points of interest` like `vertices` are those that ***undergo*** the ***transformation operations***.\
  &nbsp;
  - For example, in order to <u>rotate</u> a **`tetrahedron`** that is composed of **`four triangular faces`**, only its **`four vertices`** need to be <u>rotated</u>.

## 5.1 Translation in 3D Space
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dXOVUwBxFLxCMGAJHgiUWLp0T2ORea-7GED3yiVycRNJ9gEadMduIH2RyrScniDz8lZ1WibkvtvK6_a8cTGIO-btMyd1SMe0wCBaQwVFylH8dGNCaYN_hwlLka2vKtsfmpSzG8P-kWILexO6izKTUK=w783-h219-no?authuser=0)
- The translation operation in 3D space is performed when a 3D point is ***moved*** or ***translated*** from a position <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1} = [x_1, y_1, z_1]^T"> to another position <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2} = [x_2, y_2, z_2]^T">.
- In this case, the **`magnitude`** and **`direction`** of translation (or movement) are characterized by 
   - The ***3D vector***: <img src="https://render.githubusercontent.com/render/math?math=\textbf{t} = [t_x, t_y, y_z]^T = [x_2 - x_1, y_2 - y_1, z_2 - z_1]^T">.
   - This vector is referred to as the ***translation vector***.
   - In other words, the 3D translation operation can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dupzWX3IPDG6J5EhCz658dbx8sC59xnO56nI1oQhC4IqdGSP6uPAgqMRjSqs4sq1KmDoJLgkJovT1UWxlbN2lf5om-l9oX4VslDpEcy8bj_bhQiAqXa0YNCpagrY3c0bmNEOBnBoMxGPyC5ejcIpf_=w719-h132-no?authuser=0)
***
	Homogeneous coordinates
> As done previously in 2D space, translation in 3D space can be expressed in **homogeneous coordinates**.
- In order to translate a homogeneous 3D point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1} = [x_1, y_2, z_2, 1]^T"> to another homogeneous 3D point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2} = [x_2, y_2, z_2, 1]^T">, we use:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fnpDsFW5ixAjL7Vv7vIsDe5PIzuDx6JtfE2rphO6klpX9gs3AAxZ1Pfz-QlYHp5XW0fS4mo2W7Yh1IO57xfsnh8NOJqoEjORjycbPW3bSJ2a92KZYvxE_Gcoc5kJ9x8pp1ndvNlyIs7jh2myS6ADRS=w759-h180-no?authuser=0)\
Where **T** is a **4 x 4 matrix** representing the `translation operation` for `homogeneous points in 3D space`.\
and <img src="https://render.githubusercontent.com/render/math?math=[t_x, t_y, t_z]^T"> is the ***translation vector***.

#### *Example 5.1: [3D translation]*
- Translate a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1} = [-2, 6, 3]^T"> using a translation vector <img src="https://render.githubusercontent.com/render/math?math=\textbf{t} = [4, -3, 8]^T">.\
&nbsp;
- **Solution 5.1:** In `inhomogeneous coordinates`, point <img src="https://render.githubusercontent.com/render/math?math=P_2"> (i.e., after translation) is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dRAWv89h_umgrkAHHuUKu0971iJEr9ZX2UUw8VX8UcQeY7at_EeBmSyuqZ5jFzBXpIaEqsadIcgAYK0TYSSd4v__CxxYjb8T5O_nUbUExoJSeymsiFQWo64kv3D_uAKCKxbR1-2Easkzc6AtQx_z_M=w704-h138-no?authuser=0)
- **Solution 5.2:** In `homogeneous coordinates`, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> (i.e., after translation) is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fP5BRtYSGkyd6FzPCYHLQNOy66lfw9qjz1unqKMKm-YkxSiLg5m0TBiniKwcgYQEUgN4s1b52yzBeDrdWci6BYeN9UF00rAFDCKIMnq9t6OReAPiy9WeZ7H9pin7LHFPHXTH96bQmdYn5VJYCH0Wnx=w692-h156-no?authuser=0)

## 5.2 Rotation in 3D Space
- A point can be rotated in 3D space if:
   - `The axis of rotation`.
   - As well as the `angle of rotation`.\
   are specified.
> Rotation in 3D space can be performed about any of the **principal axes** or even about **any arbitrary axis**.

> Rotation about the **three principal axes**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fry9gciOfycbEvwHSnBuDOhsddgV8MDOo2E8gcL391swTY19UgwI7kVpD9JhGF3kLyP450_Ug4zhPBWSKjxsULYuvz7Hyr7A1bn6FKVbkjOJOGhMvrJPJyfWTezHbXCNaM74sFljs2Bw-nhQ_BcxdN=w596-h525-no?authuser=0)

### 5.2.1 Rotation About the x-axis
> As depicted in **Figure 5.2(a)**, a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1} = [x_1, y_1, z_1]^T"> is ***rotated*** around the `x-axis` through an angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> to another point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2} = [x_2, y_2, z_2]^T">.
- If <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> is at a distance ***r*** from the **`origin`**, its coordinates can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[x_1, rcos(\alpha), rsin(\alpha)]^T">.
- Where <img src="https://render.githubusercontent.com/render/math?math=\alpha"> is the **`inclination angle`** of the **projection** of the line <img src="https://render.githubusercontent.com/render/math?math=\bar{\textbf{P_0P_1}}"> into the **yz- plane** with `respect to the y-axis`.
- After the rotation, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2}"> can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[x_1, rcos(\alpha %2B \theta), rsin(\alpha %2B \theta)]^T">.

> Note that the **positive direction of rotation** about the x-axis in 3D space is the direction of rotation from the *y*-axis to *z*-axis.
- From basic trigonometry, we know that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cK0mW8YdxLzMliV3xmVF1jMnw-gZneNyaJFg6UNP8IgvP3RlDoZ3bulvFUF-BWZw4Mc5S9vyVVXF6m1CcTetcuF5fJvAIGP1m7YkHVGPbKcAX8brLOUQOzA-QtQt1DC06uZ8p2YscuxYC1xV8cf1kO=w848-h62-no?authuser=0)\
and 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f17rudxjD7aTYjaiNpKwypenVCyv6m-bG2zOsxaZYDYwR9Nh_WsxFp-BsJQHgnzdRz--fRUGf9MUXjBYQZjQxb1x6YgsP3y4E-KJDkbPbOu_59e9yJZmViKqNoIPuF-HwKYtSq-vQ7w5v2CNSY0_vb=w822-h60-no?authuser=0)
- Applying **Equations 5.3** and **5.4** to the coordinates of the point after rotation, we get:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cIcKgqmmU7q7PKo7T6Qf_HVp89GnWRLHGoGz-41MLa_Y4EX5YjXphNJGhsMg3a1yb-gORqBnxG8Oc5KZSVNzPc5xP2RZY2tA9SvJnDnMFdBMkTefC5ThXUIieOiOqL-a37KUdbtdj9La_0ExV8siUk=w883-h476-no?authuser=0)
- Hence,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ct3sb_xwBB4WOdBKuAr7QhGx9OVJ1nLnMN3miKBYBiuCfdhxs1UAJfWHK3qr_nIJl9cDS_eZ4s2sDnzuoIfAj8TcZJJuod5SC9fRkU-rLjCpBVE1ZAilcX5ekXpWYK0VgSx74xc6k0eWJNWBcgKjxM=w870-h162-no?authuser=0)\
Where **R_x** is a **3 x 3 matrix** representing the `rotation operation` about the x-axis for `inhomogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.
***
	Homogeneous Coordinates
- The same operation can be expressed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e_a4VsRIRxfe-wm0rDieXZkl_VIPjTQFqXjXKyugb7sj86YEBMtKHduu5PXutaBsCXP8k7O6oyu_rmsBduM7tIGrBn8cN-qEmN_NthVPduZASI04J7esQAxtE7csuGaMzwWxwhW3T7dZBvDr7WaW9U=w836-h179-no?authuser=0)\
Where **R_x** is a **4 x 4 matrix** representing the `rotation operation` about the x-axis for `homogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.

### 5.2.2 Rotation About the y-Axis
> Also, as depicted in **Figure 5.2b**, a point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}= [x_1, y_1, z_1]^T"> is ***rotated*** about the `y-axis` through an angle <img src="https://render.githubusercontent.com/render/math?math=\theta"> to another point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2} = [x_2, y_2, z_2]^T">.
- If <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_1}"> is at a distance ***r*** from the **`origin`**, its coordinates can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[rsin(\alpha), y_1, rcos(\alpha)]^T">.
- Where <img src="https://render.githubusercontent.com/render/math?math=\alpha"> is the **`inclination angle`** of the **projection** of the line <img src="https://render.githubusercontent.com/render/math?math=\bar{\textbf{P_0P_1}}"> onto the **zx- plane** with `respect to the z-axis`.
- After the rotation, point <img src="https://render.githubusercontent.com/render/math?math=\textbf{P_2}"> can be expressed as <img src="https://render.githubusercontent.com/render/math?math=[rsin(\alpha %2B \theta), y, rcos(\alpha %2B \theta)]^T">.

> Note that the **positive direction of rotation** about the y-axis in 3D space is the direction of rotation from the *z*-axis to the *x*-axis.
- Applying **Equations 5.3** and **5.4** to the coordinates of the point after rotation, we get:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ewyNqBq-cBp-zpLHrdVY95g2-Dfn6qLmKAWz70FZ4VaAvNxw2SYdbb2kLst6xOcpgkOpKeauQsqcQF6u9SsGuM0EZ5TQCbtWgR8SJDzRIcPy-lecfFyZrKwZpd_dbYbCh61TvmUNUwGWFffK6uVUEB=w874-h473-no?authuser=0)
- Hence, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eAfeAa-2Pvzi-eX6BcP1RIPUt1Tn9FstXFwrAJLVAeX2G80GLpTjyuz4xu-WZjExuTClC2EcqVAczej-fbDheUeA0dAhFIseVCqJiTVvtqNU6g6vhYsLx-pOhvJh-Dqdz1F-iy3WgyuiIslBZwYDW1=w808-h165-no?authuser=0)\
Where **R_y** is a **3 x 3 matrix** representing the `rotation operation` about the y-axis for `inhomogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.
***
	Homoegeneous Coordinates
- The same operation can be expressed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cL6AbZTocvP-rclD1b9haXyAkrI__Zm7LcWpJgwfTZ0EmUzf_FEDrruIFUZEgT2N8TKtlLb2PHrvHMl1NL68dL5KSTla1hxeWW5mIghJTMZGP9DZSgUXqVByZK-VoT6vFZrGVX4COd4Vs-W8gVLGo6=w848-h187-no?authuser=0)\
Where **R_y** is a **4 x 4 matrix** representing the `rotation operation` about the y-axis for `homogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the angle of rotation.

### 5.2.3 Rotation About the *z*-Axis
- Applying the same procedure as done before, the rotation about the *z*-axis can be expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d5N9b1jxMTOSM27gnC2W3drM8xQm0w-Nl0ImEPuA4iS9pfDJNrWZpKoIL6kTuUAxmcc00YwExZLIaYTqa0ZEyrlQzNxpa6aQL0UG_M2WTdAf7rWSViAnlOQ9hR-v9yheo_zW4W34q45NIKmqF7QEFr=w864-h366-no?authuser=0)\
Where **R_z** is a **3 x 3 matrix** representing the `rotation operation`  about the *z*-axis for `inhomogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.
***
	Homogeneous Coordinates
- Again, the same operation can be expressed in homogeneous coordinates as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cvV-h7i03ggm5LDAtlKcrEZtH4lroCYTkphsVljjWrzefVWJdVPAVZLyxwTUaSkoks1bXdjvCT0svAJykQurek2fa8mkmzqIxBpTsn1mQ2mopK8DtQyvc_WSMqg9FlKu5l_Z93taJbfSsRtwvFc3Ro=w810-h192-no?authuser=0)\
Where **R_z** is a **4 x 4 matrix** representing the `rotation operation` about the *z*-axis for `homogeneous points in 3D space`.\
And <img src="https://render.githubusercontent.com/render/math?math=\theta"> is the `angle of rotation`.

### 5.4.2 Properties of the Rotation Matrix
- The rotation matrix is a **special orthogonal matrix** that has the following properties:

1. The inverse of the rotation matrix is its transpose. Thus, we can write:


