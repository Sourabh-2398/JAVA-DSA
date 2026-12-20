# Java DSA: Arrays

Beginner array problems in Java, each in its own file with a `main` method you can run.

## How to run

Open the folder in IntelliJ or Eclipse and run any file, or use the command line:

```bash
javac -d out src/array/*.java
java -cp out array.PairSum
```

Most programs read input from the keyboard (`Scanner`), so type the numbers when the program waits.

## Problems

### `src/array/`: brute-force first attempts

| File | Problem |
|---|---|
| `LinearSearch.java` | Find the index of an element |
| `ReturnArraySum.java` | Sum of all elements |
| `LargestOfNumbers.java` | Largest element |
| `SecondLargest.java` | Second largest element |
| `SwapAlternate.java` | Swap every pair of neighbours |
| `ArrangeNumbers.java` | Fill 1..n as odd numbers from the left, even numbers from the right (1 3 5 6 4 2) |
| `FindUnique.java` | Element that appears once when all others appear twice |
| `FindDuplicate.java` | The one element that appears twice |
| `RemoveDuplicates.java` | Remove duplicates from an array |
| `ArrayIntersection.java`, `Intersection.java` | Common elements of two arrays |
| `PairSum.java` | Count pairs that add up to x |
| `TripletSum.java` | Count triplets that add up to x |
| `Sort01.java` | Sort an array of 0s and 1s |
| `Sort012.java` | Sort an array of 0s, 1s and 2s (Dutch national flag) |
| `PushZerosEnd.java` | Move all zeros to the end |
| `RotateArray.java` | Rotate an array by d positions |
| `CheckRotation.java` | Find how many times a sorted array was rotated |
| `SumOfTwoArrays.java` | Add two numbers stored digit by digit in arrays |
| `EquilibriumIndex.java` | Index where left sum equals right sum |

### `src/array_optimal/`: faster versions

| File | Improvement |
|---|---|
| `FindUnique.java` | Sort, then compare neighbours: O(n log n) instead of O(n²) |
| `FindDuplicate.java` | Sort, then compare neighbours: O(n log n) instead of O(n²) |
| `PairSum.java` | Sort + two pointers instead of nested loops |

**Exercise:** solve a problem in `array/` first, then compare it with the version in `array_optimal/` and write down the time complexity of both. Bonus: solve `FindUnique` in O(n) time and O(1) space using XOR.
