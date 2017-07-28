# Multiple aggregation

When we would like to use multiple aggregation or add subtotals to the table, we have to configure the input manually through the `InputBuilder` class. It produces a list of `InputRow` objects which can be passed to the `TableFormatter.applyToInput()` function.

The possible input row types:

- `DATA`: It holds our data records.
- `SEPARATOR`: It marks explicit separators between our data records.
- `AGGREGATOR`: It marks rows holding aggregated values (such as subtotals).

Each of this types has its own function in the `InputBuilder`:

```java
public InputBuilder<D> addData(D data);
public InputBuilder<D> addSeparator();
public InputBuilder<D> addAggregator(Object key);
```

The aggregator row requires a key to be provided. It can be any object (it is recommended to use enum as long as it has to hold no other data) and will be passes when aggregated value should be extracted. 

## Subtotals

Subtotals are aggregated values on a defined groups of data. It is usually printed inline in the table right after the corresponding data. 

Implementing subtotals is easy but needs some more coding.

The following example guides you through the implementation of subtotals.

### The data

We will use the following data as input:

```java
private class SubTotalDemoRecord {
    private String fruit;
    private int quarter;
    private Double quantity;

    public SubTotalDemoRecord(String fruit, int quarter, Double quantity) {
        super();
        this.fruit = fruit;
        this.quarter = quarter;
        this.quantity = quantity;
    }

    public String getFruit() {
        return fruit;
    }

    public int getQuarter() {
        return quarter;
    }

    public Double getQuantity() {
        return quantity;
    }
}
```

It contains fruit sells per quarter year.

We also need some aggregator state classes, but for sake of simplicity, we merge them into one:

```java
private class SubTotalDemoAggregator {
    public String actFruit; // used to make the subtotal title customized
    public double fruitSum; // sum of sales for a fruit
    public double totalSum; // total sum of sales
}
```

Finally, we will need a aggregator key. We use an enum for this purpose:

```java
private enum SubTotalDemoAggrRowId {
        FRUIT_TOTAL, TOTAL
}
```

### Configuring the table

First, have an quick overview of the whole configuration:

```java
TableFormatter<SubTotalDemoRecord> formatter = new TableFormatter.Builder<SubTotalDemoRecord>()
        .withHeading("Subtotal demo")
        .withBorderFormatter(
              new BorderFormatter.Builder(DefaultFormatters.ASCII_LINEDRAW_DOUBLE).build())
        .withColumn(new ColumnDefinition.StatefulBuilder<SubTotalDemoRecord,
                                    SubTotalDemoAggregator, String>()
                .withTitle("Fruit")
                .withAggregateRowConstant(SubTotalDemoAggrRowId.TOTAL, "GRAND TOTAL")
                .withDataExtractor(new StatefulDataExtractor<>(
                        (o, s) -> {
                            s.actFruit = o.getFruit();
                            return o.getFruit();
                        },
                        () -> new SubTotalDemoAggregator(),
                        (k, s) -> {
                            if (k == SubTotalDemoAggrRowId.FRUIT_TOTAL) {
                              return s.actFruit + " total";
                            } else {
                              return null;
                            }
                        }))
                .withCellContentFormatter(
                          new CellContentFormatter.Builder().withMinWidth(8).build())
                .build())
        .withColumn(new ColumnDefinition.StatelessBuilder<SubTotalDemoRecord, Integer>()
                .withTitle("Quarter")
                .withDataExtractor(o -> o.getQuarter())
                .withCellContentFormatter(CellContentFormatter.rightAlignedCell())
                .build())
        .withColumn(new ColumnDefinition.StatefulBuilder<SubTotalDemoRecord, 
                            SubTotalDemoAggregator, Double>()
                .withTitle("Quantity")
                .withCellContentFormatter(CellContentFormatter.rightAlignedCell())
                .withDataConverter(NumberDataConverter.defaultDoubleFormatter())
                .withDataExtractor(new StatefulDataExtractor<>((o, s) -> {
                    double v = o.getQuantity();
                    s.totalSum += v;
                    s.fruitSum += v;
                    return v;
                }, () -> new SubTotalDemoAggregator(), (k, s) -> {
                    switch ((SubTotalDemoAggrRowId) k) {
                    case FRUIT_TOTAL:
                        double t = s.fruitSum;
                        s.fruitSum = 0;
                        return t;
                    case TOTAL:
                        return s.totalSum;
                    default:
                        return null;
                    }
                }))
                .build())
        .build();
```

Let's go into the important details.

#### Making aggregate row value unique

In the fruit column, we would like to print "XXX total" as title for each subtotal line. Therefore, we have to make this column stateful. The data extractor saves the name of the current fruit

```java
(o, s) -> {
    s.actFruit = o.getFruit();
    return o.getFruit();
}
```

to be able to return customized value in the aggregator extractor:

```java
(k, s) -> {
        if (k == SubTotalDemoAggrRowId.FRUIT_TOTAL) {
            return s.actFruit + " total";
        } else {
               return null;
        }
}
```

On the other hand, the aggregator extractor uses static value for the grand total:

```java
.withAggregateRowConstant(SubTotalDemoAggrRowId.TOTAL, "GRAND TOTAL")
```

#### Maintaining the subtotal

To calculate and return subtotals and the grand total, we make the quantity column stateful. The data extractor simply update the sums:

```java
(o, s) -> {
    double v = o.getQuantity();
    s.totalSum += v;
    s.fruitSum += v;
    return v;
}
```

While the aggregator extractor returns the appropriate value for each key:

```java
(k, s) -> {
    switch ((SubTotalDemoAggrRowId) k) {
    case FRUIT_TOTAL:
        double t = s.fruitSum;
        s.fruitSum = 0;
        return t;
    case TOTAL:
        return s.totalSum;
    default:
        return null;
    }
}
```

Note, that after the subtotal is returned, we have to clear the sum. This is a little price we have to pay for the freedom the API gives.

### Creating input

Sorrowly, we have to take the long route for preparing the input data and use the `InputBuilder` explicitely.

```java
InputBuilder<SubTotalDemoRecord> builder = new InputBuilder<>();
builder.addData(new SubTotalDemoRecord("apple", 1, 120.5d));
builder.addData(new SubTotalDemoRecord("apple", 2, 50.5d));
builder.addData(new SubTotalDemoRecord("apple", 3, 100d));
builder.addData(new SubTotalDemoRecord("apple", 4, 34d));
builder.addAggregator(SubTotalDemoAggrRowId.FRUIT_TOTAL);

builder.addData(new SubTotalDemoRecord("banana", 1, 20.119d));
builder.addData(new SubTotalDemoRecord("banana", 3, 10d));
builder.addAggregator(SubTotalDemoAggrRowId.FRUIT_TOTAL);
builder.addAggregator(SubTotalDemoAggrRowId.TOTAL);
```

Note how we add the aggregator row markers!

### Applying the formatter

Here there is nothing new or magic, simply call the formatter with the data:

```java
 String s = formatter.applyToInput(builder.build());
 System.out.println(s);
```

And the result will be:

```
+===================================+
| Subtotal demo                     |
+==============+=========+==========+
| Fruit        | Quarter | Quantity |
+==============+=========+==========+
| apple        |       1 |   120,50 |
| apple        |       2 |    50,50 |
| apple        |       3 |   100,00 |
| apple        |       4 |    34,00 |
+==============+=========+==========+
| apple total  |         |   305,00 |
+==============+=========+==========+
| banana       |       1 |    20,12 |
| banana       |       3 |    10,00 |
+==============+=========+==========+
| banana total |         |    30,12 |
+==============+=========+==========+
| GRAND TOTAL  |         |   335,12 |
+==============+=========+==========+
```

