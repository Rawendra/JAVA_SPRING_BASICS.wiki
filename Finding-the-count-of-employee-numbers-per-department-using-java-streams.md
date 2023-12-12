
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

