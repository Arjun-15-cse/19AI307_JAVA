## Ex.No: 4 AVERAGE OF ARRAY ELEMENTS

### AIM:
To write a Java program that accepts an array of integers from the user and calculates and displays the average of the array elements formatted to two decimal places.

### ALGORITHM:
1. Start the program.
2. Import `java.util.Scanner` and create a `Scanner` object to read from standard input.
3. Read an integer `n` representing the number of elements in the array.
4. Declare an integer array `arr` of size `n` and initialize `sum = 0`.
5. Use a `for` loop from `i = 0` to `i < n` to read each element into `arr[i]` and add it to `sum`.
6. Compute `average = (double) sum / n`.
7. Print the result using `System.out.printf("The average of elements is %.2f", average)`.
8. Close the `Scanner` object.
9. End.

### PROGRAM:
```java
/*
Program to find the average of array elements using Java
*/

// Main.java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        int[] arr = new int[n];
        int sum = 0;

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
            sum = sum + arr[i];
        }

        double average = (double) sum / n;

        System.out.printf("The average of elements is %.2f", average);

        sc.close();
    }
}
```
### output:

<img width="994" height="440" alt="image" src="https://github.com/user-attachments/assets/ed169cdd-b21c-413d-afe9-009e64ed8a45" />


### result:
Thus, the Java program to calculate and display the average of array elements was executed and verified successfully.

