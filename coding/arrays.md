# 🧠 Java Array Problems — Complete Quick Revision Notes

A full revision sheet for **interview/exam prep**, with **input/output**, **explanations**, and **tips**.

---

## 🔹 1. Smallest Number in Array

### ✅ Problem

Find the smallest element in an array.

### ✅ Code

```java
import java.util.*;
public class SmallestNumber {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int min = arr[0];
        for(int i=1;i<n;i++)
            if(arr[i] < min) min = arr[i];

        System.out.println("Smallest element: " + min);
    }
}
```

### ✅ Input

```
5
3 1 9 7 2
```

### ✅ Output

```
Smallest element: 1
```

### ✅ Explanation

We assume the first element is the smallest and compare every number with it.

### ✅ Tip

Always initialize with `arr[0]` to safely handle negative values.

---

## 🔹 2. Largest Number in Array

### ✅ Code

```java
import java.util.*;
public class LargestNumber {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int max = arr[0];
        for(int i=1;i<n;i++)
            if(arr[i] > max) max = arr[i];

        System.out.println("Largest element: " + max);
    }
}
```

### ✅ Input

```
5
3 1 9 7 2
```

### ✅ Output

```
Largest element: 9
```

### ✅ Tip

Same logic as smallest, but reverse comparison.

---

## 🔹 3. Second Smallest & Second Largest

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Integer[] arr = new Integer[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        Arrays.sort(arr);
        System.out.println("Second Smallest: " + arr[1]);
        System.out.println("Second Largest: " + arr[n-2]);
    }
}
```

### ✅ Input

```
6
4 2 9 7 1 3
```

### ✅ Output

```
Second Smallest: 2
Second Largest: 7
```

### ✅ Tip

Sorting makes this trivial.

---

## 🔹 4. Reverse an Array

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for(int i=n-1;i>=0;i--) arr[i] = sc.nextInt();

        System.out.print("Reversed: ");
        for(int num : arr) System.out.print(num + " ");
    }
}
```

### ✅ Input

```
5
1 2 3 4 5
```

### ✅ Output

```
Reversed: 5 4 3 2 1
```

### ✅ Tip

Another way: swap first & last with two-pointer method.

---

## 🔹 5. Frequency of Each Element

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        HashMap<Integer,Integer> freq = new HashMap<>();
        for(int num: arr)
            freq.put(num, freq.getOrDefault(num,0) + 1);

        for(int key: freq.keySet())
            System.out.println(key + " → " + freq.get(key));
    }
}
```

### ✅ Input

```
7
1 2 2 3 3 3 4
```

### ✅ Output

```
1 → 1
2 → 2
3 → 3
4 → 1
```

### ✅ Tip

HashMap is best for frequency counting.

---

## 🔹 6. Most Frequent Element

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        HashMap<Integer,Integer> freq = new HashMap<>();
        for(int num : arr)
            freq.put(num, freq.getOrDefault(num,0) + 1);

        int maxCount = 0, most = -1;
        for(int key : freq.keySet())
            if(freq.get(key) > maxCount) {
                maxCount = freq.get(key);
                most = key;
            }

        System.out.println("Most frequent: " + most + " (" + maxCount + " times)");
    }
}
```

### ✅ Input

```
8
4 4 2 1 2 4 3 2
```

### ✅ Output

```
Most frequent: 4 (3 times)
```

### ✅ Tip

Good for MCQ-based logic questions.

---

## 🔹 7. Ascending & Descending Order

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Integer[] arr = new Integer[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        Arrays.sort(arr);
        System.out.println("Ascending: " + Arrays.toString(arr));

        Arrays.sort(arr, Collections.reverseOrder());
        System.out.println("Descending: " + Arrays.toString(arr));
    }
}
```

### ✅ Input

```
5
5 4 3 2 1
```

### ✅ Output

```
Ascending: [1, 2, 3, 4, 5]
Descending: [5, 4, 3, 2, 1]
```

---

## 🔹 8. Sum & Average

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int sum = 0;
        for(int num : arr) sum += num;
        double avg = (double) sum / n;

        System.out.println("Sum = " + sum);
        System.out.println("Average = " + avg);
    }
}
```

### ✅ Input

```
4
2 4 6 8
```

### ✅ Output

```
Sum = 20
Average = 5.0
```

---

## 🔹 9. Remove Duplicates

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Integer[] arr = new Integer[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        LinkedHashSet<Integer> set = new LinkedHashSet<>();
        for(int num : arr) set.add(num);

        System.out.println(Arrays.toString(set.stream().mapToInt(Integer::intValue).toArray()));
    }
}
```

### ✅ Input

```
6
1 2 2 3 4 4
```

### ✅ Output

```
[1, 2, 3, 4]
```

### ✅ Tip

LinkedHashSet keeps original order.

---

## 🔹 10. Repeating & Non-Repeating Elements

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        HashMap<Integer,Integer> freq = new HashMap<>();
        for(int num : arr) freq.put(num, freq.getOrDefault(num,0) + 1);

        System.out.print("Repeating: ");
        for(int key : freq.keySet()) if(freq.get(key) > 1) System.out.print(key + " ");

        System.out.print("\nNon-Repeating: ");
        for(int key : freq.keySet()) if(freq.get(key) == 1) System.out.print(key + " ");
    }
}
```

### ✅ Input

```
7
1 2 2 3 4 4 5
```

### ✅ Output

```
Repeating: 2 4
Non-Repeating: 1 3 5
```

---

## 🔹 11. Median of Array

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        Arrays.sort(arr);

        double median;
        if(n % 2 != 0)
            median = arr[n/2];
        else
            median = (arr[n/2 - 1] + arr[n/2]) / 2.0;

        System.out.println("Median = " + median);
    }
}
```

### ✅ Input

```
5
10 2 38 23 38
```

### ✅ Output

```
Median = 23
```

### ✅ Tip

Median helps avoid average skew.

---

## 🔹 12. Equilibrium Index

```java
import java.util.*;
public class EquilibriumIndexSimple {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int total = 0;
        for(int num : arr) total += num;

        int left = 0;
        boolean found = false;

        for(int i=0;i<n;i++){
            if(left == total - left - arr[i]){
                System.out.println("Equilibrium index: " + i);
                found = true;
                break;
            }
            left += arr[i];
        }

        if(!found) System.out.println("No equilibrium index found");
    }
}
```

### ✅ Input

```
7
-7 1 5 2 -4 3 0
```

### ✅ Output

```
Equilibrium index: 3
```

### ✅ Explanation

Left sum = Right sum at index 3.

---

## 🔹 14. Symmetric Pairs

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Integer[][] arr = new Integer[n][2];
        for(int i=0;i<n;i++){
            arr[i][0] = sc.nextInt();
            arr[i][1] = sc.nextInt();
        }

        for(int i=0;i<n;i++){
            for(int j=i+1;j<n;j++){
                if(arr[i][0] == arr[j][1] && arr[i][1] == arr[j][0]){
                    System.out.println(arr[i][0] + "," + arr[i][1]);
                }
            }
        }
    }
}
```

### ✅ Input

```
4
1 2
3 4
2 1
7 8
```

### ✅ Output

```
1,2
```

---

## 🔹 15. Maximum Sum Subarray (Kadane)

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Integer[] arr = new Integer[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int max = 0;
        int current = 0;
        for(int i=0;i<n;i++){
            current = Math.max(arr[i], current + arr[i]);
            max = Math.max(max, current);
        }

        System.out.println(max);
    }
}
```

### ✅ Input

```
6
-2 1 -3 4 -1 2
```

### ✅ Output

```
5
```

### ✅ Tip

This is the famous Kadane’s algorithm.

---

## 🔹 16. Maximum Product Subarray

```java
import java.util.*;
public class Main {
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for(int i=0;i<n;i++) arr[i] = sc.nextInt();

        int maxProduct = arr[0];
        int minProduct = arr[0];
        int result = arr[0];

        for(int i=1;i<n;i++){
            int a = arr[i];
            int tempMax = Math.max(a, Math.max(maxProduct * a, minProduct * a));
            minProduct = Math.min(a, Math.min(maxProduct * a, minProduct * a));
            maxProduct = tempMax;
            result = Math.max(result, maxProduct);
        }

        System.out.println("Maximum Product Subarray: " + result);
    }
}
```

### ✅ Input

```
6
2 3 -2 4 -1 2
```

### ✅ Output

```
Maximum Product Subarray: 48
```

### ✅ Tip

Track both min & max because negative × negative = positive.

---
## 17.Rotation
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++)
            arr[i] = sc.nextInt();

        int k = sc.nextInt();
        char d = sc.next().charAt(0);  // L or R

        k = k % n; // avoid unnecessary full rotations

        int[] temp = new int[n];

        if (d == 'L' || d == 'l') {
            // LEFT ROTATION: (i - k + n) % n
            for (int i = 0; i < n; i++) {
                int newIndex = (i - k + n) % n;
                temp[newIndex] = arr[i];
            }
        } 
        else if (d == 'R' || d == 'r') {
            // RIGHT ROTATION: (i + k) % n
            for (int i = 0; i < n; i++) {
                int newIndex = (i + k) % n;
                temp[newIndex] = arr[i];
            }
        } 
        else {
            System.out.println("Invalid direction");
            return;
        }

        // Print rotated array
        for (int x : temp) System.out.print(x + " ");
    }
}

```
----
