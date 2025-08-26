# Java Type Casting Example

This project demonstrates *implicit type casting* (also known as type widening) in Java.  
In this example, an integer value is automatically converted into a double value without explicit casting.

---

## 📌 Program Explanation

The program:
- Declares an integer variable number1.
- Converts it implicitly into a double (number2).
- Prints both integer and double values.

### Code Snippet
```java
class Main {
    public static void main(String[] args) {
        int number1 = 5;
        double number2 = number1; // Implicit casting from int to double

        System.out.println("Integer value: " + number1);
        System.out.println("Double value: " + number2);
    }
}