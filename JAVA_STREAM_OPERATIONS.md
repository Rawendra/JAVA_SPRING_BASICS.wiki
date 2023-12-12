
I have a list of integers and I want to get list of Long from them, using java stream how to write the code
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class ConvertIntegerListToLongList {

    public static void main(String[] args) {
        List<Integer> integerList = Arrays.asList(1, 2, 3, 4, 5);

        // Using Java streams to convert List<Integer> to List<Long>
        List<Long> longList = integerList.stream()
                .map(Integer::longValue)  // Convert each Integer to Long
                .collect(Collectors.toList());

        // Print the resulting List<Long>
        System.out.println(longList);
    }
}

```

Finding the count of employee numbers per department using java streams
```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

class Employee {
    String name;
    int salary;
    String department;

    public Employee(String name, int salary, String department) {
        this.name = name;
        this.salary = salary;
        this.department = department;
    }

    public String getDepartment() {
        return department;
    }
}

public class DepartmentCountExample {

    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
                new Employee("Alice", 50000, "HR"),
                new Employee("Bob", 60000, "IT"),
                new Employee("Charlie", 55000, "HR"),
                new Employee("David", 70000, "IT"),
                new Employee("Eva", 65000, "Finance"),
                new Employee("Frank", 75000, "Finance")
        );

        // Using Java streams to count employees by department
        Map<String, Long> departmentCounts = employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.counting()));

        // Print the department counts
        departmentCounts.forEach((department, count) ->
                System.out.println("Department: " + department + ", Count: " + count));
    }
}
```
for the list of employees we want only the  distinct depts name

```java

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

class Employee {
    String name;
    int salary;
    String department;

    public Employee(String name, int salary, String department) {
        this.name = name;
        this.salary = salary;
        this.department = department;
    }

    public String getDepartment() {
        return department;
    }
}

public class DistinctDepartmentsExample {

    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
                new Employee("Alice", 50000, "HR"),
                new Employee("Bob", 60000, "IT"),
                new Employee("Charlie", 55000, "HR"),
                new Employee("David", 70000, "IT"),
                new Employee("Eva", 65000, "Finance"),
                new Employee("Frank", 75000, "Finance")
        );

        // Using Java streams to get distinct department names
        List<String> distinctDepartments = employees.stream()
                .map(Employee::getDepartment)  // Extract department names
                .distinct()  // Get distinct department names
                .collect(Collectors.toList());

        // Print the distinct department names
        System.out.println(distinctDepartments);
    }
}

```



