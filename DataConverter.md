# The data converter

The purpose of the data converter is to convert any type of extracted values into string formatted. 

Any implementation should implement the `DataConverter<T>` functional interface class, where `T` stands for the data it converts. 

## The built-in implementations

There are several built in converters are available for the most common data types. 

### Trivial converter

The trivial implementation for the converter is for quick prototyping, It accepts any data types and returns `null` for null values and uses the `toString()` method of the object to convert it to string. *This is the default converter.*

Because the TrivialDataConverter accepts any object type, it can process mixed input.

```java
  TableFormatter<Object> formatter = new TableFormatter.Builder<>()
                .withColumn(new ColumnDefinition.StatelessBuilder<>()
                        .withTitle("double")
                        .withDataExtractor(d -> d)
                        .build())
                .build();

        List<Object> data = new ArrayList<>(Arrays.asList(new Object[] 
                { "apple", Math.PI, new int[] { 1, 2, 3 }, Collections.singleton("item") }));

        System.out.println(formatter.apply(data));
```

The result:

```
+-------------------+
| double            |
+-------------------+
| apple             |
| 3.141592653589793 |
| [I@7ef20235       |
| [item]            |
+-------------------+
```

### The string converter

The string converter is a simple implementation for strings. It is an identity converter, returning the input as is.

### The number converter

The number converter accepts any Number objects, including floating point and integer values. It uses the implementations of the `java.text.NumberFormat` class for formatting the input. For convenient use there are static factory methods for `Double,` `Integer` and `Long` data types with default settings:

| Method                    | Accepts | Formatting                               |
| ------------------------- | ------- | ---------------------------------------- |
| `defaultDoubleFormatter`  | Double  | Exactly 2 fractional digits, rounds half up, no grouping |
| `defaultIntegerFormatter` | Integer | No fractional digits, thousand grouping used |
| `defaultLongFormatter`    | Long    | No fractional digits, thousand grouping used |

*Note: the characters used for decimal digits and grouping is Locale dependent.*

Here is an example for default number converters:

```java
public class NumberExample {

    private static class Data {
        Double aDouble;
        Integer anInteger;
        Long aLong;

        public Data(Double aDouble, Integer anInteger, Long aLong) {
            super();
            this.aDouble = aDouble;
            this.anInteger = anInteger;
            this.aLong = aLong;
        }

        public Double getDouble() {
            return aDouble;
        }

        public Integer getInteger() {
            return anInteger;
        }

        public Long getLong() {
            return aLong;
        }
    }

    public static void main(String[] args) {
        TableFormatter<Data> formatter = new TableFormatter.Builder<Data>()
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, Double>()
                        .withTitle("double")
                        .withDataConverter(NumberDataConverter.defaultDoubleFormatter())
                        .withDataExtractor(d -> d.getDouble())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, Integer>()
                        .withTitle("int")
                        .withDataConverter(NumberDataConverter.defaultIntegerFormatter())
                        .withDataExtractor(d -> d.getInteger())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, Long>()
                        .withTitle("long")
                        .withDataConverter(NumberDataConverter.defaultLongFormatter())
                        .withDataExtractor(d -> d.getLong())
                        .build())
                .build();

        List<Data> data = Collections.singletonList(new Data(Math.PI, 1551, 123456789l));

        System.out.println(formatter.apply(data));
    }

}
```

And the output will be:

```
+--------+-------+-------------+
| double | int   | long        |
+--------+-------+-------------+
| 3,14   | 1 551 | 123 456 789 |
+--------+-------+-------------+
```

If you wish to use your own formatting, you have to instantiate the `NumberDataConverter` with your own formatter.

```java
    NumberFormat numberFormatter = NumberFormat.getInstance(Locale.US);
        numberFormatter.setMaximumFractionDigits(5);
        numberFormatter.setMinimumFractionDigits(2);
        numberFormatter.setGroupingUsed(true);
        numberFormatter.setRoundingMode(RoundingMode.FLOOR);

        TableFormatter<Double> formatter = new TableFormatter.Builder<Double>()
                .withColumn(new ColumnDefinition.StatelessBuilder<Double, Double>()
                        .withTitle("double")
                        .withDataConverter(new NumberDataConverter<>(numberFormatter))
                        .withDataExtractor(d -> d)
                        .build())
                .build();

        List<Double> data = new ArrayList<>(Arrays.asList(
                new Double[] { Math.PI, -2.5d, 1234567d }));

        System.out.println(formatter.apply(data));
```

And the output for it will be:

```
+--------------+
| double       |
+--------------+
| 3.14159      |
| -2.50        |
| 1,234,567.00 |
+--------------+
```

### Boolean converter

The boolean converter converts logical values into strings. The default implementation simply returns the boolean value as string (`true` and `false`), but you can define unique values for true and false.

```java
TableFormatter<Boolean> formatter = new TableFormatter.Builder<Boolean>()
                .withColumn(new ColumnDefinition.StatelessBuilder<Boolean, Boolean>()
                        .withTitle("Test results")
                        .withDataConverter(new BooleanDataConverter("passed", "failed"))
                        .withDataExtractor(d -> d)
                        .build())
                .build();

        List<Boolean> data = new ArrayList<>(Arrays.asList(
                new Boolean[] { true, true, false, true }));

        System.out.println(formatter.apply(data));
```

And the output is:

```
+--------------+
| Test results |
+--------------+
| passed       |
| passed       |
| failed       |
| passed       |
+--------------+
```

### Date and time data converters

There are converters for the new `LocalDate`, `LocalTime` and `LocalDateTime` java classes. They uses the `java.time.format.DateTimeFormatter` for formatting dates and times. The default formatting used by these converters are the ISO ones, but you can add any date/time formatter to them.

```java
public class DateTimeExample {

    private static class Data {
        LocalDate date;
        LocalTime time;
        LocalDateTime dateTime;

        public Data(LocalDate date, LocalTime time, LocalDateTime dateTime) {
            super();
            this.date = date;
            this.time = time;
            this.dateTime = dateTime;
        }

        public LocalDate getDate() {
            return date;
        }

        public LocalTime getTime() {
            return time;
        }

        public LocalDateTime getDateTime() {
            return dateTime;
        }
    }

    public static void main(String[] args) {
        TableFormatter<Data> formatter = new TableFormatter.Builder<Data>()
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalDate>()
                        .withTitle("date (ISO)")
                        .withDataConverter(new DateDataConverter())
                        .withDataExtractor(d -> d.getDate())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalTime>()
                        .withTitle("time (ISO)")
                        .withDataConverter(new TimeDataConverter())
                        .withDataExtractor(d -> d.getTime())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalDateTime>()
                        .withTitle("date/time (ISO)")
                        .withDataConverter(new DateTimeDataConverter())
                        .withDataExtractor(d -> d.getDateTime())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalDate>()
                        .withTitle("date (custom)")
                        .withDataConverter(new DateDataConverter(
                              DateTimeFormatter.ofPattern("dd-MMM-yy", Locale.UK)))
                        .withDataExtractor(d -> d.getDate())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalTime>()
                        .withTitle("time (custom)")
                        .withDataConverter(new TimeDataConverter(
                                DateTimeFormatter.ofPattern("hh:mm a", Locale.UK)))
                        .withDataExtractor(d -> d.getTime())
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalDateTime>()
                        .withTitle("date/time (custom)")
                        .withDataConverter(new DateTimeDataConverter(
                              DateTimeFormatter.ofPattern("dd LLLLL HH:mm (EEE)", Locale.UK)))
                        .withDataExtractor(d -> d.getDateTime())
                        .build())
                .build();

        List<Data> data = Collections.singletonList(
                  new Data(LocalDate.now(), LocalTime.now(), LocalDateTime.now()));

        System.out.println(formatter.apply(data));
    }

}
```

The output is

```
+------------+-------------+------------------------+-----------+----------+-----------------+
| date (ISO) | time (ISO)  | date/time (ISO)        | date (c)  | time (c) | date/time (c)   |
+------------+-------------+------------------------+-----------+----------+-----------------+
| 2017-07-03 | 12:00:03.14 | 2017-07-03T12:00:03.14 | 03-Jul-17 | 12:00 PM | 184 12:00 (Mon) |
+------------+-------------+------------------------+-----------+----------+-----------------+
```

### The duration converter

Duration is a special type of time when elapsed time is displayed. Although it looks like normal time, it has some special behaviour, such as no upper bound for the highest component. (While writing a time 45:32:22 is invalid and would throw an exception when calling a DateTimeFormatter with it, as a duration, it is completly valid.) 

In contrast with date/time, Java 8 doesn't offer standard solution for formatting durations. In the near future the PTT library will provide a complete solution for converting durations, but as for the current version, a very simple implementation is available. The `SimpleDurationDataConverter` displays duration as hour:minute:second where hour could be any big a number.

```java
 TableFormatter<Duration> formatter = new TableFormatter.Builder<Duration>()
                .withColumn(new ColumnDefinition.StatelessBuilder<Duration, Duration>()
                        .withTitle("Duration")
                        .withDataConverter(new SimpleDurationDataConverter())
                        .withDataExtractor(d -> d)
                        .build())
                .build();

        List<Duration> data = new ArrayList<>(Arrays.asList(
                new Duration[] { Duration.ZERO, Duration.of(12, ChronoUnit.HOURS),
                         Duration.of(1000000, ChronoUnit.SECONDS) }));

        System.out.println(formatter.apply(data));
```

And the output will be:

```
+-----------+
| Duration  |
+-----------+
| 0:00:00   |
| 12:00:00  |
| 277:46:40 |
+-----------+
```

## Custom data converters

When the built-in converters can't fit to our business need, a custom converter can be created by implementing the `DataConverter<T>` interface. 

The interface is a functional interface, therefore when there is no custom parameter and no state of your converter, you can directly pass a lambda expression for the `withDataConverter` function.

In the following example, there is a collection type column and we would like to list the contents, separated by semicolons and sorted.

```java
TableFormatter<List<Integer>> formatter = new TableFormatter.Builder<List<Integer>>()
       .withColumn(new ColumnDefinition.StatelessBuilder<List<Integer>, List<Integer>>()
                   .withTitle("List")
                .withDataConverter((c) -> c == null ? null : 
                        c.stream().sorted().map(i -> "" + i).collect(Collectors.joining("; ")))
                .withDataExtractor(d -> d)
            .build())
        .build();

List<List<Integer>> data = Collections.singletonList(new ArrayList<>(
        Arrays.asList(new Integer[] { 42, 1, 1551, -2 })));

System.out.println(formatter.apply(data));
```

And the output it produce:

```
+-----------------+
| List            |
+-----------------+
| -2; 1; 42; 1551 |
+-----------------+
```

