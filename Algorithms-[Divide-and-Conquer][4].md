# Algorithms - Computational Geometry
## 33.4 Finding the closest pair of points
> We now consider the problem of finding the closest pair of points in a `set Q of n >= 2 points`.
- **Closest** refers to the usual **`euclidean distance`**:  
   - The distance between points <img src="https://render.githubusercontent.com/render/math?math=p_1 = (x_1, y_1)"> and <img src="https://render.githubusercontent.com/render/math?math=p_2 = (x_2, y_2)"> is <img src="https://render.githubusercontent.com/render/math?math=\sqrt{(x_1 - x_2)^2 \plus (y_1 - y_2)^2}">.
- **<u>Note 1:</u>** two points in set *Q* may be `coincident`, in which case the `distance between them` is ***zero***.
- **<u>Note 2:</u>** This problem has applications in, for example, `traffic control systems`.
   - A system for controlling air or sea traffic might need to identify the two closest vehicles in order to `detect potential collisions` between them. 
***
	A brute force closest-pair algorithm
- Such algorithm looks at all the <img src="https://render.githubusercontent.com/render/math?math={n \choose 2}"> = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> pairs of points.
***
	The divide-and-conquer algorithm
- Each recursive invocation of the algorithm takes as input a **subset** <img src="https://render.githubusercontent.com/render/math?math=P \subseteq Q"> and arrays ***X*** and ***Y***, each of which contains all the points of the input subset ***P***.
    1. The points in array *X* are sorted so that their ***`x-coordinates`*** are ***`monotonically increasing.`*** 
    2. The points in array *Y* are sorted so that their ***`y-coordinates`*** are ***`monotonically increasing.`***
***
- **Base case:**
   - A given recursive invocation with inputs ***P***, ***X***, ***Y*** first checks whether <img src="https://render.githubusercontent.com/render/math?math=|P| <=3">.
   - If so, the invocation, simply performs the brute-method described above: try all <img src="https://render.githubusercontent.com/render/math?math={{|P|} \choose 2}"> pairs of points and return the closest pair.
- **Recursive case:**
   - If |P| > 3, the recursive invocation carries out the divide-and-conquer paradigm as follows:
***
	Dividing
- Find a **`vertical line l`** that bisects the point set *P* into **`two sets`**: <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R">, such that:
   1. <img src="https://render.githubusercontent.com/render/math?math=|P_L|=\lceil{|P|/2}\rceil">.
   2. <img src="https://render.githubusercontent.com/render/math?math=|P_R|=\lfloor{|P|/2}\rfloor">.
   3. All points in <img src="https://render.githubusercontent.com/render/math?math=P_L"> are on or to the left of line *l*.
   4. All points in <img src="https://render.githubusercontent.com/render/math?math=P_R"> are on or to the right of line *l*.\
   &nbsp;
   5. Divide the array *X* into arrays <img src="https://render.githubusercontent.com/render/math?math=X_L"> and <img src="https://render.githubusercontent.com/render/math?math=X_R">, which contain the points of <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> respectively sorted by monotonically increasing *x*-coordinate.
   6. Similarly, divide the array *Y* into arrays <img src="https://render.githubusercontent.com/render/math?math=Y_L"> and <img src="https://render.githubusercontent.com/render/math?math=Y_R">, which contain the points of <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> sorted by monotonically increasing *y*-coordinate.
***
	Conquering
- Having divided *P* into <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R">, make <u>two recursive calls</u> .
   - One to find the closest pair of points in <img src="https://render.githubusercontent.com/render/math?math=P_L">.
   - The other to find the closest pair of points in <img src="https://render.githubusercontent.com/render/math?math=P_R">.\
   &nbsp;
   - **The inputs** to the `first call` are the subset <img src="https://render.githubusercontent.com/render/math?math=P_L"> and arrays <img src="https://render.githubusercontent.com/render/math?math=X_L"> and <img src="https://render.githubusercontent.com/render/math?math=Y-L">.
   - **The inputs** to the `second call` are the subset <img src="https://render.githubusercontent.com/render/math?math=P_R"> and the arrays <img src="https://render.githubusercontent.com/render/math?math=X_R"> and <img src="https://render.githubusercontent.com/render/math?math=Y_R">.\
   &nbsp;
   - Let the closest-pair distances returned for <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> be <img src="https://render.githubusercontent.com/render/math?math=\delta_L"> and <img src="https://render.githubusercontent.com/render/math?math=\delta_R">, respectively.
   - And let <img src="https://render.githubusercontent.com/render/math?math=\delta=min(\delta_L, \delta_R)">.
***
	Combining
- The closest pair is either:
    - The pair with distance <img src="https://render.githubusercontent.com/render/math?math=\delta"> found by one of the recursive calls.
    - A pair of points with one point in <img src="https://render.githubusercontent.com/render/math?math=P_L"> and the other point in <img src="https://render.githubusercontent.com/render/math?math=P_R">, and whose distance is less than <img src="https://render.githubusercontent.com/render/math?math=\delta">.\
    &nbsp;
    - Observe that if a pair of points has distance less than <img src="https://render.githubusercontent.com/render/math?math=\delta">, both points of the pair must be within <img src="https://render.githubusercontent.com/render/math?math=\delta"> units of line *l*.
      - Thus, as **Figure 33.11(a)** show, they both must reside in the 2<img src="https://render.githubusercontent.com/render/math?math=\delta">-wide vertical strip centered at line *l*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dp1G4vKjB4114TEI1SuF9FX11HJTy1POBOwx8UAc7nkK9oH89AqbmWQgSDz1lqeenTK7cCuKT4v-6_FRAPMVoA0dtg5rRQwGNgbz7Ix-euIxk4WlPdcr2s1fcI1IMpI_64UR7QmO7yxp2VaTKINEVM=w812-h471-no?authuser=0)
- To find such a pair, if one exists, we do the following:
   1. Create an array <img src="https://render.githubusercontent.com/render/math?math=Y'">, which is the array <img src="https://render.githubusercontent.com/render/math?math=Y"> with all points not in the 2<img src="https://render.githubusercontent.com/render/math?math=\delta">-wide vertical strip removed.