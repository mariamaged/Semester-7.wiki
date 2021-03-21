# Computer Graphics - 3D Modeling
### Abstract
- Solids are **3D models** that are used to represent `objects` in **3D space**.
- Examples of **simple solid primitives** are:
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

> **Note:** In some implementations, **`intersection`** and **`union`** nodes may have `any number of children`.
>   - If this is the case in our example, the tree will contain <u>one union node</u> that has **`five children`** representing the **`transformed primitives`**.

### 4.3.3 Regularized Boolean Operations
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ck9v8DP4AVZYyQCBET8MAsqOEcQ2VWYA-a9vElb7Ozh_XLCatlD_0ClwPm8LJwabswc8LvDx6gyqjn2IRHHBAhwddxMTS56AzU4qNY-XuiiAyeVm7R7UKOtq-BZNkCX_0cmIVP4o3DUDWkcLCWXIyk=w632-h459-no?authuser=0)


> The said boolean operations applied to solids should result in solids as well.
> - An example is shown in **Figure 4.13a** where two cubes are <u>intersecting</u> to produce a **3D solid**.

> However, this is not always the case.
> - In **Figure 4.13b-d**, the <u>intersections</u> are:
>   - A rectangular face.
>   - An edge.
>   - A point.\
>   which ***do not represent*** 3D solids.

> In **Figure 4.13e**, there is `intersection at all (i.e., an empty set)`. 
***
	Solution
- In order to avoid the above situation, we need to ***regularize*** the Boolean operations.
- This is done by using:
   - Interior.
   - Exterior.
   - Closure.\
   of solids.
1. The ***interior*** of a solid  -->
    - Contains all points inside the solid.
2. The ***closure*** of a solid -->
    - Contains the (1) `interior points` in addition to the (2) `surface points`.
    - Boundary or surface points --> are those points  at <u>distance 0</u> from the ***object*** and ***its complement***.
3. The ***exterior*** of a solid -->
   - Contains points that do not belong to the solid closure.
***
	Steps
> Using these concepts, regularized Boolean operations are performed as follows:
> 1. The Boolean operation is performed as usual.
> 2. The **interior** of the result is computed, which *may result* in an **empty set**.
> 3. The **closure** of the last step is computed. This adds the boundaries back.
***
	Regularized Boolean Operators
- These operations can be expressed for two solids ***A*** and ***B*** as follows:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-WcvPI_zD6w1n3oN6AYe4p5m6Dbzw14Oj92kY6AX6L1aeZizA_l8b6hjI9ceLN934cuFt8tSsU9akn21UhLV8k8fsHK3r4rXIzUIgecw06JRFAiGogN3Ytdl8hU5-hPgubS6sq6xOt8a14dgGy4Ln=w581-h39-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\cup"> and <img src="https://render.githubusercontent.com/render/math?math=\cup^*"> represent the **ordinary** and **regularized** union Boolean operators respectively.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ej8C-qsnugGMXN7BnkP70UTfJBtpTj7Q41ol_8EpcjWMjmQk_spJCi9UlK1R3RuKMofs10FDLovuMuULZGTmjPS3r6dKp4TzzAtZp0mfU0FSAERJIVZIVAxXQudOkgZ34XjRcQnPPGhB7TiXR4SqKX=w589-h50-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=\cap"> and <img src="https://render.githubusercontent.com/render/math?math=\cap^*"> represent the **ordinary** and **regularized** intersection Boolean operators respectively.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fcE5pVWsd5lV5Yv30erOHcKnxwVaLFnNod-DDm9GH8XtrjPOK8R25FExkZSi0TDXAUQ4asBTWPi9KXJvJQh4a2gQLdmDP8cT5oGYyraAuHz4FKA28vRftPsmT7HZ5OEWOphOQe4Yq_30cYS0bJ8Rhy=w576-h32-no?authuser=0)\
Where <img src="https://render.githubusercontent.com/render/math?math=-"> and <img src="https://render.githubusercontent.com/render/math?math=-^*"> are the **ordinary** and **regularized** Boolean subtraction operators respectively.
- In the last example of **Figure 4.13b**,
   - The Boolean intersection results in a rectangular face; hence,
   - The interior of a rectangular face is empty. Consequently,
   - The closure of the last step is empty as well.

> Similar outputs are obtained for cases ***c***, ***d***, and ***e*** of **Figure 4.13**.

## 4.4 Spatial Representations
> These ***spatial representations*** of a solid deals with the solid as a **`collection`** of **`adjacent non-overlapping more primitive solids`**.

- This ***decomposition*** differs from one representation to another as primitives' shapes vary in (1)`sizes`, (2)`types`, etc.

### 4.4.1 Cell Decomposition
- In ***spatial enumeration***, the **`space`** is split into `equal-sized small volume elements` or **`voxels`**.
> A voxel may be:
>  - Vacant.
>  - Occupied.
- Voxels that belong to the solid are <u>flagged</u> as <u>occupied</u>.
> Although not necessary, a voxel is usually a cube.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dJA9IkKVysoxRmemfhWDTgJZkQhY_8o8h-1NF6tJHDNFzozSjR9MkrpkRZ5A4bIGYEnh9CEwklQk6SDn0Cjq4jjXRNFPWAmUtrTe3bH4v_RMbJmsRjYG2ERKM_ySKmVy2zaEvi_7nIJNFB_DBf1Vjz=w972-h388-no?authuser=0)
- Any 3D model can be represented as a **list** of **occupied voxels**.
- It can be decided if a voxel is occupied or vacant by testing its `position` and `coordinates` against the borders of the 3D object represented.

#### Example 4.5: [Spatial Enumeration]
- A **`sphere`** whose **`radius`** is `5 units` and centered at the **`origin`** is to be represented as voxels.
- The voxel size is `1 x 1 x 1 units`.
- The center point of each voxel has <u>integer coordinates</u>.
   - e.g., <img src="https://render.githubusercontent.com/render/math?math=[0, 0, 0]^T, [1, 2, 0]^T, [2, 4, 3]^T">.
- A voxel is declared occupied if its center point is ***inside*** the sphere.

> Determine whether the following voxels are declared vacant or occupied:
>    - <img src="https://render.githubusercontent.com/render/math?math=[2, 4, 2]^T">.
>    - <img src="https://render.githubusercontent.com/render/math?math=[2, 3, 3]^T">.
>    - <img src="https://render.githubusercontent.com/render/math?math=[0, 5, 1]^T">.\
>    where these coordinates represent the center points of the voxels.

#### Solution 4.5
- A voxel is occupied if the distance from its center to the origin (i.e., the center of the sphere) is ***less than or equal*** to the radius of the sphere.
- The Euclidean distance is given by Eq (B.9) as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3chCT93W_19VfW5eujIWIWnKofT7P0VFCnNiirRELlALVOKRBnkxEPUiadfqVU4TWPb3udGAtziaVYoPXwgAT5FUjI6OSf62q_osZONWD2Rg8qPfpTUN54Emk0aMcXbP9U0_LnQJ2CtPYGplnNxkItr=w788-h97-no?authuser=0)\
thus,\
![enter image description here](https://lh3.googleusercontent.com/lAacTnbGradbIirqD_bJwWm0vMlZbQsH5rVlk63GAz6bzpOZhiBADpoNiElXpOauAkkNq4TQ7HAV)
- Alternatively, a voxel may be declared **occupied** or **vacant** when applying its **`coordinates`** in the **`surface equation`** of a sphere centered at the origin, which is given by:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eCUYqi8llzRY5GmFJognxuitCnBy60j51O-V_sqbk3PqxtqMbCLVx-uG0Db4LqQU7-jlarJiu-qRck5HfSdkmUH0C1ZUg8Ln3E4xxlXinKBPNu6NXXhaIDSurY76gUDyuVtQwsxy0mxQ-dIC6aqWys=w415-h93-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=[x, y, z]^T"> and ***r*** represent the (1) <u>surface point coordinates</u> and (2) <u>the radius of the sphere</u> respectively.\
Hence,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cjpe0rtpF02vOix5RVc164yjXcdOPiRRKitAE0agDQGADOTBjwZXhszJV3Rih7evh1usKgNtAF4HyXJp5km3sYFkxTDXBX28WQ7ReNNfP8soP0IFvncwG1_tG77x61p-sqDJaCDLDNutgjYxrvOKqk=w700-h160-no?authuser=0)
- Once the surface equation is known, determining voxel occupancy is easy.
- **Note:**
    - Because a voxel can be assigned one of two cases; either vacant or occupied, ***partially occupied voxels*** must be approximated.\
    &nbsp;
    - **Figure 4.15** illustrates this problem.\
    &nbsp;
    - This approximation can only disappear 

### 4.4.2 Quadtrees
- The ***quadtree*** idea for partitioning or subdividing a 2D plane is based on a <u>divide-and-conquer approach</u>.

> Such a tree is generated by:
>    - Dividing the 2D plane along ***two directions*** into ***quadrants***.
>    - Each quadrant could be:
>       - Full.
>       - Partially full.
>       - Empty.

> In case of partially full quadrants, **subdivision** continues ***recursively*** until quadrants are either:
>    - Full.
>    - Empty.
>    - Until a specific tree depth or a minimum area is reached.

- Following this idea,
  - **Leaf nodes** will represent full and empty quadrants.
  - **Internal nodes** will represent partially full quadrants.

> Quadrants could be:
>    - Numbered from 0 to 3.
>    - named with respect to the center of their parent as SW (South West), SE (South East), NW (North West) and NE (North East).

> However, no standard numbering or naming exists.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eMZNAq2bNhQaz64cg4r9ayf43gSS6YTgd50MAVjBVftsCZ6K8cYjUZ0o0vhDHpeO8GZHwNspS1ct4bdF4FJF7Hi65WxP41wvOnQFp6iTwSW5F4o_HAZWNbkU6OiYHL5hVh-Qt8X3PZ_b7XM5DUf0BN=w464-h213-no?authuser=0)

> Figure **4.16 (a)** shows an example of a 2D pattern.
- It is required to construct a quadtree representing this pattern using the numbering scheme shown in **Figure 4.16 (b)**.
- The whole pattern contains both filled and empty parts.
  - Thus, the root of the tree is represented as a partially full node.
- A new level is generated and the pattern is divided into four quadrants, which are numbered as shown.
  - It is obvious that the quadrants **"0"**, **"1"**, **"3"** are full.
  - While quadrant **"2"** is partially full.
- Hence, a new level is generated and quadrant **"2"** is divided into four sub-quadrants and so no.

> The whole tree is shown in **Figure 4.16 \(c\)**.

#### *Example 4.6: [Quadtree Partitioning]*
- Construct a quadtree to partition the 2D pattern shown in **Figure 4.17 (a)**.
- The order of constructing nodes is given by:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dH7NFsGKSYPnTi1ifmjs8RLTHUCj7Dcl-F-JtRQe1neTyoMk5xm3ap9-KIdCWhP2L1GJnxl9NpolVtUmpMtvy-ah3385qzNpY6qGyGr2F3GoYMFisQQGEQzDC62xCPCowbnGpZ8dQlQqtuP5wuenXE=w728-h127-no?authuser=0)

- ***Solution: 4.6***

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3enL-wKe34Fi4yjGOHAtlZcbOkq9H5LWehIExRfgGifs9rcTL_ymjc834DJX6xpxc4CfrusUPLue5FT_XV_8dpj9mA3YrWakzkJnuVhYQxzqUEjlEEsub6pMh8G_wljh9Wp3TQdBalRwGyQLCDOQILV=w486-h381-no?authuser=0)

### 4.4.4. Octrees
- ***Octrees*** can be regarded as the extension of quadtrees in ***3D space***.
- Similar to quadtrees, octrees are based on a <u>divide and conquer approach</u>.
   - However, splitting or division is performed in 3D space along all three directions so that ***eight octants*** are generated for each ***partially full node at the next level*** instead of four quadrants in the quadtree case.

> Each octant could be:
>    - Full.
>    - Partially full.
>    - Empty.

> In case of partially full octants, ***subdivision*** continues until octants are either:
>    - Full.
>    - Empty.
>    - A specific tree depth or minimum volume is reached.
- Following this idea,
   - **Leaf nodes** will represent **full and empty octants**.
   - **Internal nodes** will represent ***partially full octants***.

> An example of numbering the octants is shown in **Figure 4.18**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eTdsN0Ok-3Y3x5cxuLKyzqFsuuFs4NJsSN7l0bydc2OUcUBF1_0j5L_1ygAXE9_fyHDfnShJftiu8eqbPemretZHACwqJnZbPUeyTZT1VVYyr3o4z6RVZ5wO7Z7uc65eiIXG6mO5_9V5xEseU9yCFM=w561-h218-no?authuser=0)
#### *Example 4.7: [Solids as octrees]*
> ***Figure 4.19 (a)*** shows a 3D model.
- It is required to construct an octree representing this model using the numbering scheme shown in **Figure 4.18**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c1-77z-FCyr1DxAGWw73iWM0McsviGpR4c8JmAUlmVwSy5CSLzAJ-qq6ogYXPeTQzrku1UektziU9zqWH8-2Zu06-uVIQsJicxFYp_M2Z2SDFRX8DNWKPsRnOjwjZin_fySIYhvKPID-DFoiQZLsPT=w534-h410-no?authuser=0)

#### *Solution 4.7:*
- The octree for this model of **Figure 4.19 (a)** is shown in **Figure 4.19 (b)**.

> Note that there are filled and empty parts (indicated by solid and dashed lines).
> - Thus, the root of the octree is represented as a partially node.
- A new level is generated and the partially filled root is divided into eight octants, which are numbered as shown.
- It is obvious that octants **"0"**, **"1"**, **"2"**, **"4"** and **"5"** are ***full***.
- Octant **"7"** is ***empty***.
- While octants **"3"** and **"6"** are ***partially full***.
- Hence, a new level is generated and each of octants **"3"** and **"6"** are divided into ***eight sub-octants*** where each of those sub-octants is either full or empty.

### 4.4.5 Bintrees
> Instead of dividing along all three axes in octrees, a bintree divides a partially full node about a `single axis` into `two halves` alternating among axes at each level.
- However, the **`number of nodes`** in a <u>bintree</u> is ***greater*** than those in <u>quadtrees</u> and <u>octrees</u>.

#### *Example 4.8: [Bintree partitioning]*
- If a bintree is constructed to partition the 2D pattern shown in **Figure 4.17 (a)**, what would be the ***maximum depth*** of that bintree?

> The depth of a node is the length of the path from the root to the node.

#### *Solution 4.8*
- The max depth of a bintree is ***6***.
- If the whole patter in 8 x 8, the nodes of the subsequent levels will be:
   - 4 x 8.
   - 4 x 4.
   - 2 x 4.
   - 2 x 2.
   - 1 x 2.
   - 1 x 1.

#### *Example 4.9: [Bintree partitioning]*
> Construct the bintree for the pattern shown in **Figure 4.20**.
- The splitting is to be done ***horizontally*** then ***vertically*** and continues until each leaf node is either:
   - Empty.
   - Full.
> The order of constructing nodes is given by:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ew5uHvNHTgXl28EDseg3n7vBaBIEITfeOm9JjnD4ivKbd0J3A6JOUVwh607ArZsczFDgr5OqOCBrjiQVKAgqmHgWWbnfI6LsRGCCfDvKWQpti6R9_SBpZuOR2LAuJFrzLnf2XuQqLXNlGu3AIgMKMG=w592-h60-no?authuser=0)\
for horizontal and vertical splitting respectively.

#### *Solution 4.9*
- The bintree is constructed and shown in **Figure 4.21**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cAApZV9oPsuduw9Vj-NAOgfdM7Elfv1UR06ye-9289v9L2BGUWyVihXfvy-LNyCMvfZh176JEZ3khmbvz5YmmyZHsOrwk57MLplPc_WW0w1FA-cQ4B_Kkw9yijcbTmM1ynntAtF184PY5SSZ3VcG2I=w655-h390-no?authuser=0)