https://www.bigocheatsheet.com/

Big O Describes performance or complexity of an algorithm in the worst case. Relation between 
size of input data and amount of operation for an algorithm.

### Complexities:
- **O(1)** describes an algorithm that will always execute in the same time 
(or space) regardless of the size of the input data set. (map)
  
- **O(N)** describes an algorithm which performance will grow linearly and in direct 
proportion to the size of the input data set. (loop)

- **O(N^2)** represents an algorithm whose performance is directly proportional to the 
square of the size of the input data set. This is common with algorithms that involve 
nested iterations over the data set. Deeper nested iterations will result in O(N^3), O(N^4) etc.
  
- **O(2^N)** exponential, usually recursive algorithm whose size **growth doubles with 
each addition to the input data set**.

- **O(log N)** doubling the size of the input data set has little effect on its growth as after a single
iteration of the algorithm the data set will be halved and therefore on a par with an input 
data set half the size. This makes algorithms like binary search extremely efficient when 
dealing with large data sets.

- **O(N * Log N)** describes an algorithm that contains O(N log N) nested in O(N) loop.

- **O(N!)** permutations algorithms.
