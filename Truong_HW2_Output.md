# Homework 2 

**Name**: Nha Truong

**Student ID**: 10070780

**Due**: Sep 30, 2024

## Q1 - Problem Solving
### 1-1) Table for book problem 

- For each complexity $f(n)$, solve $f(n) = t$ where $t$ is time limit in microseconds. 
- Example: For $f(n) = \log n$ with $t = 1 second = 10^6 microseconds$, solve 
$$
    \begin{align}
    \log_2 n &= t \\
    n &= 2^t \\
    n &= 2^{10^6}
    \end{align}
$$

|              | 1 second           | 1 minute           | 1 hour            | 1 day              | 1 month            | 1 year             | 1 century          |
|--------------|---------------------|---------------------|--------------------|---------------------|---------------------|---------------------|---------------------|
| $\log n$     | $2^{10^6}$ | $2^{6 \cdot 10^7}$  | $2^{36 \cdot 10^8}$| $2^{864 \cdot 10^8}$| $2^{2592 \cdot 10^9}$| $2^{31536 \cdot 10^9}$| $2^{31536 \cdot 10^{11}}$|
| $\sqrt{n}$   | $10^{12}$ | $36 \cdot 10^{14}$  | $1296 \cdot 10^{16}$| $7.465 \cdot 10^{21}$| $6.718 \cdot 10^{24}$| $9.945 \cdot 10^{26}$| $9.958 \cdot 10^{30}$|
| $n$          | $10^6$ | $6 \cdot 10^7$      | $36 \cdot 10^8$     | $864 \cdot 10^8$    | $2592 \cdot 10^9$   | $31536 \cdot 10^9$  | $3.156 \cdot 10^{15}$ |
| $n \log n$   | $62746$ | $2.801 \cdot 10^6$  | $1.334 \cdot 10^8$ | $2.755 \cdot 1^9$ | $7.187 \cdot 10^{10}$ | $7.976 \cdot 10^{11}$ | $6.865 \cdot 10^{13}$ |
| $n^2$        | $1000$ | $7745$ | $60000$ | $2.939 \cdot 10^5$ | $1.610 \cdot 10^6$ | $5.616 \cdot 10^6$ | $5.618 \cdot 10^7$ |
| $n^3$        | $100$ | $391$ | $1532$ | $4420$ | $13736$ | $31593$ | $1.467 \cdot 10^5$ |
| $2^n$        | $19$ | $25$ | $31$ | $36$ | $41$ | $44$ | $54$ |
| $n!$         | $9$ | $11$ | $12$ | $13$ | $15$ | $16$ | $17$ |

### 1-2) Mathematical Induction Proof

- Base case: for k = n = 1,
$$
    \begin{align}
    k(k+1) &= 1(1+1) = 2 \\ \\

        \frac{n(n+1)(n+2)}{3} &= \frac{1(1+1)(1+2)}{3} \\
                              &= 2
    \end{align}
$$

- Assume true for n = k such that $1(2)+2(3)+3(4)+...+k(k+1) = \frac{k(k+1)(k+2)}{3} $
- For n = k+1:
$$
    \begin{align}
    k(k+1) + (k+1)(k+2) &=  \frac{(k+1)(k+2)(k+3)}{3} \\
    (k+1)(k+2)(\frac{k}{3}+1) &= \frac{(k+1)(k+2)(k+3)}{3} \\
    (k+1)(k+2)(\frac{k+3}{3}) & = \frac{(k+1)(k+2)(k+3)}{3} \\
    \frac{(k+1)(k+2)(k+3)}{3} &= \frac{(k+1)(k+2)(k+3)}{3}
    \end{align}
$$

- Therefore, $\sum_{k = 1}^{n}k(k+1) = \frac{n(n+1)(n+2)}{3}$ for n natural numbers. 

### 1-3) Finding Counterfeit Token

- Base case: for n = 1, we have $3^1 = 3$ coins
    - Pick 2 coins to weigh
        - If both are equal, then the third coin is counterfeit
        - If there is a weight difference, then one of them is counterfeit so only one more weighing is needed
    - Thus for 3 coins, minimum of 1 weighing is required
- For $n = k+1$:
$$
    3^{k+1} = 3 \cdot 3^k
$$
- Divide the coins into 3 groups each having $3^k$ coins
- In the first weighing, 
    - If both group are balanced, then the counterfeit coin is in the third unweighed group. Therefore, we would repeat the divisions and weigh the 3 smaller groups of the leftover coins.
    - If the scale is unbalanced we have minimize the scope of the search to the 2 groups of the coin we just weigh. Then we would have to divide and weigh the coins again until the counterfeit is determined
- We keep weigh the coins until we reach the base case
- Thus, the total number of weighings required for $3^{k+1}$ is: $1$ (first weighing) $+ k$
- In conclusion, the minimum number of weighins required for $3^n$ coins is $n$ weighings.

## Q2 - Insertion Sort vs. Merge Sort

<table>
  <tr>
    <th rowspan='2'>Data Size</th>
    <th colspan='2' style='text-align:center;'>Time (s)</th>
    <th colspan='2'>Number of Comparisons</th>
  </tr>
  <tr>
    <th>Insertion Sort</th>
    <th>Merge Sort</th>
    <th>Insertion Sort</th>
    <th>Merge Sort</th>
  </tr>
  <tr>
    <th>1,000</th>
    <td>0.017</td>
    <td>0.012</td>
    <td>2.474 &times; 10<sup>5</sup></td>
    <td>8,713</td>
  </tr>
  <tr>
    <th>10,000</th>
    <td>1.365</td>
    <td>0.015</td>
    <td>2.499 &times; 10<sup>7</sup></td>
    <td>1.204 &times; 10<sup>5</sup></td>
  </tr>
    <th>100,000</th>
    <td>153.864</td>
    <td>0.162</td>
    <td>2.505 &times; 10<sup>9</sup></td>
    <td>1.536 &times; 10<sup>6</sup></td>
  </tr>
  <tr>
    <th>250,000</th>
    <td>945.63</td>
    <td>0.441</td>
    <td>1.565 &times; 10<sup>10</sup></td>
    <td>4.168 &times; 10<sup>6</sup></td>
  </tr>
  <tr>
    <th>500,000</th>
    <td>3,831.058(&approx; 1hr)</td>
    <td>0.938</td>
    <td>6.248 &times; 10<sup>10</sup></td>
    <td>8.837 &times; 10<sup>6</sup></td>
  </tr>
  <tr>
    <th>1,000,000</th>
    <td>18,131.587 (&approx; 5hrs)</td>
    <td>1.997</td>
    <td>2.499 &times; 10<sup>11</sup></td>
    <td>1.867 &times; 10<sup>7</sup></td>
  </tr>
</table>

![Insertion vs Merge Sort Comparison](insertSort_mergeSort.png)
- The performance of Insertion Sort and Merge Sort was evaluated with many different data sizes ranging from 1,000 to 1,000,000 elements.
- As observed from the table and graph, the insertion sort algorithm takes significantly longer to sort for the smallest data size evaluated here (1,000 elements) with a 0.005s difference. The larger the data size, the more drastic the difference. While Merge Sort has kept its execution time minimal (0.012s for 1,000 elements and ~2s for 1,000,000 elements), Insertion Sort takes 5 hours to finish sorting the largest data set. From the table, it is also clear the Merge Sort algorithm is more efficient in terms of the number of comparisons than Insertion Sort. 

## Q3 - Loop Invariant Proof
### 3-1) Loop invariant technique
- The loop invariant technique is used to prove the correctness of and algorithm, specifically in regards to loops, through three steps: initialization, maintenance, and termination. A loop invariant is a condition that is true before and after each iteration of the loop. 
### 3-2) Loop Invariant 
- At the start of each iteration for the `while` loop in lines 20-28, the elements of the merged portion of the array `arr[0...k-1]` are sorted and contains the first `k` smallest elements from `left_half` and `right_half`.
### 3-3) Initialization
- Initially, the merged array is empty, therefore it is of sorted order. Plus, `i`, `j`,and `k` are initiallized to 0, thus `left_half[i]` and `right_half[j]` contains smallest elements that are not considered into `arr`.
### 3-4) Maintenance
- After each iteration of the loop, `left_half[i]` and `right_half[j]` are compared together, and the smaller element is placed in `arr[k]`. 
- Therefore, `arr[0...k]` contains the smallest `k+1` elements
- Either `i` or `j` is incremented, then the next comparison is between `left_half[i+1]` and `right_half[i]` or vice versa.
### 3-5) Termination
- The loop terminates when one of the subarrays `left_half` or `right_half` is fully merged into `arr`. Since the two subarrays are already sorted, the remaining element of the other subaray are subsequently copied into `arr` using the `while` loops line 31-34 or 37-40.
- Thus, when the loop terminates, the array `arr` now contains all sorted elements from `left_half` and `right_half`. 

## EC 1
- Use `Quickselect` to find the median element, which split the array in two subarrays of size `n`, one half stores smaller values and the other stores larger values.
- Sort both halves using `MergeSort`.
- Pick smallest element in left half and largest element in right half.
- Then pick second smallest from left half and second largest from right half and so on following the plateau-valley pattern
