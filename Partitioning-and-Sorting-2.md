lets say employee have salary as int and dept as string, and i have a list of employees. for this scenario, I want to find the list of employees names and their salary, if they have highest salary in their respective department

```java
import java.util.*;
import java.util.stream.Collectors;

class Employee {
    private String name;
    private int salary;
    private String department;

    public Employee(String name, int salary, String department) {
        this.name = name;
        this.salary = salary;
        this.department = department;
    }

    public String getName() {
        return name;
    }

    public int getSalary() {
        return salary;
    }

    public String getDepartment() {
        return department;
    }

    @Override
    public String toString() {
        return "Employee{" +
                "name='" + name + '\'' +
                ", salary=" + salary +
                ", department='" + department + '\'' +
                '}';
    }
}

public class HighestSalaryInEachDepartment {
    public static void main(String[] args) {
        // Create a list of employees
        List<Employee> employees = Arrays.asList(
                new Employee("Alice", 50000, "HR"),
                new Employee("Bob", 60000, "IT"),
                new Employee("Charlie", 55000, "HR"),
                new Employee("David", 70000, "IT"),
                new Employee("Eva", 65000, "Finance"),
                new Employee("Frank", 75000, "Finance")
        );

        // Find the employee with the highest salary in each department
        Map<String, Employee> highestSalaryByDepartment = employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.collectingAndThen(
                        Collectors.maxBy(Comparator.comparingInt(Employee::getSalary)),
                        Optional::get
                )));

        // Extract names and salaries of employees with the highest salary in each department
        List<String> result = highestSalaryByDepartment.values().stream()
                .map(employee -> employee.getName() + " - " + employee.getSalary())
                .collect(Collectors.toList());

        // Print the result
        result.forEach(System.out::println);
    }
}


```