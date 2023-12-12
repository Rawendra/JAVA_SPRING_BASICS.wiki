Lets say I have a list of employee and each employee has a department  as String and name as String attribute, If i want a employee from each department whose name alphabetically comes first

```java
import java.util.*;
import java.util.stream.Collectors;

class Employee {
    private String name;
    private String department;

    public Employee(String name, String department) {
        this.name = name;
        this.department = department;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    @Override
    public String toString() {
        return "Employee{" +
                "name='" + name + '\'' +
                ", department='" + department + '\'' +
                '}';
    }
}

public class AlphabeticallyFirstEmployeeInEachDepartment {
    public static void main(String[] args) {
        // Create a list of employees
        List<Employee> employees = Arrays.asList(
                new Employee("Alice", "HR"),
                new Employee("Bob", "IT"),
                new Employee("Charlie", "HR"),
                new Employee("David", "IT"),
                new Employee("Eva", "Finance"),
                new Employee("Frank", "Finance")
        );

        // Find the employee with the alphabetically earliest name in each department
        Map<String, Employee> firstEmployeeByDepartment = employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.collectingAndThen(
                        Collectors.minBy(Comparator.comparing(Employee::getName)),
                        Optional::get
                )));

        // Print the result
        firstEmployeeByDepartment.values().forEach(System.out::println);
    }
}
```