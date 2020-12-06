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