# Computer Graphics - 3D Modeling
### Abstract
- Solids are **3D models** that are used to represent `objects` in **3D space**.
- Examples of simple solid primitives are:
   - Cubes.
   - Cylinders.
   - Cones.
   - Spheres.
> There are many techniques developed in the literature to construct solids in 3D space.
>- These techniques can fall under certain categories.
- Among these categories are:
   1. **Constructive solid geometry**.
   2. **Primitive distancing**.
   3. **Cell decomposition**.
   4. **Spatial enumeration**.
   5. **Different tree representations**.
   6. **Translational and rotational sweep representations**.
   7. **Boundary representation**.
   8. **Polygon modeling**.

## 4.1 Wireframes
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6AwxlXxPu5jPJ-8ldHXGkpX-Vmg7SH-XheaKCeoxzbU46yycUp-KkYB3Znipd_wNg-6daXtBRIN3nlBmHtWYanYqkxbg_W82_pwUdkiL3w-qiGubDJA2MFLqdCDpzcZtE9RkFRq7-1MitKUpeNESC=w1006-h376-no?authuser=0)
> An example is shown in the above **Figure 4.1**.

> As a matter of fact, there are **`different methods`** to represent a wireframe model.
- One of these representations is referred to as ***explicit edge listing***.
   - In this representation,  a 3D model is stored as <u>two tables</u>:
      1. **A vertex table** --> where an entry is composed of:
          - A vertex number.
          - Its *x*-, *y*- and *z*- coordinates.
      2. **An edge table** --> where an entry consists of:
         - An edge number.
         - Its starting and ending vertices.

> **Figure 4.2** shows an example of wireframe for a cube:
>    - Whose side length is **`2 units`**.
>    - Centered at the **`origin`**.

> As listed in **Table 4.1**, 
>    - Vertex table entries consist of vertex numbers and their coordinates.
>    - Edge table entries contain edge numbers and starting and ending vertices.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d9OSztHm6AhNStHVBNUEYRGPMKsq5b_R0ZssJfQ8I1Y3y7_iN_r3cxvQ7Xwz0L-j46Nt56BUD_MwBHu9M77XwOJEIOcgA8CpNNwL502WbKoG4bm6e9yBdI46S3411bwqPVj5tFWCumYzoDYUHL1Dg1=w1006-h300-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cRjwTS7seDEsptm0oEmYibAkYZVOePzfcqP_sMOIzc_X5u_AQ85f5WA7NQGCJpd7QLq1uhsHNQxP7PJ0cMuVUEqWDsdTJYizJ4rpFLZAou52R9rDikdEJHnzykS1pWmvnghBa7N8VtMefcnvc_k3Re=w894-h296-no?authuser=0)

#### *Example 4.1: [Wireframe Modeling]*
 
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fR7QBpgJCr_ocFql_w8ZGE-xvg3r-ogH2qR9snhmpGdB-8yCHuXMLpi27JyECYD2Iyoh8tLPU386MtbxLI0GxCPVqozmkw_DsU4YylQ8a7tlTv7wTQPJaTTsvbAMfmrO-JtwiIl2cUJbgyTl9pcyqf=w906-h278-no?authuser=0)

> Consider the **`tetrahedron`** shown in **Figure 4.3**, where
> - The vertices are indicated by <u>lowercase letters</u> (i.e., "a", "b", "c", and "d").
> - The faces are indicated by <u>uppercase letters</u> (i.e., "A", "B", "C", and "D".
> - The edges are indicated by <u>digits</u> (i.e., "1", "2", "3", "4", "5", "6").\
>&nbsp;
>- The coordinates of the vertices are <img src="https://render.githubusercontent.com/render/math?math=[x_a, y_a, z_a]^T, [x_b, y_b, z_b]^T">, etc.
- Write down the entries of the vertex and edge tables for this tetrahedron if it is to be represented as a wireframe model.

#### *Solution 4.1*
- The vertex and edge tables of this tetrahedron shown in **Figure 4.3** are the following:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c7z0jLJ_Lb-j8So_MmntZALGXAxOpuvQWOLOS8qTBgAfUJ2cpt1ZVWLx2fSRCgdJ43JHjrApPiRoeCcwgrA75Ls0vZJMkVHQNHWcVNQ3M6cvaW08F5Cb5L2pjEyPD54ubNdJdI8WsXjviDjMVzq0Ne=w901-h485-no?authuser=0)

### 4.1.1 Wireframe Pros and Cons
- On the **positive side**,
   - Wireframes are `easy to construct`.
   - Wireframes are `easy to clip`.
   - Wireframes are `easy to modify`.
   - Wireframes are `easy to transform`.
> They could be the <u>best choice</u> for <u>previewing models</u> since `less information` processes `faster`.
- On the **negative side**, however,
  - Representing a solid as a wireframe mode could be **`ambiguous`** sometimes.
  - And could result in **`different interpretations`** for the same model due to the <u>lack</u> of **`face information`**.\
  &nbsp;
  - Sometimes, using wireframes might result in **`unrealistic models`** as the one shown in **Figure 4.4**.
  - In case edges are <u>curves</u> rather than <u>straight line segments</u>, more info will be required to store (e.g., **curve equations**).

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cDZhru7jU6PTWsD4jhjurVMMnrGq6ngkBGX9Vtp86My9dkfcMohmm0EpCZz5e-0pRzNRK-cxs40afus9EQ06whNS_9_BPltFQ2XvsOv3GxdmbLk15ZoJCSVwEE1v11WDQN3DGgwBCCrUZ6mgGAoOnU=w881-h222-no?authuser=0)
## 4.2 Boundary Representations
> ***Boundary representations*** or ***B-reps*** can be used to avoid the source of ambiguity arising in wireframe models.
- This is achieved by adding **surface information** to **vertex** and **edge** information that appears in wireframe models.
- Consequently, a solid is bounded by **`surface patches`** or **`faces`** forming ***interior*** and ***exterior*** for the solid.

### 4.2.1 Baumgart's Winged-Edge Data Structure
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f1Ojkf1s_It4iRmmzDP9491SN262lDp6_5dzmNI2Qtn3c4MhAmgK3g2azeCGh4OriDnqGKt2aLWn3opjM1Rwmy3xIcm82V0pOLyCr5Znvc0p2zL22cHyCivbIsklc_PXgKe2a6WPSRpVpXhrhXOffL=w855-h298-no?authuser=0)
> **Figure 4.5a** shows a `pyramid` where edge "1" connects vertex **"a"** to vertex **"b"**.
> - This edge is the intersection between face **"A"** and face **"B"**.
> - Edges are **`clockwise ordered`** while they are viewed from outside the box.
>    - For example, 
>       - The edges of face **"A"** are ordered as --> **"1", "2", "3"**.
>       - The edges of face **B** are ordered as --> **"1", "4", "5"**.\
>  &nbsp;
>  - Faces, edges and vertices are traversed where the `direction of traversal` is <u>important</u>.
>  - For example, if you traverse edge **"1"** from vertex **"a"** to vertex **"b"**,
>     -  Face **"A"** will be on the **right**.
>     - Face **B** will be on the **left**.
>- They will switch positions if traversal is done from vertex **"b"** to vertex **"a"**.\
>&nbsp;
>- Each edge is traversed once while traversing the face it surrounds.
>- This means edge **"1"** is traversed **twice**;
>   - Once while traversing face **"A"**.
>   - Another time while traversing face **"B"**.
> - However, this is done in <u>different directions</u> as shown in **Figure 4.5b**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fXOGyZB1-i6Pd5ym0m_PZJwiv1LoN14lHgLXjexc6E3dgtm1b0B-LMU4paSCKd_t1owNhDTgIG9-__4Utz1FEkAysUvrUzMffW2hDfS0jn_VYPqqOUDbFk608TddIAMYZlx6f2VCYJmDAT7gK1PVbf=w761-h496-no?authuser=0)
- In order to represent an edge, we need:
   1. The vertices it connects.
   2. Its left and right faces.
   3. The predecessor and successor of this edge when traversing its left as well as its right faces.\
   all combined in an ***edge table***.
> For edge **"1"** in **Figure 4.5**, the information is listed in the edge table shown in **Table 4.2(a)**.
>   - Because the four edges **"2"**, **"3"**, **"4"**, and **"5"** form `wings` for edge **"1"**, edge **"1"** is said to be ***winged***.
- `Queries` about which `vertices, edges, and faces` are <u>adjacent</u> to an `edge` can be answered in <u>constant time</u> by using the edge table.\
&nbsp;
- In order to `query` about other adjacency relationships (i.e., which `vertices, edges, or faces` are adjacent to which `vertex` or `face`),
    - Baumgart's winged-edge data structure has, in addition to the edge table, two more tables.
    - One for **vertices** and another one for **faces**.\
&nbsp;
- In the ***vertex table***, each vertex is associated with an ***edge*** passing through it.
- In the ***face table***, each face is associated with an ***edge*** surrounding it.
> Different choices of edges in both cases may result in different tables.

#### *Example 4.2: [Baumgart's winged-edge data structure]*
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fR7QBpgJCr_ocFql_w8ZGE-xvg3r-ogH2qR9snhmpGdB-8yCHuXMLpi27JyECYD2Iyoh8tLPU386MtbxLI0GxCPVqozmkw_DsU4YylQ8a7tlTv7wTQPJaTTsvbAMfmrO-JtwiIl2cUJbgyTl9pcyqf=w906-h278-no?authuser=0)
> Consider the **`tetrahedron`** shown in **Figure 4.3**, where
> - The vertices are indicated by <u>lowercase letters</u> (i.e., "a", "b", "c", and "d").
> - The faces are indicated by <u>uppercase letters</u> (i.e., "A", "B", "C", and "D".
> - The edges are indicated by <u>digits</u> (i.e., "1", "2", "3", "4", "5", "6").
- Write down the entries of the `edge table` of `Baumgart's winged-edge data structure` for this `model`.

#### *Solution 4.2: The entries are listed in the following table:*
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eX8Ymx5yhREdczQ5wAQBqV0pCKuzDzI3SD4DjZowuHyQ_Z0ZNtaxaaQEbqs8FMicxfs0BqTaxpoDyT_zxcU8acj4kTku0cMlAYSk-MeMpyB6lBBYFvsA4KT4QlCJQo4g7SQvHyMETRY2YE0LBMUF3z=w921-h252-no?authuser=0)

## 4.3 Constructive Solid Geometry
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dn28M-vh7OGtXllvx3FFFvkC7ODVeJK7lEBqQSt5GimLtq0HrE2Ex9S2LMAG9laEQgNmbsxfq2_94EDXgvLHlVBYFZ4_fFwminf5Ozop6voNAOfscxr7FqXDsdU7MXjaquzRUWXvq_1XwIixFlbufM=w637-h153-no?authuser=0)

> ***Constructive Solid Geometry (CSG)*** is a technique used in solid modeling.

> The `simplest` solids used for the 3D modeling are called `primitives`.
- A ***solid primitive***:
   -  Is an object of simple shape (e.g., cube, cylinder, sphere, etc.).
   - Is often created through a ***number*** of ***parameters***.
   - `For example`, a sphere is created by passing the (1) **`location`** of its **`center point`** in addition to its (2) **`radius`**.

> Once a primitive is **instantiated**, it can be **transformed** (e.g., translated, rotated, or scaled).
- A ***complex object***:
   - Can also be created using CSG.
   - This is done by `combining` **`two or more primitives`** through `boolean operations`.
   - The final complex 3D object or 3D model depends on:
       1. The primitives used.
       2. Their transformations (if any).
       3. The Boolean operations applied.
       4. Their order of execution.

### 4.3.1 Boolean Operations
- Boolean operations used with solids are similar to those used in **set theory**.
- These operations include:
   - Union.
   - Subtraction.
   - Intersection.
> Processed solids for all operations may lie in <u>any number</u> of <u>arbitrary planes</u>.

### 4.3.1.1 Solid Union
> In **set theory** --> the union of sets is a set that contains all the elements in ***all unionized sets***.
- Thus, if ***A*** and **B** are two sets, the union of ***A*** and ***B*** (denoted by <img src="https://render.githubusercontent.com/render/math?math=A \cup B">) is a single set that contains all the elements from A or B.
- An element ***x*** is an element in <img src="https://render.githubusercontent.com/render/math?math=A \cup B"> `if and only if` it is an element in ***A*** or ***B***.
- For example, the union of the sets **A = {1, 3, 5}** and **B = {2, 4, 7}** is <img src="https://render.githubusercontent.com/render/math?math=A \cup B = \{1, 2, 3, 4, 5, 7\}">.

> In **solid modeling** --> the *union operation* combines two or more different solids into <u>one composite solid</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cWgavPTjgq9C20LRPMyofdt5cWh-CjXLEqsTnnmM0sCoe79o2EnQnBmWjPj2LOOjaYIbPmwwlo7YykpN20dF9DO46EAA_dNsLDcIMKFhYfOpWTQJ5yMVk3HsCK1hbO2Fk35NnOSD9MTFQ8oNYk6sZG=w632-h424-no?authuser=0)
- **Figure 4.7b** shows the union of two solids; A and B.
- The resulting solid <img src="https://render.githubusercontent.com/render/math?math=A \cup B"> includes the ***total volume*** enclosed by both solids (i.e., A and B).

> It should be mentioned that the resulting solid is ***not affected*** by the `order of processing` the solids as the **`overall volume`** remains **`unchanged`** by changing the order.

#### 4.3.1.2 Solid Intersection
> In **set theory** --> the intersection of two sets is a set that contains all the elements that belong to both intersected set.
- Thus, if ***A*** and ***B*** are both sets, the intersection of ***A*** and ***B*** (denoted by <img src="https://render.githubusercontent.com/render/math?math=A \cap B">) is a single set that contains all elements that appear both in ***A*** and ***B***.
- An element ***x*** is an element in <img src="https://render.githubusercontent.com/render/math?math=A \cap B"> `if and only if` it is an element in ***A*** `and` in ***B*** as well.
- For example, the intersection of the sets **A = {1, 3, 5}** and **B = {3, 5, 7}** is <img src="https://render.githubusercontent.com/render/math?math=A \cap B = \{3, 5\}">.

> In **solid modeling** --> the *intersection operation* calculates the common (overlapping) volume of two or more solids.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cWgavPTjgq9C20LRPMyofdt5cWh-CjXLEqsTnnmM0sCoe79o2EnQnBmWjPj2LOOjaYIbPmwwlo7YykpN20dF9DO46EAA_dNsLDcIMKFhYfOpWTQJ5yMVk3HsCK1hbO2Fk35NnOSD9MTFQ8oNYk6sZG=w632-h424-no?authuser=0)
- **Figure 4.7c** shows the intersection of two solids; ***A*** and ***B***.
> It is important to note that the resulting solid is ***not affected*** by the `order of processing` the solids as the **`overlapping volume`** remains **`unchanged`** by changing the order.

#### 4.3.1.3 Solid Subtraction
> In **set theory** --> the subtraction of two sets is a set that contains all the elements that belong to the first set but not the second set.
- Thus, if ***A*** and ***B*** are two sets, the subtraction of ***A*** and ***B*** (denoted by A\B or A - B) is a single set that contains all the elements that appear in ***A*** but not in ***B***.
- An element ***x*** is an element in A\B (or A - B) `if and only if` it is an element in ***A*** but *not* in ***B***.
- For example, the subtraction of the sets **A = {1, 3, 5}** and **B = {3, 5, 7}** is <img src="https://render.githubusercontent.com/render/math?math=A - B = \{1\}">.

> Unlike the previous two operations, the order in set subtraction is important as <img src="https://render.githubusercontent.com/render/math?math=A - B \neq B - A"> or <img src="https://render.githubusercontent.com/render/math?math=A\B \neq B\A">.
> - For the previous sets, <img src="https://render.githubusercontent.com/render/math?math=B - A = \{7\}">.

> In **solid modeling** --> the *subtraction* or the *difference operation* calculates the <u>difference volume</u> resulting from subtracting two or more solids.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cWgavPTjgq9C20LRPMyofdt5cWh-CjXLEqsTnnmM0sCoe79o2EnQnBmWjPj2LOOjaYIbPmwwlo7YykpN20dF9DO46EAA_dNsLDcIMKFhYfOpWTQJ5yMVk3HsCK1hbO2Fk35NnOSD9MTFQ8oNYk6sZG=w632-h424-no?authuser=0)

> The difference or subtraction operator is **`order-dependent`**.
> - In other words, the order of processing the solid under consideration is very important as it results in quite different solids.

### 4.3.2 CSG Expressions and Trees
> Consider the cube shown in **Figure 4.8**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eF3VlubsYjG66u6aelqAh7thDi_vJL55Hj6zpi_kFODPJnNdjTUKBmjbJPOYvIHKTjNXJ3Ebgzm6UG9aaUXu9P8Mz-scIAWB8iJdsC8aRqTPULb_2i0h8MnQD-AfE5BQ24drcNl4UBJegAHCyBRq36=w632-h221-no?authuser=0)
- It extends from <img src="https://render.githubusercontent.com/render/math?math=[-1, -1, -1]^T"> to <img src="https://render.githubusercontent.com/render/math?math=[1, 1, 1]^T"> (i.e., each side is **2 units long**).
- The cube is to be transformed into a ***rectangular block***:
   - Centered at <img src="https://render.githubusercontent.com/render/math?math=[1, 2, 3]^T">.
   - Whose side lengths are ***2***, ***3***, ***3*** units long along the ***x***, ***y***, and ***z*** directions respectively.\
&nbsp;
- In order to achieve this, the following operations are performed:
    1. Scale the cube 1.5 times along the ***y*** and ***z*** directions.
       - The scale along the ***x*** direction should remain unchanged.
    2. Translate it using a translation vector <img src="https://render.githubusercontent.com/render/math?math=[1, 2, 3]^T">.

> These operations can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e3lAghv8azo1nDcq1NSoj3O3eZtfTqxa60YXCUT-RfCnKSrI2NRYeqUHD5rsdQTbAgFCJuvkwko66u4FaZWzcjNgUin93nMIykBR3qMY_auP5zajkcz29a8yt_-DhB-9fXH9Re_Q85bsDNx0eYo46X=w1006-h69-no?authuser=0)

> The previous representation is called a ***CSG expression***.
- This expression indicates that:
   - There is a solid called **`"Block"`**.\
   &nbsp;
   - Which is scaled using scaling factors of 1, 1.5, 1.5 along the x-, y-, x- directions respectively.\
   &nbsp;
   - After scaling, this solid gets translated using a translation vector <img src="https://render.githubusercontent.com/render/math?math=[1, 2, 3]^T">.\
   &nbsp;
   - Notice that each of the "scale" and "translate" operations takes two arguments each:
      - The solid to be operated on.
      - The parameters of the operation.

> Generally, we can write any `sequence` of `operations` performed on a `solid` as a ***CSG expression***.

> ***CSG operations*** extend to cover **`Boolean operations`** as well as **`transformation operations`** as clarified in the following examples. 

#### *Example 4.3: [CSG Expressions]*
> Suppose that you have three primitives as shown in **Figure 4.9**.
>  - A sphere A.
>  - A cylinder B.
>  - A torus C.

> It is required to have the result shown in **Figure 4.9d**.
> - Determine the steps to follow and derive the CSG expression.


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ej7P0BOU4TWhG6s59QIKF0syc7UWprHfLIWdjMi0jIdTonmrNObIn9cI5Lxj1ZF-IOppWJoJqxrzEMR1W1fwKEB8SZwihZnTnkO8rAi87sbstM7sr0zZiLgCw19J7SkE8ayv1wJyCVJa_xvToqdUbt=w632-h192-no?authuser=0)

#### *Solution 4.3:*
- The result of **figure 4.9d** is achieved by unionizing ***A*** and ***B*** and subtracting ***C*** from them.
- This can be written as a CSG expression:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eruDMwqzytpKig09adRD456fr1foxQ5aHg-3vLS2O7D0K6biSyO4FQ_-SA8_1VOaH32zso-Xb6WliNagcM1ZkUBd1KNLk0CTsH9FePN3PFLH3zkGcm1EE5WpWIG_vuKeRmmZ9SHrykoKIXjbTWl2oX=w952-h69-no?authuser=0)\
or

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eBgMf8TODwB8J4YOd0IWfIQV-vorT7Xf3wL0iwmxbjvHZV5aGvSiBZ-jShYqXZ4iiJpS0nyG7dC-9uhtEgqrCmkjS9lR381beDJZFQao8HfQmM1ERMS3l1GcG9vlaDTjB-nxRFg7hUVSbXxLNo7O8T=w889-h50-no?authuser=0)
- The **CSG** represents the final structure of the solid.
> Any solid can be expressed as a CSG expression
> - In turn, every CSG expression is associated with a ***CSG tree***, which also represents the solid.
> - A CSG tree may be implemented as a **`tree data structure`** with:
>     - `Operators` at the <u>internal or branch nodes</u>.
>     - `Simple primitives` at the <u>leaves</u>.\
>    &nbsp;
>    - Some internal nodes represent **Boolean operators** while other represent **transformation (translation, rotation, scaling) operators**.

> The CSG tree representing the solid of **Figure 4.9d** is shown in **Figure 4.10**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fbCgy64i_CPLUzafA01Ks_Yby1AXg946680NNNACMSM0jQbnOChUvSX5Jg1fhhOkbDsMF9ISSn3i7bp40HUf1CKgn542t239_eYZ73Ghk9ONeVAuErmU-nRj5njwIIrvRMjl1aCCHLa_QbjExhAY0_=w595-h219-no?authuser=0)

#### *Example 4.4: [CSG expressions and trees]*
> Suppose that you are asked to build a **3D modeling software**.
> - This software can create two types of solid primitives:
>     - Cylinders.
>     - Cubes.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fUePwGmMA5noR29AI8o7qC-H3051USd0iemBc0PA0DsJGSp0_CO-flNH2UDmqvIYy051WcE-vlXM2g9PXG8twHIJy1RwO5XlvG1-nTYIoPjDAmFiozlgAhDubrInuIn8NqkoswDxxTCQuyCUDBe4ZF=w660-h483-no?authuser=0)
- Every primitive instance is initially created at the **`origin`** of the 3D coordinate space as shown in **Figure 4.11a and b** with **`length`** equal to the **`unit`**.

> You will use these primitives to build a **`3D model`** for a **`table`** as shown in **Figure 4.11c**.
- **Goal 1:** Create the CSG expression required to represent the solid.
- **Goal 2:** Build the CSG tree representing the previous expression.

#### *Solution 4.4:*
- **Step 1:** The top of the table is created as a cube and transformed as follows:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d3TbbALfb7TqWrCjx8ft4iPdD90V-k6WogSnTB1UsXKAczqTeoknaYX8tA4IDvO4A6ARUBoNfvUWtXQaQAu7q-5QrwKSU0n5mMolvp65etz9eL1tNsZhJMVrkUGWk4DrY910Pv7qF_UTLQhywv3Prb=w505-h44-no?authuser=0)

- **Step 2:** Then the four legs are created as cylinders and transformed. This is expressed as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dUbfXnDlb3874LUDl0twg4eSXSFwR9_s3LOwRkUMg7LDY7hzrGRWy_xs2LOWeWzTr7ffBXrVLRQnyVJ-iN3ifIezwhF-J05HuSdE5lo7QPKAxE-qbHl8W4JNCBKadBH8gsB3YY6_vRszRuaXJM9XVr=w582-h94-no?authuser=0)
- **Step 3:** All five solids are then unionized.
- Thus, the CSG expression can be written as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cgdQF466WuKOD1Qd9Okp4REsXLrKw40ybeZ17epShv7I1lMitJCO7A7qrbV-DndI-dhTzUHO73iKz0CM-6xy9-h3Rp-a0oGZxUKHiKbQpZM0RrpS1k-6ZQ4vpb_O7nILtbGnfiT6ClrPy5tJsSHYUU=w570-h65-no?authuser=0)
- The corresponding CSG tree is shown in **Figure 4.12**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dhvb6T-0WbAHEajI0PetjeDiZg4YPd0LEvcCdvfBnDYQakSEdYsoI6acZG9x2AkKWFJhLt36fz_e0g70SzHMoIqkbxCA64FC-o1Iaj8vTL9FXBtps1XJSbKFFO4ozu-TNV1V1M9HNKKzrdjYRyeK37=w645-h372-no?authuser=0)
> Pay that the order of performing operations affects the nodes in the tree.

> **Note:** In some implementations, intersection and union nodes may have `any number of children`.
>   - If this is the case in our example, the tree will contain <u>one union node</u> that has **`five children`** representing the **`transformed primitives`**.