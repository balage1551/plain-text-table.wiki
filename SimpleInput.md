# Simple input

When the only need of us to display our data as a table, and don't want to use advanced features, the `InputBuilder` may be entirely ignored. In this case, we can directly inject our data to the formatter:

```java
List<JavaDocDemoRecord> data = new ArrayList<>();
[...]

String s = formatter.apply(data);
```

Under the hood it calls the following function:

```java
public String apply(List<D> data) {
    return applyToInput(InputBuilder.<D> convertFromVersion1(showAggregation, data));
}
```

This default input handling has some special characteristics and restrictions:

- It supports explicit separator lines through null values in the list.
- It doesn't support multiple and in data (subtotal) aggregations.
- If the `TableFormatter` is configured with `showAggregation` true, it adds a single aggregator row marker to the end of the input. The aggregation key will be null.

If you wish have some more control on the input, we have to use the `InputBuilder` directly. See [Advanced input handling](MultipleAggregation) for details.

