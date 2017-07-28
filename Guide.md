# Plain-text Table Formatter Guide

## The concept behind

The concept behind the desing is to allow a fluent way to present any table-like data in plain text. To achieve flexibility while keeping simplicity, the formatting process is divided into several steps:

1. **Data extract**: the cell value is extracted from the input record (which may be any Java class). This is the only step depends on your business data structure.
2. **Data conversion**: Then convert this value to string while applying type specific formatting on it.
3. **Cell content formatting**: Decorate the converted value to match the column requirements.
4. **Table build:** build up the table from the cell contents and the border rules.

These four steps are independent and may be configured independently. You may use the default formatting of your numeric data, but apply special cell content formatting.

Lets see it in work with a simple example. 

> The whole example is available on [github](https://github.com/balage1551/plain-text-table/tree/master/ptt-tester/src/main/java/hu/vissy/texttable/wiki/guide).

We have a business class called Foo1:

```java
public class Foo1 {
    private int bar;

    public Foo1(int bar) {
        super();
        this.bar = bar;
    }

    public int getBar() {
        return bar;
    }
}
```

Let's configure a simple column:

```java
 TableFormatter<Foo1> formatter = new TableFormatter.Builder<Foo1>()
         .withColumn(new ColumnDefinition.StatelessBuilder<Foo1, Integer>()
                .withTitle("bar")
                .withDataExtractor(foo -> foo.getBar())
                .withDataConverter(NumberDataConverter.defaultIntegerFormatter())
                .withCellContentFormatter(CellContentFormatter.rightAlignedCell())
                .build())
         .build();
```

Finally we create and print one object:

```java
List<Foo1> data = new ArrayList<>();
data.add(new Foo1(1));

System.out.println(formatter.apply(data));
```

The result will be something like this:

```
+-----+
| bar |
+-----+
|   1 |
+-----+
```

Let's have a look under the hood. 

| Step                      | Description                              | Input         | Output              |
| ------------------------- | ---------------------------------------- | ------------- | ------------------- |
| 1. Data extractor         | The data extractor extracts the value bar of the object and returns it as an Integer. | Foo1          | Integer(1)          |
| 2. Data converter         | The data converter takes the extracted value and formats it into a String. The default formatter we use simply converts the value into a string. | Integer(1)    | String("1")         |
| 3. Cell content formatter | The algorithm previously calculated, that the width of the column should be 3, because the title of the column. The cell content formatter takes the String "1" and right align it, padding to the length of 3. (We indicating the spaces as dots for presentation only.) | String("1")   | String("..1")       |
| 4. Table formatter        | The border and padding is added to the cell value according the default border settings. | String("..1") | String("\|...1.\|") |

To read more about the above steps, follow the links below:

- [Data extractor](DataExtractor)
- [Cell formatter](CellFormatter)
- [Broder formatter](BorderFormatter)
- [Data converter](DataConverter)


