# The cell content formatter

The cell content formatter (or simply cell formatter) is responsible to format the cell content to the appropriate width. To achive it, 

1. If the value is null, the formatter replaces it with the string for null values.
2. Tests the length of the value against the width requirement. 
3. If the value is longer than the requirement, it shortens the value through the elipsis decorator. After this conversion the value will be not longer than the reqirement. (It may still be shorter.)
4. If the length of the value is less than the width of the column, it pads the value according the cell alignment.

The cell content formatter also may restrict the minimal, maximal width of the column. Without this constraints, the width of the column will be as high as needed to fit all column data (including header and aggregate value) in.

## The elipsis decorator

When the value produces by the [data converter](DataConverter) is longer than the width of the column, it has to be shorten and decorated indicating the fact that not all the value is displayed. This is done by the `ElipsisDecorator`. The decorator can be customized through its Builder. 

The `keptPart` parameter selects which part of the value is kept: The start of it, the end of it, or the middle of it (In the fillowing examples, the required column width is 8, the input value is `"abcdefghij"` and the elipsis is tripple dots (`"..."`))

| keptPart | shortening algorithm                     | example    |
| -------- | ---------------------------------------- | ---------- |
| START    | The start of the string is kept and the elipsis is added to the end of the string. | `abcde...` |
| CENTER   | The middle of the string is kept (leaving out close to same characters from the start and from the end) and elipsis is added to both before and after. | `...ef...` |
| END      | The end of the string is kept and the elipsis is added in front of it. | `...fghij` |

With the `trimToWord` flag the shortening could be altered not to include only part of a word. The shortened and decorated value may be shorter than the requirement. (In the fillowing examples, the required column width is 8 and the elipsis is tripple dots (`"..."`))

| input         | keptPart | result     | remark                                   |
| ------------- | -------- | ---------- | ---------------------------------------- |
| `ab cd ef gh` | START    | `ab cd...` | The natural shortening fits to a word end, no additional shortening is done. |
| `ab cdefg hi` | START    | `ab...`    | The second word doesn't fit, left it out altogether. |
| `abcdefghij`  | START    | `abcde...` | No words, the option omitted             |
| `ab cdefg hi` | END      | `...hi`    | The second word doesn't fit entirely, so it is left out. |

Finally, the string used for elipsis may be overridden by the option `elipsisSign`. It can even be an empty string, so no decoration is applied. (In the fillowing examples, the required column width is 8, the input value is `"ab cd ef gh"` and the start of the string is kept)

| elipsisSign      | result     | remark                          |
| ---------------- | ---------- | ------------------------------- |
| `...`            | `ab cd...` | The default elipsis.            |
| `>`              | `ab cd e>` | A special elipsis is used.      |
| *(empty string)* | `ab cd ef` | No decorator, simple shortened. |

## Cell alignment

The cell alignment ensures the cell value is padded till the required width is reached. Cell alignment implementations based on the abstract `CellAlignment` class and there are three implementations: `LeftCellAlignment`, `RightCellAlignment` and `CenterCellAlignment`. Each of this classes may get an alternative padding character (the default is space).

```java
System.out.println(new LeftCellAlignment('-').align("abc", 10));
System.out.println(new RightCellAlignment('-').align("abc", 10));
System.out.println(new CenterCellAlignment('-').align("abc", 10));
```

produces the following output:

```
abc-------
-------abc
---abc----
```

## Constraining column width

A column, by default, has the width enough to hold any of the data, including header text and the aggregated value. However, the minimal or maximal width can be restricted through the cell fomatter configuration.

The following example demonstrates the use of the column width constraints:

```java
TableFormatter<Object> formatter = new TableFormatter.Builder<>()
                .withColumn(new ColumnDefinition.StatelessBuilder<>()
                        .withCellContentFormatter(new CellContentFormatter.Builder()
                                .withMinWidth(10)
                                .build())
                        .withTitle("min")
                        .withDataExtractor(d -> d)
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<>()
                        .withCellContentFormatter(new CellContentFormatter.Builder()
                                .withMaxWidth(4)
                                .build())
                        .withTitle("max")
                        .withDataExtractor(d -> d)
                        .build())
                .build();

List<Object> data = Collections.singletonList("apple");

System.out.println(formatter.apply(data));
```

The output of the above code snipet:

```
+------------+------+
| min        | max  |
+------------+------+
| apple      | a... |
+------------+------+
```

As it can be seen, the first column has a higher width than required and the values are padded, while the second column is restricted to a low width, which forced the value to be shortened.

## Adding special null value

By default, the `null` values represented as empty strings. You can provide unique string value for nulls through the column cell formatter:

```java
TableFormatter<Object> formatter = new TableFormatter.Builder<>()
                .withColumn(new ColumnDefinition.StatelessBuilder<>()
                        .withTitle("standard")
                        .withDataExtractor(d -> d == "" ? null : d)
                        .build())
                .withColumn(new ColumnDefinition.StatelessBuilder<>()
                        .withCellContentFormatter(new CellContentFormatter.Builder()
                                .withNullValue("(null)")
                                .build())
                        .withTitle("custom")
                        .withDataExtractor(d -> d == "" ? null : d)
                        .build())
                .build();

List<Object> data = Collections.singletonList("");

System.out.println(formatter.apply(data));
```

*(Note: the trick with the data extractor is needed, because passing null value directly to the formatter would  produce a separator, instead of a null value.)*

Which produces:

```
+----------+--------+
| standard | custom |
+----------+--------+
|          | (null) |
+----------+--------+
```

## Some convenient factory methods

Most of the time, you don't want to override most of the default values of a cell formatter. For better readablility, the CellContentFormatter contains some convenient factory methods: `leftAlignCell()`,  `rightAlignCell()` and `centeredCell()`.