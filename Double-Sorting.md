lets say i have a list of employees and I want to sort based on age and name, can you show an example



```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

class Employee {
    private String name;
    private int age;

    public Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    @Override
    public String toString() {
        return "Employee{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}

public class EmployeeSortingExample {
    public static void main(String[] args) {
        // Create a list of employees
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("Alice", 30));
        employees.add(new Employee("Bob", 25));
        employees.add(new Employee("Charlie", 35));
        employees.add(new Employee("David", 28));

        // Sort the list based on age and then name
        Collections.sort(employees, Comparator.comparingInt(Employee::getAge).thenComparing(Employee::getName));

        // Print the sorted list
        for (Employee employee : employees) {
            System.out.println(employee);
        }
    }
}

```