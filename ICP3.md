### ``Name : Neeraj Padarthi``
### ``Class ID: 22``
### ``ICP : 3``

## Matrix Multiplication in Map Reduce

## Map Code

* The whole program of matrix multiplication is divided into map and reduce phase.
* In map phase we will take 2 matrices that need to be multiplied.
* Figure out which variable needs to be multiplied with what in number according to that row column formula of matrix multiplication.
* Keep these numbers ready and pass it to the reduce phase

![](https://github.com/neerajpadarthi/Big-Data-Programming/blob/master/ICP3/Documentation/map.png)

## Reduce Code

* Reduce will take in the list of numbers that need to be multiplied and added to get the result of i * k matrix.
* Reduce phase will do the computation and result will be the matrix multiplication result

![](https://github.com/neerajpadarthi/Big-Data-Programming/blob/master/ICP3/Documentation/reducer.png)

## Main

* This main method will call the mp and reduce phase function calls as shown below

![](https://github.com/neerajpadarthi/Big-Data-Programming/blob/master/ICP3/Documentation/main.png)

## Input

![](https://github.com/neerajpadarthi/Big-Data-Programming/blob/master/ICP3/Documentation/input.png)

## Output

![](https://github.com/neerajpadarthi/Big-Data-Programming/blob/master/ICP3/Documentation/output.png)