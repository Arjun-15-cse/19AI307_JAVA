## Ex.No: 2 PIRATE CODE LOCK

### AIM:
To write a Java program that checks a numeric code lock using conditional statements to determine whether the code is weak, strong, or denied based on even/odd checks and value ranges.

### ALGORITHM:
1. Start the program.
2. Import `java.util.Scanner` and create a `Scanner` object to read from standard input.
3. Declare an integer variable `code` and read its value from the user.
4. Check if `code % 2 == 0` (even):
   - If `code < 100`, print `"Weak Code"`.
   - Else if `code >= 100 && code <= 999`, print `"Strong Code"`.
   - Else, print `"Access Denied"`.
5. Otherwise (if `code` is odd), print `"Access Denied"`.
6. End.

### PROGRAM:
```java
/*
Program to implement Pirate Code Lock using Java
*/

// PirateCodeLock.java
import java.util.Scanner;

public class PirateCodeLock {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int code = sc.nextInt();

        if (code % 2 == 0) {
            if (code < 100) {
                System.out.println("Weak Code");
            } else if (code >= 100 && code <= 999) {
                System.out.println("Strong Code");
            } else {
                System.out.println("Access Denied");
            }
        } else {
            System.out.println("Access Denied");
        }
    }
}
```
## output:

| | Input | Expected | Got | |
| :-: | :-: | :--- | :--- | :-: |
| ✅ | 42 | Weak Code | Weak Code | ✅ |
| ✅ | 500 | Strong Code | Strong Code | ✅ |
| ✅ | 123 | Access Denied | Access Denied | ✅ |
| ✅ | 1000 | Access Denied | Access Denied | ✅ |

Passed all tests! ✅  
**Correct**


## result:
Thus, the Java program to validate the pirate ship code lock using nested conditional statements was executed and verified successfully.
