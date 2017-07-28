# A simple CSV exporter

This example demonstrates how to bend the output for your need.

The data will be printed as a CSV. (Note, that although the example is complete, it doesn't offer a whole scale CSV export facility.)

> The whole example is available in the [GitHub repository](https://github.com/balage1551/plain-text-table/tree/master/ptt-tester/src/main/java/hu/vissy/texttable/wiki/csv).

### The input

For demonstration, the input will contain a string, a date/time, an integer and a double field:

```java
private static class Data {
        private String string;
        private LocalDateTime dateTime;
        private int anInteger;
        private double aDouble;

        public Data(String string, LocalDateTime dateTime, int anInteger, double aDouble) {
            super();
            this.string = string;
            this.dateTime = dateTime;
            this.anInteger = anInteger;
            this.aDouble = aDouble;
        }

        public String getString() {
            return string;
        }

        public LocalDateTime getDateTime() {
            return dateTime;
        }

        public int getInteger() {
            return anInteger;
        }

        public double getDouble() {
            return aDouble;
        }
    }
```

### Data converters

We will need some data converters to match the CSV format.

The string converter should escape the double quotes (`"`) character and wrap the string by double quotes, too.

```java
private static class CsvStringDataConverter<T> implements DataConverter<T> {

       @Override
       public String convert(T d) {
           return d == null ? null : 
                  "\"" + d.toString().replaceAll(Pattern.quote("\""), "\"\"") + "\"";
    }
}
```

Also, we create the corresponding data converters for numeric values:

```java
NumberFormat csvDoubleFormatter = NumberFormat.getInstance();
csvDoubleFormatter.setGroupingUsed(false);
csvDoubleFormatter.setRoundingMode(RoundingMode.HALF_UP);
NumberDataConverter<Double> csvDoubleConverter = 
        new NumberDataConverter<>(csvDoubleFormatter);

NumberFormat csvIntegerFormatter = NumberFormat.getInstance();
csvIntegerFormatter.setMaximumFractionDigits(0);
csvIntegerFormatter.setMinimumFractionDigits(0);
csvIntegerFormatter.setGroupingUsed(false);
csvIntegerFormatter.setRoundingMode(RoundingMode.UNNECESSARY);
NumberDataConverter<Integer> csvIntegerConverter = 
        new NumberDataConverter<>(csvIntegerFormatter);
```

Finally, for simplicity, we use ISO date/time format:

```java
DataConverter<LocalDateTime> csvDateTimeDataConverter = 
        (s) -> s == null ? null : s.toString().replaceAll("T", " ");
```

### The cell formatter

Although it is not strictly required, we will create a very special cell formatter, which eliminates unimportant spaces (CSV fields doesn't have to have the same with so no padding is required):

```java
CellContentFormatter csvCellContentFormatter = new CellContentFormatter.Builder()
    .withEllipsesDecorator(
              new EllipsisDecorator.Builder().withEllipsisSign("").build())
    .withCellAlignment(new CellAlignment() {
          @Override
           public String align(String data, int width) {
               return data;
           }
    })
    .build();
```

### The table configuration

Finally, we assemble the whole configuration.

```java
TableFormatter<Data> formatter = new TableFormatter.Builder<Data>()
        .withHeaderConverter(new CsvStringDataConverter<String>())
        .withBorderFormatter(new BorderFormatter.Builder(DefaultFormatters.EMPTY)
                .withUniformRow(new RowSpec('\0', CSV_DELIMITER, '\0'))
                .withDrawVerticalSeparator(true)
                .build())
        .withColumn(new ColumnDefinition.StatelessBuilder<Data, String>()
                .withTitle("Name")
                .withCellContentFormatter(csvCellContentFormatter)
                .withDataConverter(new CsvStringDataConverter<>())
                .withDataExtractor(d -> d.getString())
                .build())
        .withColumn(new ColumnDefinition.StatelessBuilder<Data, LocalDateTime>()
                .withTitle("Date")
                .withCellContentFormatter(csvCellContentFormatter)
                .withDataConverter(csvDateTimeDataConverter)
                .withDataExtractor(d -> d.getDateTime())
                .build())
        .withColumn(new ColumnDefinition.StatelessBuilder<Data, Integer>()
                .withTitle("Integer")
                .withCellContentFormatter(csvCellContentFormatter)
                .withDataConverter(csvIntegerConverter)
                .withDataExtractor(d -> d.getInteger())
                .build())
        .withColumn(new ColumnDefinition.StatelessBuilder<Data, Double>()
                .withTitle("Double")
                .withCellContentFormatter(csvCellContentFormatter)
                .withDataConverter(csvDoubleConverter)
                .withDataExtractor(d -> d.getDouble())
                .build())
        .build();
```

This is rather straighforward. The only part to notice, how we define the border formatter to add the cell delimiter and use no other decorations.

### Testing the result

To test the formatter, we create some test data records:

```java
List<Data> data = new ArrayList<>();
data.add(new Data("alma", LocalDateTime.now(), 42, Math.PI));
data.add(new Data(null, null, 7000, 2d / 3));
data.add(new Data("banana \"juice\"", LocalDateTime.now().minus(100, ChronoUnit.HOURS),
        -42, 5d));
```

Finally applying the formatter on it:

```java
System.out.println(formatter.apply(data));
```

The result should look like this:

```
"Name";"Date";"Integer";"Double"
"alma";2017-07-27 11:51:52.190;42;3,142
;;7000;0,667
"banana ""juice""";2017-07-23 07:51:52.194;-42;5
```

(*Note: The numeric decimal mark may vary based on your locale. Also, the delimiter could be overridden by altering the `CSV_DELIMITER` constant.)*

