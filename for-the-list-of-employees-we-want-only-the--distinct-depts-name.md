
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



