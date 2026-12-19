## Ex.No: 1 ARITHMETIC OPERATIONS

### AIM:
To write a Java program that accepts two integer numbers from the user and demonstrates addition, subtraction, multiplication, division, and modulus operations.

### ALGORITHM:
1. Start the program.
2. Import `java.util.Scanner` and create a `Scanner` object to read from standard input.
3. Declare two integer variables, `num1` and `num2`, and read their values from the user.
4. Compute `sum = num1 + num2`, `difference = num1 - num2`, `product = num1 * num2`, `quotient = num1 / num2`, and `remainder = num1 % num2`.
5. Display each computed value on a separate line with its corresponding label.
6. Close the `Scanner` object.
7. End.

### PROGRAM:
```java
/*
Program to demonstrate arithmetic operators using Java
Developed by: ARJUN K . A.
RegisterNumber:
*/

// ArithmeticOperations.java
import java.util.Scanner;

public class ArithmeticOperations {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int num1 = sc.nextInt();
        int num2 = sc.nextInt();

        int sum = num1 + num2;
        int difference = num1 - num2;
        int product = num1 * num2;
        int quotient = num1 / num2;
        int remainder = num1 % num2;

        System.out.println("Sum = " + sum);
        System.out.println("Difference = " + difference);
        System.out.println("Product = " + product);
        System.out.println("Quotient = " + quotient);
        System.out.println("Remainder = " + remainder);

        sc.close();
    }
}
```
## output:

<img width="986" height="222" alt="Screenshot 2026-12-19 111422" src="https://github.com/user-attachments/assets/e2f72ac1-bc7b-486a-8bea-20d827ad7c4c" />

## result:
Thus, the Java program to perform arithmetic operations on two integers was executed and verified successfully.
