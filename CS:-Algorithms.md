### Sort algorithms (most popular)
**Quicksort** [O(n log(n)) Θ(n log(n)) O(n^2)] \
https://www.programiz.com/dsa/quick-sort

1) Peek a pivot (usually last elem in array).
2) Go through array and compare every element in it with pivot.
3) Pick first bigger element and remember it position (pointer).
4) Keep going.
5) If element is bigger - do nothing.
6) If element is smaller - swap it with the pointer.
7) Pick next pointer.
8) If last element - swap pivot with the pointer.
9) Recursively repeat on right and left sub-arrays.

**Bubble sort** [O(n) Θ(n^2) O(n^2)]
1) Go from the beginning of array 
2) Compare two elements
3) Swap them if needed
4) Go on
5) At the end of iteration the largest element will be on the right
6) Repeat

**Merge sort** [O(n log(n)) Θ(n log(n)) O(n log(n))]
- Divide array on half.
- Repeat recursively.
- Compare items.
- Rearrange them in right order.
- Return subarray.
- Compare two subarrays and rearrange them in right order.
- Return subarray.

### Search
**Binary search [O(log N)]** is a technique used to search sorted data sets. It works by selecting the middle element of 
the data set, essentially the median, and compares it against a target value. If the values match it 
will return success. If the target value is higher than the value of the probe element it will take the 
upper half of the data set and perform the same operation against it. Likewise, if the target value is 
lower than the value of the probe element it will perform the operation against the lower half. It will 
continue to halve the data set with each iteration until the value has been found or until 
it can no longer split the data set.

A binary search only touches a small number of elements. If there's a billion 
elements, the binary search only touches ~30 of them. A quicksort touches every 
single element, a small number of times. If there's a billion elements, 
the quick sort touches all of them, about 30 times: about 30 billion touches total.