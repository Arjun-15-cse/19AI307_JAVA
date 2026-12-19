## Ex.No: 5 REVERSE A GIVEN STRING

### AIM:
To write a Java program that accepts a string from the user and reverses it using a `for` loop.

### ALGORITHM:
1. Start the program.
2. Import `java.util.Scanner` and create a `Scanner` object to read from standard input.
3. Read a string from the user into a variable `str` using `sc.nextLine()`.
4. Initialize an empty string variable `rev = ""`.
5. Use a `for` loop starting from `i = str.length() - 1` down to `i >= 0`, decrementing `i` each time, and append `str.charAt(i)` to `rev`.
6. Display the reversed string in the format `"Reversed string: " + rev`.
7. Close the `Scanner` object.
8. End.

### PROGRAM:
```java
/*
Program to reverse a given string using Java
*/

// Main.java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str = sc.nextLine();

        String rev = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            rev = rev + str.charAt(i);
        }

        System.out.println("Reversed string: " + rev);

        sc.close();
    }
}
```
### output:

<img width="997" height="272" alt="image" src="https://github.com/user-attachments/assets/98a49d16-5b55-4eef-b44e-99beb4a96c79" />

### result:
Thus, the Java program to reverse a given string was executed and verified successfully.
