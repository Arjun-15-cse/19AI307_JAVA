## Ex.No: 3 FACTORIAL OF A NUMBER

### AIM:
To write a Java program that accepts a non-negative integer from the user and calculates and displays its factorial using a `for` loop.

### ALGORITHM:
1. Start the program.
2. Import `java.util.Scanner` and create a `Scanner` object to read from standard input.
3. Declare an integer variable `n` and read its value from the user.
4. Initialize a `long` variable `fact = 1` (this also handles the case when `n = 0`, since `0! = 1`).
5. Use a `for` loop from `i = 1` to `i <= n` and update `fact = fact * i` in each iteration.
6. Display the result in the format `"Factorial of " + n + " is: " + fact`.
7. Close the `Scanner` object.
8. End.

### PROGRAM:
```java
/*
Program to find the factorial of a non-negative integer using Java
*/

// Main.java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        long fact = 1;

        for (int i = 1; i <= n; i++) {
            fact = fact * i;
        }

        System.out.println("Factorial of " + n + " is: " + fact);

        sc.close();
    }
}
```
### output:

<img width="987" height="267" alt="image" src="https://github.com/user-attachments/assets/d1b80bb9-399b-499a-bfb4-4800e90c2877" />

### result:
Thus, the Java program to calculate and display the factorial of a non-negative integer using a for loop was executed and verified successfully.
