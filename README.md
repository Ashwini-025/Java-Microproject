# Distance Addition and Comparison Using Java

## 1. Introduction
This Java program demonstrates the concepts of **classes, objects, constructors, and methods** in Object-Oriented Programming (OOP).

The program accepts two distances in feet and inches from the user, adds the distances, and compares them to identify which distance is longer.

## 2. Objectives
- To understand the concepts of classes and objects in Java.
- To implement constructors for initializing objects.
- To perform addition of two distances.
- To compare two distances.
- To convert inches into feet whenever required.

## 3. Concepts Used
- **Class:** Defines the structure of the `Distance` object.
- **Object:** Represents an individual distance.
- **Constructor:** Initializes feet and inches.
- **Method:** Performs addition, comparison, and display operations.
- **Scanner Class:** Accepts input from the user.

## 4. Java Source Code

Save the following program as `Main.java`.

```java
import java.util.Scanner;

class Distance {
    int feet, inches;

    // Constructor
    Distance(int f, int i) {
        feet = f;
        inches = i;

        feet = feet + inches / 12;
        inches = inches % 12;
    }

    // Addition method
    Distance add(Distance obj) {
        return new Distance(
            feet + obj.feet,
            inches + obj.inches
        );
    }

    // Comparison method
    void compare(Distance obj) {
        int d1 = feet * 12 + inches;
        int d2 = obj.feet * 12 + obj.inches;

        if (d1 > d2)
            System.out.println("First distance is longer.");
        else if (d1 < d2)
            System.out.println("Second distance is longer.");
        else
            System.out.println("Both distances are equal.");
    }

    // Display method
    void display() {
        System.out.println(feet + " feet " + inches + " inches");
    }
}

public class Main {
    public static void main(String args[]) {

        Scanner sc = new Scanner(System.in);

        // First distance input
        System.out.println("Enter first distance:");
        System.out.print("Enter feet: ");
        int f1 = sc.nextInt();

        System.out.print("Enter inches: ");
        int i1 = sc.nextInt();

        // Second distance input
        System.out.println("Enter second distance:");
        System.out.print("Enter feet: ");
        int f2 = sc.nextInt();

        System.out.print("Enter inches: ");
        int i2 = sc.nextInt();

        // Create objects
        Distance d1 = new Distance(f1, i1);
        Distance d2 = new Distance(f2, i2);

        // Addition
        Distance d3 = d1.add(d2);

        System.out.println("\nFirst Distance:");
        d1.display();

        System.out.println("Second Distance:");
        d2.display();

        System.out.println("Addition of Distances:");
        d3.display();

        // Comparison
        System.out.println("Comparison of Distances:");
        d1.compare(d2);

        sc.close();
    }
}
```

## 5. Sample Input

```text
Enter first distance:
Enter feet: 5
Enter inches: 6
Enter second distance:
Enter feet: 3
Enter inches: 7
```

## 6. Sample Output

```text
First Distance:
5 feet 6 inches
Second Distance:
3 feet 7 inches
Addition of Distances:
9 feet 1 inches
Comparison of Distances:
First distance is longer.
```

## 7. Working of the Program

**Step 1:** The user enters two distances in feet and inches.

**Step 2:** Two objects, `d1` and `d2`, are created using the constructor.

**Step 3:** The constructor converts extra inches into feet. Since 12 inches equals 1 foot, the remaining inches are calculated using the modulus operator.

**Step 4:** The `add()` method adds both distances and returns a new `Distance` object.

**Step 5:** The `compare()` method converts both distances into inches and compares them.

**Step 6:** The `display()` method displays the first distance, second distance, and their sum.

## 8. Result

Thus, the Java program to perform addition and comparison of two distances using classes, objects, constructors, and methods was successfully executed and the expected output was obtained.

## 9. Conclusion

This program helps us understand object-oriented programming concepts in Java. It performs addition and comparison of two distances accurately by converting inches into feet whenever necessary.
