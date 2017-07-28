# The data extractor

The purpose of the data extractor is to establish a bridge between your business objects and the table. 

Any implementation should extend the `DataExtractor<D, S, T>` abstract class. The data extractors came in two flavours: *stateless* and *stateful*. Stateless extractor keeps no state between processing each record of input, while the stateful extractor can update a state between each call. This allows defining moving windows and aggregated columns. 

## The stateless extractor

The stateless extractor is simple. It takes a `Function<D,T>` closure which extracts the value of type `T` from the record type of `D`.  

The stateless extractors should extend the `StatelessDataExtractor<D,T>` abstract class where the parameter `D` represents the business object and the parameter `T` stands for the type of the extracted value.

### Simpe example

Let's take this business class:

```java
public class User {
    [...]
    public int getId() { ... }
    public String getFirstName() { ... }
    public String getLastName() { ... }
    public Set<String> getEmailAddresses() { ... }
}
```

The simliest example of data extractor is when it maps a given field of the business object without alteration:

```java
new StatelessDataExtractor<User, Integer>( (u) -> u.getId() );
```

Sometimes some conversion or decoration is performed, like concatenation of fields:

```java
new StatelessDataExtractor<User, String>( (u) -> u.getFirstName() + " " + u.getLastName() );
```

The result type `T` could be any valid Java object, including collections:

```java
new StatelessDataExtractor<User, String>( (u) -> u.getEmailAddresses() );
```

> Note: It's up to the user to decide whether to make the conversation to string as soon as the data extraction or let it done by the data converter. While the best practice is to let it for the converter, there are situations when the previous concept is also acceptable. For example, when the data to string conversion is complex, but already implemented in the business object.

### Some shortcuts

For stateless extractors, there are several shortcuts you can simplify your column definition.

One of this to provide the extractor closure for the `withDataExtractor` instead of directly instantiate the class. Both of the following setters are correct:

```java
.withDataExtractor(new StatelessDataExtractor<User, Integer>( (u) -> u.getId() ))
.withDataExtractor((u) -> u.getId())
```

Also, there are a few convenient static factory functions in `ColumnDefinition` to create simple columns. They are perfect for quick prototyping, when you don't are content with the default converter and don't want to fine tune the column. One of them is

```java
public static <D, T> ColumnDefinition<D, Void, T> createSimpleStateless(
                      String title, Function<D, T> dataExtractorCallback)
```

which creates a left aligned column with the given title. With the overloaded version of the column you can even specify the alignment of the column:

```java
public static <D, T> ColumnDefinition<D, Void, T> createSimpleStateless(
                      String title, CellContentFormatter cellFormatter,
                    Function<D, T> dataExtractorCallback)
```

The use of these functions are straightforward:

```java
.withColumn(ColumnDefinition.<BusinessObject, Integer> createSimpleStateless("Crates", 
                         (d) -> d.getCrates()));

.withColumn(ColumnDefinition.<BusinessObject, Integer> createSimpleStateless("Crates", 
                         CellContentFormatter.rightAlignedCell(), (d) -> d.getCrates()));
```

## The stateful extractor

Sometimes it is needed to maintain some kind of state throughout the processing of the records. The most common cases are

- when you would like to aggregate the values and print it at the end;
- when you would like to print an aggregated value itself in the table (moving window, inline aggregation);
- when you would like to calculate a value "between the records".

Later all three cases will be demonstrated, but first the basics.

A stateful extractor has two responsibilities: to provide a value, the same way a stateless column does AND to maintain the state object. What is the state object? It may be any valid Java class, but mostly a dedicated class, often containing only some fields and sometimes some utility methods. Each column has its own state object (although the type of it could be the same), while each data extractor shares the same state object for extracting the value for the same column.

The stateful extractor should extend the `StatefulDataExtractor<D,S,T>` class  where the parameter `D` represents the business object and the parameter `T` stands for the type of the extracted value and the `S` parameter defines the state object.

All following examples will use the same business class:

```java
public class BusinessObject {

    private int crates;
    private int position;

    public BusinessObject(int crates, int position) {
        this.crates = crates;
        this.position = position;
    }

    public int getCrates() {
        return crates;
    }

    public int getPosition() {
        return position;
    }

}
```

This simplified class represents a truck tasks. On each station it picks up some crates. For the sake of simplicity, the truck moves on a one-dimensional line.

The input data for each example would be the following:

```java
 List<BusinessObject> res = new ArrayList<>();
 res.add(new BusinessObject(5, 2));
 res.add(new BusinessObject(3, 7));
 res.add(new BusinessObject(2, 3));
 res.add(new BusinessObject(0, 2));
```

### Inline aggregation

The inline aggregation is when you calculate some aggregated value while processing the records and printing the floating aggregated value as the value of the column.

In our example, we would like to keep track, how many creates are on the truck after finishing each stop.

To achive this, first we need a very simple state object to keep the state information:

```java
protected static class StateCounter {
    public int count;
}

```

Then we need to define a stateful column:

```java
builder.withColumn(new ColumnDefinition.StatefulBuilder<BusinessObject, StateCounter, Integer>()
    .withTitle("cratesOnBoard")
    .withDataExtractor(new StatefulDataExtractor<>((r, s) -> {
        s.count += r.getCrates();
        return s.count;
    }, StateCounter::new, (k, s) -> null))
    .build());
```

The real trick is in the data extractor. Now we provide three closures instead of the single one for stateless extractor. 

The first one is the data extractor, but it is a `BiFunction<D,S,T>` and has two tasks: to return the value and to update the state object. In our example, we update the count with the crate info in the current record and then return the updated count. This is called *inline aggregation*, because the floating aggregated value is returned immediately, rather than the business object data.

The second closure is a `Supplier<S>` to instantiate and initialize the state object. Now we simply instantiate the `StateCounter` class.

The third closute would be the aggregated value extractor (we will see it in detail in one of the next examples), but we don't care about it at the moment.

The output would be like this (the complete example adds some default columns to be easier to follow the output):

```
+--------+-----+---------------+
| Crates | Pos | cratesOnBoard |
+--------+-----+---------------+
| 5      | 2   | 5             |
| -3     | 7   | 2             |
| 2      | 3   | 4             |
| -4     | 2   | 0             |
+--------+-----+---------------+
```

### Aggregation through Aggregation row

Another common case of stateful columns when we would like to aggregate (sum, average, min, max, etc.) the values in the column and show the aggregated value at the bottom of the table. 

For this, we will use the same state class, but make some changes to the column configuration:

```java
builder.withShowAggregation(true)
      .withColumn(new ColumnDefinition.StatefulBuilder<BusinessObject, StateCounter, Integer>()
                        .withTitle("creates moved")
                        .withDataExtractor(new StatefulDataExtractor<>((r, s) -> {
                            int val = Math.abs(r.getCrates());
                            s.count += val;
                            return val;
                        }, StateCounter::new, (k, s) -> s.count))
                        .build());
```

The `withShowAggregation` function makes the bottom aggregation row visible. In the data extractor closure, we add up the absolute value of the crates in the state object, but return the crate value instead of the aggregation. Finally, as the third parameter of the `withDataExtractor` function, we provide a `BiFunction<S,T>` closure which returns the final aggregated value. (We ignore the key value in this example.)

Let's see the result:

```
+--------+-----+---------------+
| Crates | Pos | creates moved |
+--------+-----+---------------+
| 5      | 2   | 5             |
| -3     | 7   | 3             |
| 2      | 3   | 2             |
| -4     | 2   | 4             |
+--------+-----+---------------+
|        |     | 14            |
+--------+-----+---------------+
```

Notice that the values in the table are the absolute values of the creates column, and there is an additional row with the sum of the column values.

### Values depending from previous row(s)

There are situations when the value we would like to display depends from the previuos line or even lines. This is the case when some kind of relation between the rows should be calculated. 

In our example, each stop has its position and we would like to display the travel distance between them. The truck leaves from the depot which is at the position of 5.

Now we need a state class which is different from the one in the previous examples:

```java
protected static class StatePrev {
        public int prev;

        public StatePrev(int deopot) {
            super();
            this.prev = depot;
        }
    }
```

Our column definition:

```java
builder.withColumn(new ColumnDefinition.StatefulBuilder<BusinessObject, StatePrev, Integer>()
                .withTitle("distance")
                .withDataExtractor(new StatefulDataExtractor<>((r, s) -> {
                    int val = Math.abs(s.prev - r.getPosition());
                    s.prev = r.getPosition();
                    return val;
                }, () -> new StatePrev(5), (k, s) -> null))
                .build());
```

Here we calculate the value of the distance between the previous and current stop and return it. Also notice how we initialize the state to its starting position!

The output would be:

```
+--------+-----+----------+
| Crates | Pos | distance |
+--------+-----+----------+
| 5      | 2   | 3        |
| -3     | 7   | 5        |
| 2      | 3   | 4        |
| -4     | 2   | 1        |
+--------+-----+----------+
```

