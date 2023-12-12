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