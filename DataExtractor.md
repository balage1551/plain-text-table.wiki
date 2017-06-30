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

