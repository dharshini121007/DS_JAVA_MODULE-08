# Ex12 Add Elements from an Array into a TreeSet
## DATE:08/12/2026
## AIM:
To write a Java program that adds elements from an array into a TreeSet and displays the elements in sorted order.
## Algorithm
1. Start the program.
2.Read the elements of an array.
3.Create a TreeSet and add all array elements into it.
4.Display the elements of the TreeSet in sorted order.
5.Stop the program.  

## Program:
```
/*
Program that adds elements from an array into a TreeSet and displays the elements in sorted order.
Developed by: DHARSHINI.M
RegisterNumber:  212225220025
*/
import java.util.*;

class ArrayToTreeSet {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int arr[] = new int[n];

        System.out.println("Enter array elements:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        TreeSet<Integer> set = new TreeSet<>();

        for (int i = 0; i < n; i++) {
            set.add(arr[i]);
        }

        System.out.println("TreeSet elements in sorted order:");
        System.out.println(set);

        sc.close();
    }
}

```

## Output:
<img width="655" height="558" alt="image" src="https://github.com/user-attachments/assets/8c9c9e7b-f24a-4ec7-8434-f7be3bb2464c" />




## Result:
The program successfully adds elements from an array into a TreeSet.
