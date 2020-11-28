# Assignment 1 - Dynamic Programming Question 2 (1.8)
## Question
 - Consider the case of 3 knapsacks, all of the `same maximum weight w`, where w is `greater than the sum of some 1/3 of the items` given. 
 - Your task is to divide a given set of items into **`3 sets of equal value`** to be able to put each set in one of the bags. 
 - You can assume that the following invariant holds on the items: 
    - The input items can be split into 3 subsets of equal value and equal weight. 
>Design a dynamic programming solution which identifies the subsets.
## Goal
- Divide the items into three subsets with equal values/profits.
- This means that the three subsets with equal values can either have:
   - Unequal weight sums.
   - Equal weight sums.
- The second condition is the `invariant` and choosing to go with it guarantees that:
    - Each subset can be inserted in each knapsack, since the problem description states that the `capacity` of each knapsack is larger than the sum of the weight of `1/3 items`.
    - That the profit of all three subsets are equal.
> Therefore, we will try to divide the items into three subsets with equal weight sum.

### Technique
- The solution uses **bottom up dynamic programming with tabulation**.
   - This solution uses `2 nested for loops` therefore to move from the top row down to the bottom row.
   - And a `2D array` is used to store the accumulated sums.\
&nbsp;
- The structure of the array is like this:
   - The **first dimension** of the two 2D array represents the items weights and thus has a size **n** where n is the number of items.
   - The **second dimension** of the two 2D array represents the possible sums from adding any item weights together and thus has a size **totalSum/3 - minWeight + 1**.
      - The `minimum sum` is the value of the **`smallest item weight minWeight`**, and is therefore the first index.
      - The `maximum sum` (not maximum possible but maximum wanted) is the **`totalSum/3`** which should be the sum of weights in each individual subset, and is therefore the last index.\
&nbsp;
- The method works like this:
    1. The first row is filled before we enter the nested for loops.
        - Since we have only item, the first one, the only possible sum is its value.
	     - Therefore, the column corresponding to this row with the sum value equal to its value should store a `tuple with the index of this first item (in this case 0)`.
   2. The nested for loop loop on each row (item) and in each row loops on each column (possible sum).
      - **First step:**
      - If the column the loop is standing in has a value and **`is not null`** in the row **`prior to the row where the loop is standing in`**, the tuples in this cell should be moved downwards to the current row. 
      - If a sum was possible before, it should stay possible after adding a new item.\
      &nbsp;
      - **Second step:**
      - After the tuples carrying the indexes of items making a certain sum possible are moved downwards, the **weight of the current item** is added to  this **possible sum**.
      - If the summation of both yields a number that is smaller or equal to **totalSum/3**, then the cell corresponding to the summation of both will carry the tuples of the previous row but with the `index of the current item added`.\
      &nbsp;
      - **Third step:**
      - Lastly, since each row represents a new item, the column corresponding to its weight represents a sum made by having the item by itself.
      - Therefore, a tuple containing the index of this individual item should be put in this cell.

#### Final steps
- After the whole 2D array, the `last column` of the `last row` should hold **all possible combinations of subsets with weight sum equal to totalSum/3**.
- However, since each tuple/subset holds the `indexes` of the `items`, not their `weights`, a certain brute-force for loop should be implement to pick any three subsets with disjoint indexes values so that those three tuples represent the `entire set of items`.
    - Notice that there may be so many possible combinations of subsets with sum equal to **totalSum/3** since there may **multiple optimal solutions**.

### Example 
- Weights = {7, 4, 3, 2, 2, 2, 1}.
- Subset weight should be --> 21/3 = 7.
- The **[]** represent the indexes of the items that are actually stored in the array, while the non-bold [] show how the items add together to create the sum. Just for illustration but is not in the code.
- The last column in the row shows **9 subsets** which have a sum of **7**. We should just pick any three that make an optimal solution.
- For example,
   - `Subset 1`: 7.
   - `Subset 2`: 4, 3.
   - `Subset 3`: 2, 2, 2, 1.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c_Nx-k3cqLn_ktRH2RbiE9ZSVsiKXHdV4WuzKB38NNPbmZu9qAlrXv_e_R8DDoNGI_c5ZkcL0zTcZmLtkyTXwy57pdDHaBSdHGvRzAE_2Ofx982gOOEyICKnzQ1Tf-Fw-M5Vu4MdrhnMiUx4tfFZgS=w684-h458-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cIHXp0w9Gd3elQlXzl8ISu0l9atlJOv9pZhjGp49eXcvp2AoXSLDNfMT_xU-L2WHTq7VX6HvRgcOAQvAViLwnqf56t2zfmP1XIOwByO9P6C7Ae6IOHKHn_l8AiM3LLMTYkL1Cye1nBN-Ijo9jG8YN0=w687-h332-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cOhTpcBIqUmDDqbAguQXV0aqP1ATF1NL_dT1_Kwjjcgz96NDn8rswmf9HtojoY0H2GXYK13DllH1xiOWyOicmDnNn3IuBHPrvDguOrdS8TBZXoo9Q3JnZWOMP0keKMFun6558rYL8prQAkruYtq9C2=w689-h324-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSCyTZ03Mqe4O7MzUIkz2KP0XFuDxpXjNVqhQH8eLdl99w0QT5ZUxen2aFH72moAdfFNw7isYVhCXHC_457EhGcYh-7r-u95cVEGqI17V7fd7r0_6C5eHo0JzkhciG1lFSBsBTqpl4Vwk88f78bQQq=w706-h333-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ejW9bKIKS4E-BI8UscEeXiArAKfmNbLeNifkIEUFKjaqXNbrl_oXEa95pD2PiJMq3zUQaCdyIZL4vV656j3Z00KHTsnfIXaG6jbSQ_vV2QtwSSRRE1xIi3CKqPF133TZtSr5qiHZALh3MjA3G4qR51=w736-h344-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dcudjsJfx9VMvo_rOW9qX1QvdziJ16Qt_Ubrp57MiJsQkQayrO2lNAN5ff2CKUVJfQTUNZuIGOxKQwt9uPvxbGM_GAEaUPZ8zOTLTTv4KW1oMU_npkgbLfECH5ZzmFKwG4qhRUqd-1Xa_sscOG-msJ=w731-h407-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fIJo0MnZvIoe-nkZIAY2BAe8ePP7g0Ow7HP7IPinKhzXD7_fbMAmJ9v6sIAIHsH4d20WsSwXHgNzbhn6-8Wyf5t66s3nMnjQN-TokDGD52vJFrSwBXuqJxFIIMcdYr7sV2Z8NSJAwFllFkkfJUT1bu=w700-h552-no?authuser=0)
### Code
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c1Hzukrg90fDUnY-XnS0EfSqVuBEuTvuXMSM8ukHQhW5h_ie4pbt-3sfI4dcxLiB-KOHhzWGfmpzFoXYffDQ0pRicWCur9TBX4iW-TrldTy4DddcbAYOMF4AUaUDTVNPtbhWkFhq6dx1Qw1LxO0Faq=w1006-h483-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ddFeJDOR3Zn7J76_4Iu8eT2-7x6dQdZb-7KYfexV0Yp99JIzAwH-6WNDKoDDOBiKLHRja52i16wKYGxNEFHiYXfjoNxGz5wuINw-uN5oydELUPkf_ey-DG4fVnD11B3i13hQ8bEQ6_UMg6Ng2ylLU5=w1002-h522-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fC7mF8ummJjM8nM_XmDeBtXKYz67tofyeQ8XPKA7Ug7DrlmEGhoCs8mmbcp2Baaui1wVdvR-UhY5Bh6xResSKbmiXlHVBgK6LjGvBuhHJyjqXJMME90yygSGKSEIkprjWWDu2tS4GgxGCdxbKn468c=w1006-h484-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dIIJPyFwr84b1AihVktAQ08nmDMSRTKlfF0xUGhs_8aUUpZuG3ioyLrg2JUSlXGTaPS6p4gzSfX8AgX1sbOa9j-a0JtTPW0hRcRvekTz7vCkDgsYUcx5R5ELw2vVGOK-XuTVibEU9GhLOcBje0nWXF=w984-h508-no?authuser=0)
```java
import java.util.ArrayList;  
  
public class Assignment1Again {  
    static int[] subsetNumber;  
  
    public static void partition(int[] weights) {  
        // All items in subset 1 at the beginning.  
  subsetNumber = new int[weights.length];  
        for (int i = 0; i < weights.length; i++) subsetNumber[i] = 1;  
  
        // Compute the minimum weight, totalSum, and the wanted sum for each subset (totalSum/3).  
  int sumW = 0, minW = weights[0];  
        for (int i = 0; i < weights.length; i++) {  
            sumW += weights[i];  
            if (weights[i] < minW) minW = weights[i];  
        }  
        sumW /= 3;  
  
        // Initialize the 2D array.  
  ArrayList<ArrayList<Integer>>[][] accumulatedSums = new ArrayList[weights.length][sumW - minW + 1];  
  
        // Fill the first row.  
  ArrayList<Integer> subsetIndex = new ArrayList<>();  
        subsetIndex.add(0);  
        accumulatedSums[0][weights[0] - minW] = new ArrayList<>();  
        accumulatedSums[0][weights[0] - minW].add(subsetIndex);  
  
        // Start the for loop  
  for (int i = 1; i < weights.length; i++) {  
            int currentWeight = weights[i];  
  
            for (int j = 0; j < (sumW - minW + 1); j++) {  
                // If this sum column was possible before this item was introduced.  
  if (accumulatedSums[i - 1][j] != null) {  
                    // Move the tuples downwards.  
  if (accumulatedSums[i][j] == null) accumulatedSums[i][j] = new ArrayList<>();  
                    for (int z = 0; z < accumulatedSums[i - 1][j].size(); z++) {  
                        ArrayList<Integer> partial = new ArrayList<>();  
                        for (int b = 0; b < accumulatedSums[i - 1][j].get(z).size(); b++)  
                            partial.add(accumulatedSums[i - 1][j].get(z).get(b));  
                        accumulatedSums[i][j].add(partial);  
                    }  
  
                    // Add the current index to the tuples if the sum of the current weight and the possible sum smaller than or equal to totalSum/3.  
  int newSum = currentWeight + minW + j;  
                    if (newSum <= sumW) {  
                        accumulatedSums[i][newSum - minW] = new ArrayList<>();  
                        for (int k = 0; k < accumulatedSums[i - 1][j].size(); k++) {  
                            ArrayList<Integer> toBeAddedCopy = new ArrayList<>();  
                            for (int a = 0; a < accumulatedSums[i - 1][j].get(k).size(); a++)  
                                toBeAddedCopy.add(accumulatedSums[i - 1][j].get(k).get(a));  
                            toBeAddedCopy.add(i);  
                            accumulatedSums[i][newSum - minW].add(toBeAddedCopy);  
                        }  
                    }  
                }  
  
                // If the sum column is equal to the item weight, add a tuple there with the item's index/position.  
  if (j + minW == currentWeight) {  
                    if (accumulatedSums[i][j] == null) accumulatedSums[i][j] = new ArrayList<>();  
                    ArrayList<Integer> subsetIndex1 = new ArrayList<>();  
                    subsetIndex1.add(i);  
                    accumulatedSums[i][j].add(subsetIndex1);  
                }  
            }  
        }  
        // Print the 2D array at the end.  
  for (int x = 0; x < weights.length; x++) {  
            for (int n = 0; n < sumW - minW + 1; n++) {  
                System.out.print("Sum: " + accumulatedSums[x][n]);  
                System.out.print("---|--");  
            }  
            System.out.println("");  
        }  
        // Pick three of the subsets that have weight sum equal to totalSum/3.  
  adjustSubsetCombination(accumulatedSums[weights.length - 1][sumW - minW], weights.length);  
  
        // Print the three subsets.  
  for (int i = 0; i < subsetNumber.length; i++) System.out.println("Item: " + weights[i] + ", Subset Number: " + subsetNumber[i]);  
    }  
  
    public static void adjustSubsetCombination(ArrayList<ArrayList<Integer>> combinations, int numItems) {  
        iloop:  
        for (int i = 0; i < combinations.size(); i++) {  
            ArrayList<Integer> secondSubset = combinations.get(i);  
            for (int j = i + 1; j < combinations.size(); j++) {  
                ArrayList<Integer> thirdSubset = combinations.get(j);  
                if (numItems - (secondSubset.size() + thirdSubset.size()) > 0) {  
                    for (int b = 0; b < secondSubset.size(); b++)  
                        subsetNumber[secondSubset.get(b)] = 2;  
                    for (int c = 0; c < thirdSubset.size(); c++)  
                        subsetNumber[thirdSubset.get(c)] = 3;  
                    break iloop;  
                }  
            }  
  
        }  
    }  
    public static void main(String[] args) {  
        int[] weights = {7, 4, 3, 2, 2, 2, 1};  
        partition(weights);  
    }  
  
}
```
  